# 05. TurtleBot3 시뮬레이션 (Gazebo & RViz2)

**FuelLogic(퓰로직) | ROS 2 자율주행 로봇 실습 교육**

실제 TurtleBot3를 사용하기 전에 가상 공간에서 로봇 구동, 센서 데이터, 지도 생성(SLAM), 위치 추정 및 자율주행(Navigation)을 실습합니다.

## 실습 환경

| 항목 | 환경 |
| --- | --- |
| 운영체제 | Ubuntu 22.04 LTS |
| ROS | ROS 2 Humble |
| 시뮬레이터 | Gazebo (Humble용 TurtleBot3 시뮬레이션) |
| 시각화 | RViz2 |
| 로봇 모델 | TurtleBot3 Burger / Waffle / Waffle Pi |
| SLAM | Cartographer |
| Navigation | Nav2 (Navigation2) |

> 이번 챕터의 모든 명령어는 **노트북(Remote PC)** 에서 실행합니다. 실제 TurtleBot3나 Raspberry Pi를 실행할 필요가 없습니다. 실습 중 실제 로봇에 제어 명령이 전달되지 않도록 실제 로봇의 Bringup은 종료하고 시뮬레이션 전용 ROS 2 통신 환경을 사용합니다.

> 선수 학습: [04_ROS_Install](../04_ROS_Install/README.md)을 완료하여 ROS 2 Humble 및 기본 통신 환경이 설정된 상태에서 시작합니다.

## 목차

1. [TurtleBot3 시뮬레이션 패키지 설치](#1-turtlebot3-시뮬레이션-패키지-설치)
2. [Gazebo 시뮬레이션 실행](#2-gazebo-시뮬레이션-실행)
3. [키보드 제어 및 센서 데이터 확인](#3-키보드-제어-및-센서-데이터-확인)
4. [SLAM 시뮬레이션 및 지도 저장](#4-slam-시뮬레이션-및-지도-저장)
5. [Navigation 시뮬레이션](#5-navigation-시뮬레이션)
6. [Fake Node 시뮬레이션](#6-fake-node-시뮬레이션)
7. [문제 해결](#7-문제-해결)

---

## 1. TurtleBot3 시뮬레이션 패키지 설치

### 1.1 필수 패키지 설치

04장에서 설정한 ROS 2 Humble 환경에서 TurtleBot3에 필요한 추가 패키지를 설치합니다.

```bash
source /opt/ros/humble/setup.bash
sudo apt update
```

Gazebo Classic 기반 Humble 패키지, 지도 생성 및 자율주행 의존성을 설치합니다.

```bash
sudo apt install -y git python3-colcon-common-extensions python3-rosdep
sudo apt install -y ros-humble-gazebo-ros-pkgs
sudo apt install -y ros-humble-cartographer ros-humble-cartographer-ros
sudo apt install -y ros-humble-navigation2 ros-humble-nav2-bringup
```

> 이 실습은 원본 교육자료의 Humble용 `turtlebot3_gazebo` 실행 방법을 기준으로 합니다. Gazebo Harmonic용 `ros_gz` 환경과 Gazebo Classic용 `gazebo_ros` 환경은 서로 다른 구성이므로 혼용하지 않습니다. 다른 Gazebo 버전을 사용하는 경우 해당 버전에 맞는 공식 설치 절차를 확인해야 합니다.

### 1.2 TurtleBot3 Workspace 구성

```bash
mkdir -p ~/turtlebot3_ws/src
cd ~/turtlebot3_ws/src
```

기본 TurtleBot3 패키지가 없는 경우에만 내려받습니다. 이미 설치된 경우 해당 명령은 건너뜁니다.

```bash
[ -d DynamixelSDK ] || git clone -b humble https://github.com/ROBOTIS-GIT/DynamixelSDK.git
[ -d turtlebot3_msgs ] || git clone -b humble https://github.com/ROBOTIS-GIT/turtlebot3_msgs.git
[ -d turtlebot3 ] || git clone -b humble https://github.com/ROBOTIS-GIT/turtlebot3.git
```

### 1.3 Simulation Package 설치

```bash
cd ~/turtlebot3_ws/src
[ -d turtlebot3_simulations ] || git clone -b humble https://github.com/ROBOTIS-GIT/turtlebot3_simulations.git
```

Workspace 구성:

```text
turtlebot3_ws/
└── src/
    ├── DynamixelSDK/
    ├── turtlebot3_msgs/
    ├── turtlebot3/
    └── turtlebot3_simulations/
```

### 1.4 의존성 설치 및 빌드

rosdep을 처음 사용하는 PC에서만 초기화합니다.

```bash
if [ ! -f /etc/ros/rosdep/sources.list.d/20-default.list ]; then
  sudo rosdep init
fi
rosdep update
```

```bash
cd ~/turtlebot3_ws
rosdep install --from-paths src --ignore-src -r -y --rosdistro humble
colcon build --symlink-install
```

PC의 메모리가 부족하거나 빌드 중 멈추는 경우, 위 빌드 명령 대신 아래 명령을 사용합니다.

```bash
colcon build --symlink-install --executor sequential
```

### 1.5 환경 설정 및 패키지 확인

```bash
source ~/turtlebot3_ws/install/setup.bash
ros2 pkg list | grep turtlebot3
```

주요 패키지:

```text
turtlebot3_gazebo
turtlebot3_fake_node
turtlebot3_teleop
turtlebot3_bringup
turtlebot3_cartographer
turtlebot3_navigation2
```

### 1.6 TurtleBot3 시뮬레이션 전용 환경

04장에서 설정한 ROS 2 자동 환경 설정에 더해 TurtleBot3 workspace를 새 터미널마다 불러옵니다. 시뮬레이션 명령 앞에 다음 두 줄을 포함했습니다.

```bash
source ~/turtlebot3_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
```

`ROS_LOCALHOST_ONLY=1`은 노트북 내부의 ROS 2 통신으로 제한하는 시뮬레이션용 설정입니다. 실제 TurtleBot3와 원격 통신할 때는 해당 설정을 해제하고 로봇과 노트북의 ROS_DOMAIN_ID를 맞춰야 합니다.

> 이 실습에 사용하는 모든 터미널의 ROS_DOMAIN_ID가 동일해야 합니다. 실제 로봇 실습과 동시에 실행하지 않습니다.

---

## 2. Gazebo 시뮬레이션 실행

Gazebo는 가상 공간에서 로봇의 움직임, 충돌, 물리 환경 및 센서를 모의하는 시뮬레이터입니다.

세 가지 환경 중 하나를 선택하여 실행합니다. 다른 환경으로 변경할 때는 먼저 실행하던 Gazebo를 완전히 종료합니다.

### 2.1 Empty World

장애물이 없는 공간에서 로봇의 기본 구동을 확인합니다.

**터미널 1**

```bash
source ~/turtlebot3_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_gazebo empty_world.launch.py
```

실행 결과: 빈 공간에 TurtleBot3 Burger 모델이 표시됩니다.

### 2.2 TurtleBot3 World

장애물이 배치된 환경입니다. SLAM 및 Navigation 실습에서 사용할 기본 환경입니다.

**터미널 1**

```bash
source ~/turtlebot3_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=waffle
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

실행 결과: 로봇과 주변 벽 및 장애물이 표시됩니다.

### 2.3 TurtleBot3 House

방과 벽으로 구성된 실내 환경입니다. 복도 주행 및 지도 생성 실습에 사용할 수 있습니다.

**터미널 1**

```bash
source ~/turtlebot3_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=waffle_pi
ros2 launch turtlebot3_gazebo turtlebot3_house.launch.py
```

> House의 가상 환경을 처음 실행하는 경우 모델을 내려받느라 시간이 걸릴 수 있습니다.

| 환경 | 실행 파일 | 실습 목적 |
| --- | --- | --- |
| Empty World | `empty_world.launch.py` | 기본 이동 및 회전 |
| TurtleBot3 World | `turtlebot3_world.launch.py` | 장애물, SLAM, Navigation |
| TurtleBot3 House | `turtlebot3_house.launch.py` | 실내 공간 및 복도 주행 |

---

## 3. 키보드 제어 및 센서 데이터 확인

이후 실습은 **TurtleBot3 World + Waffle**을 기준으로 합니다. 다른 모델을 실행했다면 모든 터미널의 `TURTLEBOT3_MODEL` 값을 그 모델과 같게 변경합니다.

### 3.1 키보드 제어 (Teleoperation)

Gazebo가 실행 중인 상태에서 터미널을 새로 엽니다.

**터미널 2**

```bash
source ~/turtlebot3_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=waffle
ros2 run turtlebot3_teleop teleop_keyboard
```

| 키 | 기능 |
| --- | --- |
| w | 직진 속도 증가 |
| x | 직진 속도 감소 / 후진 |
| a | 왼쪽 방향 회전 속도 증가 |
| d | 오른쪽 방향 회전 속도 증가 |
| s 또는 Space | 정지 |

Gazebo에서 로봇의 움직임을 확인합니다. 키보드 제어를 끝낼 때는 먼저 정지 키를 누른 후 `Ctrl + C`로 종료합니다.

### 3.2 TurtleBot3 센서 및 구동 토픽 확인

**터미널 3**

```bash
source ~/turtlebot3_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
```

```bash
ros2 topic list
```

주요 ROS 2 토픽:

| 토픽 | 메시지 형식 | 데이터 |
| --- | --- | --- |
| `/cmd_vel` | `geometry_msgs/msg/Twist` | 구동 속도 명령 |
| `/scan` | `sensor_msgs/msg/LaserScan` | LiDAR 거리 데이터 |
| `/odom` | `nav_msgs/msg/Odometry` | 위치 및 속도 추정 |
| `/imu` | `sensor_msgs/msg/Imu` | 관성 센서 데이터 |
| `/joint_states` | `sensor_msgs/msg/JointState` | 관절 상태 |
| `/tf` | `tf2_msgs/msg/TFMessage` | 좌표 변환 정보 |
| `/clock` | `rosgraph_msgs/msg/Clock` | 시뮬레이션 시간 |

실제 출력되는 토픽은 로봇 모델과 실행 패키지에 따라 달라질 수 있습니다.

### 3.3 이동 명령 확인

```bash
ros2 topic echo /cmd_vel
```

키보드 제어 터미널에서 로봇을 움직이면 다음과 같은 값이 나타납니다.

```yaml
linear:
  x: 0.10
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 0.0
```

- `linear.x`: 앞뒤 이동 속도 (m/s)
- `angular.z`: 회전 속도 (rad/s)
- 차동구동 이동 로봇은 방향을 유지한 채 옆으로 이동할 수 없습니다.

### 3.4 센서 데이터 및 주기 확인

실행 중인 echo 명령을 `Ctrl + C`로 종료한 후 아래 명령을 하나씩 실행합니다.

**LiDAR 데이터**

```bash
ros2 topic echo /scan
```

**Odometry 데이터**

```bash
ros2 topic echo /odom
```

**IMU 데이터**

```bash
ros2 topic echo /imu
```

**LiDAR 토픽 발행 주기 확인**

```bash
ros2 topic hz /scan
```

`ranges`에 해당하는 LiDAR 거리 측정값, odometry의 위치 및 회전 정보, IMU의 각속도와 가속도 정보를 확인합니다.

### 3.5 RViz2 센서 데이터 시각화

**터미널 4**

```bash
source ~/turtlebot3_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=waffle
ros2 launch turtlebot3_bringup rviz2.launch.py use_sim_time:=True
```

RViz2에서 로봇 모델과 LiDAR 데이터를 확인합니다. 필요한 표시 항목이 없다면 Displays의 **Add** 버튼을 사용합니다.

| 표시 항목 | 용도 |
| --- | --- |
| RobotModel | 로봇 형태 표시 |
| LaserScan | LiDAR 거리 데이터 표시 |
| TF | 각 좌표계 관계 확인 |
| Odometry | 로봇 위치 및 이동 추정 |
| Image | 카메라 영상 (지원 모델 및 토픽이 존재하는 경우) |

SLAM을 실행하기 전에는 Fixed Frame을 `odom`으로 설정할 수 있습니다. SLAM 또는 Nav2의 `map` 좌표계가 생성되면 `map`을 사용합니다. LaserScan의 Topic은 `/scan`으로 설정합니다.

> **Gazebo와 RViz2의 차이:** Gazebo는 가상의 로봇 및 물리 환경을 실행합니다. RViz2는 ROS 2에서 전달받은 로봇 상태와 데이터를 시각화하는 도구이며 자체적으로 물리 환경을 시뮬레이션하지 않습니다.

### 3.6 (선택) 장애물 회피 주행

TurtleBot3 시뮬레이션에는 LiDAR 기반의 간단한 장애물 회피 노드가 포함되어 있습니다.

먼저 키보드 제어 노드를 정지하고 종료합니다. Gazebo는 유지합니다.

```bash
source ~/turtlebot3_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=waffle
ros2 run turtlebot3_gazebo turtlebot3_drive
```

장애물과 가까워질 때 이동 및 회전 동작이 변경되는지 확인합니다.

> 이 방식은 간단한 반응형 장애물 회피이며, 지도를 이용해 목표점까지 경로를 계획하는 Nav2와는 다릅니다. SLAM 또는 Navigation을 시작하기 전에 해당 노드를 종료합니다.

---

## 4. SLAM 시뮬레이션 및 지도 저장

Navigation을 수행하려면 현재 시뮬레이션 환경과 일치하는 지도가 필요합니다. 이미 같은 World에서 생성한 지도가 있다면 이 단계를 건너뛸 수 있습니다.

SLAM(Simultaneous Localization and Mapping)은 센서 정보를 사용해 로봇의 위치를 추정하면서 주변 공간의 지도를 만드는 기술입니다.

### 4.1 Gazebo 실행

**터미널 1 — Gazebo**

```bash
source ~/turtlebot3_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=waffle
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

같은 Gazebo World가 이미 실행 중이면 다시 실행하지 않습니다.

### 4.2 Cartographer 실행

**터미널 2 — SLAM**

```bash
source ~/turtlebot3_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=waffle
ros2 launch turtlebot3_cartographer cartographer.launch.py use_sim_time:=True
```

Cartographer가 LiDAR, 좌표 변환 등의 정보를 이용하여 지도를 생성합니다. RViz2에서 지도 생성 상태를 확인합니다.

### 4.3 키보드로 로봇을 주행하며 지도 생성

**터미널 3 — Teleoperation**

```bash
source ~/turtlebot3_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=waffle
ros2 run turtlebot3_teleop teleop_keyboard
```

로봇을 천천히 움직여 벽과 장애물의 주변 공간을 탐색합니다. 급격한 회전이나 빠른 이동은 피합니다.

### 4.4 지도 저장

지도 생성이 완료되면 로봇을 정지시키고 SLAM 노드를 실행한 상태에서 새 터미널을 엽니다.

**터미널 4 — 지도 저장**

```bash
source ~/turtlebot3_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
mkdir -p ~/maps
ros2 run nav2_map_server map_saver_cli -f ~/maps/tb3_world --ros-args -p use_sim_time:=true
```

### 4.5 저장한 지도 확인

```bash
ls -l ~/maps/tb3_world.*
cat ~/maps/tb3_world.yaml
```

생성 파일:

```text
~/maps/
├── tb3_world.pgm
└── tb3_world.yaml
```

| 파일 | 설명 |
| --- | --- |
| PGM | 2D 점유격자 지도 이미지 |
| YAML | 지도 이미지 경로, 해상도, 원점 등의 설정 |

이미지 파일을 확인합니다.

```bash
xdg-open ~/maps/tb3_world.pgm
```

일반적으로 흰색은 이동 가능한 공간, 검은색은 장애물, 회색은 탐색되지 않은 공간을 나타냅니다.

> 지도 이름 및 저장 경로는 자유롭게 지정할 수 있습니다. Navigation 실행 시 반드시 실제 저장한 YAML 파일을 지정합니다. World에서 만든 지도를 House에서 사용하면 안 됩니다.

---

## 5. Navigation 시뮬레이션

Navigation2(Nav2)는 지도를 기반으로 로봇의 현재 위치를 추정하고, 목표 위치까지 이동할 경로를 생성하며 장애물을 회피하도록 제어하는 ROS 2 자율주행 프레임워크입니다.

```mermaid
flowchart LR
    A[저장한 지도] --> C[AMCL 위치 추정]
    B[LiDAR 및 Odometry] --> C
    C --> E[경로 계획 및 제어]
    D[목표 지점] --> E
    B --> F[Costmap]
    F --> E
    E --> G["/cmd_vel"]
    G --> H[Gazebo 로봇]
```

### 5.1 시뮬레이션 실행

먼저 SLAM, 키보드 제어, 장애물 회피 및 이전 RViz2 실행을 종료합니다. 기존 Gazebo를 종료한 뒤 같은 환경을 다시 실행해도 됩니다.

**터미널 1 — Gazebo**

```bash
source ~/turtlebot3_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=waffle
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

### 5.2 Navigation 노드 실행

**터미널 2 — Navigation2**

```bash
source ~/turtlebot3_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=waffle
ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:=True map:=$HOME/maps/tb3_world.yaml
```

이미 다른 경로에 지도 파일을 저장했다면 `map:=` 뒤에 해당 YAML 경로를 넣습니다. 예를 들어 원본 자료처럼 홈 폴더에 `map.yaml`을 저장한 경우:

```bash
ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:=True map:=$HOME/map.yaml
```

> 위 두 명령어 중 자신의 지도 경로와 일치하는 명령어 하나만 실행합니다.

- `TURTLEBOT3_MODEL`: Gazebo와 Navigation에 사용하는 로봇 모델
- `use_sim_time:=True`: 실제 시계 대신 Gazebo의 시뮬레이션 시간 사용
- `map:=`: Navigation에서 사용할 지도 YAML 경로

### 5.3 초기 자세 추정 (Estimate Initial Pose)

AMCL은 지도와 LiDAR 측정값 등을 이용하여 로봇의 위치 및 방향을 추정합니다. 초기 위치 및 방향을 지정해야 위치 추정을 시작할 수 있습니다.

1. RViz2 상단의 **2D Pose Estimate** 버튼을 선택합니다.
2. Gazebo에 있는 로봇의 실제 가상 위치와 비슷한 지도상의 지점을 클릭합니다.
3. 마우스를 드래그해 로봇이 바라보는 방향을 지정합니다.
4. 지도와 LiDAR 측정 결과가 잘 일치하는지 확인합니다.

초기에 화면에 분포된 작은 화살표 또는 입자는 가능한 로봇 위치의 확률 분포를 나타냅니다.

### 5.4 로봇 위치 추정 확인 (선택)

초기 위치를 지정한 후 필요하면 로봇을 조금 움직여 위치 추정이 수렴하는지 확인합니다.

**터미널 3 — Teleoperation**

```bash
source ~/turtlebot3_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=waffle
ros2 run turtlebot3_teleop teleop_keyboard
```

로봇을 천천히 전진시키거나 회전시킵니다. RViz2에서 이전보다 위치 추정 입자가 좁은 범위로 모이고 LiDAR 데이터가 지도와 일치하는지 확인합니다.

> 목표 지점 주행을 시작하기 전 키보드 제어를 정지하고 `Ctrl + C`로 종료합니다. Nav2와 키보드 제어가 동시에 속도 명령을 발행하지 않도록 합니다.

### 5.5 Costmap 확인

RViz2에 나타나는 Costmap은 로봇이 통과할 공간의 이동 비용을 표시합니다.

| 구분 | 의미 |
| --- | --- |
| Global Costmap | 전체 지도에서 목표점까지의 경로 계획에 사용 |
| Local Costmap | 로봇 주변의 장애물 및 주행 제어에 사용 |
| Inflation | 장애물 주변에 여유 공간을 확보하도록 비용을 증가시키는 영역 |

지도에 없는 장애물이 센서에 감지되면 설정된 Costmap 레이어가 이를 반영할 수 있습니다.

### 5.6 목표 지점 설정 (Navigation Goal)

1. RViz2 상단의 **Nav2 Goal** 또는 **Navigation Goal** 버튼을 선택합니다.
2. 이동 가능한 지도상의 지점을 클릭합니다.
3. 마우스를 드래그하여 도착 지점의 방향을 설정합니다.
4. 생성된 경로 및 로봇의 자율주행을 확인합니다.

확인할 내용:

- 목표 지점까지의 경로가 생성되는가?
- 로봇이 벽과 장애물을 피해서 이동하는가?
- 목표 지점에 도착한 후 정지하는가?
- 설정한 최종 방향으로 회전하는가?

### 5.7 자율주행 관련 데이터 확인

새 터미널에서 환경을 설정합니다.

```bash
source ~/turtlebot3_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
```

```bash
ros2 topic list | grep -E "map|costmap|plan|cmd_vel"
```

주행 중 속도 명령을 확인할 수 있습니다.

```bash
ros2 topic echo /cmd_vel
```

자율주행 액션 확인:

```bash
ros2 action info /navigate_to_pose
```

---

## 6. Fake Node 시뮬레이션

Fake Node는 Gazebo 물리 시뮬레이터 없이 ROS 2의 가상 TurtleBot3 모델을 구동할 수 있는 간단한 시뮬레이션 노드입니다.

센서 모의 없이 기본 로봇 모델, 이동 명령, odometry 및 TF 관계를 테스트할 때 사용합니다.

### 6.1 Fake Node 실행

이전에 실행한 Gazebo, SLAM, Navigation, RViz2 및 Teleoperation을 모두 종료합니다.

**터미널 1**

```bash
source ~/turtlebot3_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_fake_node turtlebot3_fake_node.launch.py
```

RViz2에서 가상 로봇 모델을 확인합니다.

### 6.2 키보드 제어

**터미널 2**

```bash
source ~/turtlebot3_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=burger
ros2 run turtlebot3_teleop teleop_keyboard
```

로봇을 움직이고 RViz2에 나타난 이동 경로를 확인합니다.

### 6.3 Gazebo와 Fake Node 비교

| 항목 | Gazebo | Fake Node |
| --- | --- | --- |
| 로봇 모델 확인 | 가능 | 가능 |
| 기본 이동 및 회전 | 가능 | 가능 |
| 물리 및 충돌 모의 | 가능 | 지원하지 않음 |
| 가상 LiDAR/IMU/카메라 | 지원 모델에 따라 제공 | 지원하지 않음 |
| 센서 기반 SLAM | 가능 | 적합하지 않음 |
| 센서 기반 Navigation | 가능 | 적합하지 않음 |
| 사용 목적 | 가상 환경의 로봇 및 알고리즘 검증 | 기본 구동 및 좌표계 학습 |

---

## 7. 문제 해결

### 7.1 turtlebot3_gazebo 패키지를 찾을 수 없는 경우

```bash
source ~/turtlebot3_ws/install/setup.bash
ros2 pkg prefix turtlebot3_gazebo
```

패키지가 없다면 1장의 설치 및 빌드 순서를 확인합니다.

### 7.2 gazebo_ros 패키지를 찾을 수 없는 경우

이 자료에서 사용하는 Gazebo Classic 기반 Humble 환경이라면:

```bash
sudo apt update
sudo apt install ros-humble-gazebo-ros-pkgs
source /opt/ros/humble/setup.bash
ros2 pkg prefix gazebo_ros
```

### 7.3 로봇이 움직이지 않는 경우

- Teleoperation 터미널이 활성화되어 있는지 확인합니다.
- 모든 터미널에서 동일한 로봇 모델을 설정했는지 확인합니다.
- `/cmd_vel` 토픽에 명령이 발행되는지 확인합니다.
- Gazebo 시뮬레이션이 일시정지 상태가 아닌지 확인합니다.
- 모든 터미널의 ROS_DOMAIN_ID 및 ROS_LOCALHOST_ONLY 설정이 일치하는지 확인합니다.

```bash
ros2 topic info /cmd_vel
ros2 topic echo /cmd_vel
```

### 7.4 RViz2에 LiDAR가 표시되지 않는 경우

```bash
ros2 topic info /scan --verbose
```

- LaserScan 표시의 Topic을 `/scan`으로 설정합니다.
- Fixed Frame 및 TF 연결을 확인합니다.
- 발행자의 QoS가 Best Effort인 경우 RViz2 LaserScan의 Reliability Policy를 Best Effort로 설정합니다.

### 7.5 Navigation이 시작되지 않는 경우

지도 파일을 확인합니다.

```bash
ls -l ~/maps/tb3_world.yaml ~/maps/tb3_world.pgm
```

시뮬레이션 시간과 좌표 변환을 확인합니다.

```bash
ros2 topic echo /clock
```

다른 터미널에서:

```bash
ros2 run tf2_ros tf2_echo map base_footprint
```

- 지도와 Gazebo 환경이 일치하는지 확인합니다.
- 모든 관련 노드에서 시뮬레이션 시간을 사용하는지 확인합니다.
- RViz2에서 초기 위치를 설정했는지 확인합니다.
- 이전 SLAM 노드나 다른 속도 제어 노드가 실행 중이지 않은지 확인합니다.

---

## 실습 완료 체크리스트

- [ ] TurtleBot3 시뮬레이션 패키지 설치 및 빌드
- [ ] Empty World / TurtleBot3 World / House 실행
- [ ] 키보드 구동 및 `/cmd_vel` 토픽 확인
- [ ] LiDAR, Odometry, IMU 정보 확인
- [ ] RViz2에서 로봇 및 센서 정보 시각화
- [ ] (선택) 장애물 회피 주행
- [ ] Cartographer SLAM 지도 생성 및 저장
- [ ] Navigation2 초기 위치 지정 및 목표점 자율주행
- [ ] Fake Node 시뮬레이션 실행

## 다음 실습

시뮬레이션이 완료되면 실제 TurtleBot3에서 SBC Bringup, LiDAR 및 카메라 확인, SLAM, Navigation 실습으로 이어갑니다. YOLO 물체 인식, LiDAR 거리 기반 정지, LLM 연동은 별도의 응용 실습에서 진행할 수 있습니다.

## 참고 자료

- [ROBOTIS TurtleBot3 — PC Setup](https://emanual.robotis.com/docs/en/platform/turtlebot3/quick-start/)
- [ROBOTIS TurtleBot3 — Gazebo Simulation](https://docs.robotis.com/docs/systems/turtlebot3/simulation/gazebo_simulation/)
- [ROBOTIS TurtleBot3 — SLAM Simulation](https://emanual.robotis.com/docs/en/platform/turtlebot3/slam_simulation/)
- [ROBOTIS TurtleBot3 — Navigation Simulation](https://emanual.robotis.com/docs/en/platform/turtlebot3/nav_simulation/)
- [ROBOTIS TurtleBot3 — Fake Node Simulation](https://emanual.robotis.com/docs/en/platform/turtlebot3/fakenode_simulation/)
- [TurtleBot3 Simulations GitHub (Humble)](https://github.com/ROBOTIS-GIT/turtlebot3_simulations/tree/humble)
