# 07. TurtleBot3 — 실제 로봇 SLAM 및 Navigation

**FuelLogic (퓰로직) | ROS 2 Humble | Ubuntu 22.04 LTS | Raspberry Pi / OpenCR**

05장에서 가상 로봇의 구동과 센서 데이터를 확인하고, 06장에서 Gazebo 기반 SLAM 및 자율주행을 실습했습니다. 이번 장에서는 실제 TurtleBot3에 접속하여 모터 및 센서와 통신하고, 실제 공간의 지도를 생성한 뒤 자율주행합니다.

> 선수 학습: [04. ROS 2 설치](../04_ROS_Install/README.md), [05. Simulator](../05_Simulator/README.md), [06. SLAM & Navigation](../06_SLAM_Navi/README.md). ROS 2와 필요한 TurtleBot3 패키지, Raspberry Pi 및 OpenCR 설정이 완료된 로봇을 사용합니다. SLAM, AMCL, Costmap의 이론은 06장을 참조합니다.

## 목차

1. [실제 로봇 시스템 구성](#1-실제-로봇-시스템-구성)
2. [네트워크 연결 및 SSH 접속](#2-네트워크-연결-및-ssh-접속)
3. [로봇 실행 및 센서 확인](#3-로봇-실행-및-센서-확인)
4. [실제 로봇 키보드 제어](#4-실제-로봇-키보드-제어)
5. [실제 공간 SLAM 및 지도 저장](#5-실제-공간-slam-및-지도-저장)
6. [실제 공간 Navigation](#6-실제-공간-navigation)
7. [실습 종료](#7-실습-종료)
8. [문제 해결](#8-문제-해결)

---

## 1. 실제 로봇 시스템 구성

![실제 TurtleBot3 실습](images/map.jpg)

| 구성 요소 | 역할 |
| --- | --- |
| Remote PC (노트북) | RViz2, Teleop, Cartographer, Nav2 실행 |
| Raspberry Pi (SBC) | 실제 로봇의 ROS 2 Bringup 실행 |
| OpenCR | 모터 제어 및 로봇 하드웨어 인터페이스 |
| LiDAR | 주변 환경의 거리 측정 |
| 로컬 네트워크 | 노트북과 로봇 간 ROS 2 데이터 통신 |

```mermaid
flowchart LR
    A["LiDAR / OpenCR / 모터"] <--> B["Raspberry Pi: Bringup"]
    B -->|"센서 데이터 및 TF"| C["Remote PC: SLAM / Nav2 / RViz2"]
    C -->|"/cmd_vel"| B
```

06장과 달라지는 설정은 다음과 같습니다.

| 구분 | Chapter 06: Gazebo | Chapter 07: 실제 로봇 |
| --- | --- | --- |
| 로봇 실행 | Gazebo | Raspberry Pi Bringup |
| ROS_LOCALHOST_ONLY | 1 | 0 |
| use_sim_time | true | false |
| 지도 | ~/maps/tb3_world.yaml | ~/map/map.yaml |

> [!IMPORTANT]
> 이전 Gazebo, Fake Node, SLAM 및 Nav2 프로세스를 모두 종료합니다. 실제 실습 전 배터리, 바퀴, LiDAR, OpenCR 연결 및 비상 정지 수단을 확인합니다. 넓고 안전한 바닥에서 강사의 감독하에 낮은 속도로 진행합니다.

---

## 2. 네트워크 연결 및 SSH 접속

### 2.1 네트워크 연결

Remote PC와 TurtleBot3의 Raspberry Pi를 서로 통신 가능한 동일 로컬 네트워크에 연결합니다. 인터넷 없이도 로컬 네트워크에서 ROS 2 통신을 할 수 있습니다. 단, 네트워크 장비에서 기기 간 통신을 차단하지 않아야 합니다.

Remote PC 및 Raspberry Pi의 IP 주소는 각 장치에서 다음 명령으로 확인할 수 있습니다.

```bash
hostname -I
```

Raspberry Pi IP 주소와 사용자 이름은 강사가 제공한 값을 사용합니다.

### 2.2 Remote PC에서 SSH 접속

**터미널 1 — Raspberry Pi 제어용**

```bash
read -rp "TurtleBot3 IP 주소: " ROBOT_IP
read -rp "Raspberry Pi 사용자 이름: " ROBOT_USER
ping -c 4 "$ROBOT_IP"
ssh "$ROBOT_USER@$ROBOT_IP"
```

SSH 최초 접속 시에는 강사에게 서버 지문이 올바른지 확인하고 접속합니다. 로그인 비밀번호를 입력할 때는 글자가 화면에 나타나지 않습니다.

접속 후 다음 명령으로 Raspberry Pi의 호스트 이름을 확인합니다.

```bash
hostname
```

### 2.3 공통 ROS 2 환경 설정

**Raspberry Pi와 Remote PC의 모든 실습 터미널**에서 동일한 값으로 설정합니다. SSH 터미널에 적용한 환경변수는 노트북의 다른 터미널로 자동 전달되지 않습니다.

```bash
export ROS_DOMAIN_ID=30
export ROS_LOCALHOST_ONLY=0
export TURTLEBOT3_MODEL=waffle
```

- 여러 실습 조가 동시에 사용하는 경우 강사가 지정한 ROS_DOMAIN_ID를 사용합니다.
- 실제 로봇 모델이 Burger 또는 Waffle Pi이면 `burger` 또는 `waffle_pi`로 변경합니다.
- 06장의 `ROS_LOCALHOST_ONLY=1`이 남아 있으면 로봇과 노트북 간 통신이 제한됩니다.

일치 여부를 확인합니다.

```bash
printenv ROS_DOMAIN_ID ROS_LOCALHOST_ONLY TURTLEBOT3_MODEL
```

환경을 이미 `~/.bashrc`에 등록했다면 source 명령은 생략합니다. ROS 2 명령이나 패키지를 찾을 수 없는 경우에만 해당 장치에서 실행합니다.

```bash
source /opt/ros/humble/setup.bash
if [ -f ~/turtlebot3_ws/install/setup.bash ]; then
    source ~/turtlebot3_ws/install/setup.bash
fi
```

Workspace 위치가 다르면 실제 경로를 사용합니다.

---

## 3. 로봇 실행 및 센서 확인

### 3.1 TurtleBot3 Bringup

**터미널 1 — Raspberry Pi (SSH 접속 상태)**

```bash
ros2 launch turtlebot3_bringup robot.launch.py
```

Bringup을 통해 모터와 센서에서 발생하는 정보를 ROS 2로 연결합니다. 이미 실행 중이라면 중복 실행하지 않습니다. 이후 실습이 완료될 때까지 이 터미널을 유지합니다.

### 3.2 Remote PC에서 실제 센서 데이터 확인

**터미널 2 — Remote PC**

2.3의 환경변수 설정을 적용한 후 실행합니다.

```bash
ros2 topic list
ros2 topic hz /scan
```

LiDAR 데이터 수신 주기가 표시되면 Ctrl+C로 종료합니다.

```bash
ros2 topic echo /odom --once
ros2 topic echo /imu --once
```

IMU 토픽이 없는 구성은 해당 부분을 생략합니다. 센서 데이터가 수신되지 않으면 로봇을 움직이기 전에 8장의 문제 해결을 먼저 진행합니다.

### 3.3 실제 LiDAR 확인 (RViz2)

**터미널 2 — Remote PC**

```bash
rviz2 --ros-args -p use_sim_time:=false
```

05장에서 학습한 LaserScan 표시 방법으로 실제 LiDAR 데이터를 확인합니다.

| 항목 | 설정 |
| --- | --- |
| Fixed Frame | base_scan |
| LaserScan Topic | /scan |
| Reliability Policy | Best Effort |
| Durability Policy | Volatile |
| Style | Points |

로봇을 정지한 상태에서 안전하게 주변 물체가 스캔에 표시되는지 관찰합니다. 지도 생성 전에 이 RViz2를 종료합니다.

---

## 4. 실제 로봇 키보드 제어

**터미널 3 — Remote PC**

```bash
ros2 run turtlebot3_teleop teleop_keyboard
```

키보드 조작 방법은 [05. Simulator](../05_Simulator/README.md)를 참고합니다.

1. 주변에 사람 및 충돌 위험이 없는지 확인합니다.
2. 낮은 속도로 짧게 전진하고 정지합니다.
3. 좌회전과 우회전, 정지가 정상적으로 동작하는지 확인합니다.
4. S 또는 Space로 정지합니다.

실제 로봇에 명령이 전달되는지 확인합니다. 통신이 끊기거나 예상하지 못한 움직임이 발생하면 실습을 즉시 중단하고 준비된 정지 수단으로 로봇을 정지시킵니다.

---

## 5. 실제 공간 SLAM 및 지도 저장

### 5.1 Cartographer 실행

**터미널 2 — Remote PC**

로봇 Bringup을 유지한 상태에서 실행합니다.

```bash
ros2 launch turtlebot3_cartographer cartographer.launch.py use_sim_time:=false
```

실제 센서의 시간 정보를 사용해야 하므로 `use_sim_time:=false`를 지정합니다. RViz2가 자동으로 열리는 경우 생성되는 지도를 확인합니다. 자동 실행되지 않으면 06장의 RViz2 설정을 적용하되 실제 시간(`false`)을 사용합니다.

### 5.2 실제 공간 지도 생성

**터미널 3 — Remote PC**

4장의 Teleop이 계속 실행 중이면 그대로 사용합니다. 종료했다면 다음 명령을 실행합니다.

```bash
ros2 run turtlebot3_teleop teleop_keyboard
```

![TurtleBot3 실제 공간 지도 생성](images/create_map.jpg)

06장에서 익힌 지도 생성 절차를 실제 환경에 적용합니다.

- 천천히 이동하면서 벽면과 모서리를 충분히 탐색합니다.
- RViz2에서 지도와 실제 공간의 구조가 일치하는지 비교합니다.
- 미끄러운 바닥, 움직이는 사람 및 장애물, 유리 표면 등에 의한 센서 오차에 주의합니다.
- 지도 생성이 완료되면 정지합니다.

### 5.3 지도 저장

**터미널 4 — Remote PC**

Cartographer가 실행 중이고 로봇이 정지한 상태에서 실행합니다.

```bash
mkdir -p ~/map
ros2 run nav2_map_server map_saver_cli -f ~/map/map --ros-args -p use_sim_time:=false
```

```bash
ls -lh ~/map/map.pgm ~/map/map.yaml
cat ~/map/map.yaml
xdg-open ~/map/map.pgm
```

```text
~/map/
├── map.pgm
└── map.yaml
```

지도 파일 형식과 의미는 [06. 지도 저장 및 확인](../06_SLAM_Navi/README.md#4-지도-저장-및-확인)을 참고합니다. 지도는 Remote PC에 저장되며, PGM과 YAML을 함께 관리합니다.

---

## 6. 실제 공간 Navigation

### 6.1 SLAM 종료

1. 지도 저장이 완료되었는지 확인합니다.
2. 터미널 3의 Teleop에서 정지 후 Ctrl+C로 종료합니다.
3. 터미널 2의 Cartographer와 관련 RViz2를 종료합니다.
4. 터미널 1의 Raspberry Pi Bringup은 유지합니다.

### 6.2 Navigation2 실행

**터미널 2 — Remote PC**

```bash
ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:=false map:=$HOME/map/map.yaml
```

시뮬레이션 지도 대신 실제 공간에서 생성한 지도를 불러옵니다.

### 6.3 초기 위치 및 방향 설정

1. 실제 로봇이 지도상의 어느 위치에 놓여 있는지 확인합니다.
2. RViz2에서 **2D Pose Estimate**를 클릭해 실제 위치와 방향을 지정합니다.
3. LiDAR 측정값과 지도상의 벽이 일치하는지 확인합니다.

위치 추정이 잘못된 경우 목표 지점을 설정하지 말고 초기 자세를 다시 지정합니다. 필요하면 활성 Navigation 목표가 없는 상태에서 낮은 속도로 Teleop을 사용한 후 정지하고 Teleop을 종료합니다.

### 6.4 목표 지점 설정 및 실제 주행

1. 사람과 장애물이 없고 로봇이 안전하게 이동할 수 있는 가까운 목표 지점을 선택합니다.
2. RViz2에서 **Nav2 Goal** 또는 **Navigation Goal**을 클릭합니다.
3. 목표 위치 및 도착 방향을 지정합니다.
4. 실제 로봇의 경로 추종과 정지 상태를 확인합니다.
5. 정상적으로 동작하면 강사의 안내에 따라 다른 목표 지점으로 이동합니다.

06장에서 확인한 Global / Local Costmap과 경로를 실제 센서 데이터에 적용해 비교합니다. 주행 중 Teleop을 함께 사용하지 않도록 합니다.

### 6.5 시뮬레이션과 실제 로봇 결과 비교

| 비교 항목 | 관찰 내용 |
| --- | --- |
| 지도 | 벽의 형태 및 실제 센서 노이즈 |
| 위치 추정 | LiDAR와 지도의 정합 상태 |
| 경로 | 경로 생성 및 장애물 반영 |
| 구동 | 회전, 가감속, 목표점 정지 오차 |
| 통신 | 토픽 수신 상태 및 제어 응답 |

---

## 7. 실습 종료

1. Navigation 목표를 취소하고 안전하게 정지했는지 육안으로 확인합니다.
2. 남아 있는 Teleop을 종료합니다.
3. Remote PC에서 Navigation2를 종료합니다.
4. Raspberry Pi의 Bringup을 종료합니다.
5. Raspberry Pi를 종료해야 한다면 SSH 터미널에서 다음 명령을 실행합니다.

```bash
sudo shutdown -h now
```

Raspberry Pi의 운영체제가 종료될 때까지 기다린 뒤 강사의 안내에 따라 로봇의 전원을 차단합니다.

---

## 8. 문제 해결

| 증상 | 확인 및 해결 방법 |
| --- | --- |
| SSH 접속 실패 | IP 주소, 사용자 이름, 네트워크, SSH 서비스/방화벽 확인 |
| Remote PC에서 토픽이 보이지 않음 | 동일 네트워크, ROS_DOMAIN_ID 일치, ROS_LOCALHOST_ONLY=0, Bringup 실행 확인 |
| 로봇이 움직이지 않음 | OpenCR, 전원 및 모터 연결, 속도 명령, 안전 정지 상태 확인 |
| /scan 데이터가 없음 | LiDAR 연결 및 Bringup 로그 확인 |
| LiDAR가 RViz2에 표시되지 않음 | Fixed Frame, /scan Topic 및 QoS 확인 |
| 지도 생성 또는 위치 추정 실패 | 센서 수신, TF, 실제 시간 사용, 지도 일치 여부 확인 |
| Navigation 중 비정상 움직임 | 즉시 안전 정지 후 Teleop 중복, 위치 추정, Costmap과 하드웨어 상태 확인 |

### 8.1 ROS 2 통신 확인

Remote PC와 Raspberry Pi에서 각각 확인합니다.

```bash
printenv ROS_DOMAIN_ID ROS_LOCALHOST_ONLY TURTLEBOT3_MODEL
ros2 node list
ros2 topic list
ros2 topic info /scan --verbose
```

환경변수를 변경했는데 ROS 2 CLI에 이전 검색 결과가 나타난다면 해당 장치에서 다음 명령을 실행해 CLI 데몬을 다시 시작한 뒤 확인합니다.

```bash
ros2 daemon stop
ros2 daemon start
ros2 topic list
```

### 8.2 센서, TF 및 지도 확인

```bash
ros2 topic hz /scan
```

Ctrl+C로 종료한 후, SLAM 또는 Navigation이 실행 중이면 다음을 확인합니다.

```bash
ros2 run tf2_ros tf2_echo map base_footprint
```

다른 터미널에서 지도 파일을 확인합니다.

```bash
ls -lh ~/map/map.yaml ~/map/map.pgm
```

패키지 설치와 환경 설정은 앞의 장을 참조하고, 실제 로봇 하드웨어 오류는 강사에게 문의합니다.

---

## 실습 완료 체크리스트

- [ ] Raspberry Pi에 SSH로 접속하고 ROS 2 통신 설정을 일치시켰다.
- [ ] TurtleBot3 Bringup을 실행하고 실제 LiDAR, Odometry 데이터를 확인했다.
- [ ] 실제 로봇을 키보드로 안전하게 제어했다.
- [ ] 실제 공간의 SLAM 지도를 생성하고 저장했다.
- [ ] Nav2에서 초기 위치를 설정하고 목표 지점까지 이동했다.
- [ ] 시뮬레이션과 실제 주행의 차이를 설명할 수 있다.
- [ ] 로봇을 안전하게 정지하고 실습을 종료했다.

## 참고 자료

- [ROBOTIS TurtleBot3 SLAM](https://emanual.robotis.com/docs/en/platform/turtlebot3/slam/)
- [ROBOTIS TurtleBot3 Navigation](https://emanual.robotis.com/docs/en/platform/turtlebot3/navigation/)
- [Nav2 공식 문서](https://docs.nav2.org/)
