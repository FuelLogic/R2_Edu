# 05. TurtleBot3 시뮬레이션 (Gazebo & RViz2)

**FuelLogic(퓰로직) | ROS 2 자율주행 로봇 실습 교육**

실제 TurtleBot3를 사용하기 전에 Gazebo 가상 환경에서 로봇을 구동하고 센서 데이터를 확인하며 RViz2로 시각화합니다. Fake Node를 활용한 가상 모델 구동까지 실습합니다.

## 실습 환경

| 항목 | 환경 |
| --- | --- |
| 운영체제 | Ubuntu 22.04 LTS |
| ROS | ROS 2 Humble |
| 시뮬레이터 | Gazebo (Humble용 TurtleBot3 시뮬레이션) |
| 시각화 | RViz2 |
| 로봇 모델 | TurtleBot3 Burger / Waffle / Waffle Pi |

> 이번 챕터의 모든 명령어는 **노트북(Remote PC)** 에서 실행합니다. 실제 TurtleBot3나 Raspberry Pi를 실행할 필요가 없습니다. 실습 중 실제 로봇에 제어 명령이 전달되지 않도록 실제 로봇의 Bringup은 종료하고 시뮬레이션 전용 ROS 2 통신 환경을 사용합니다.

> 선수 학습: [04_ROS_Install](../04_ROS_Install/README.md)을 완료하여 ROS 2 Humble 및 기본 통신 환경이 설정된 상태에서 시작합니다.

## 목차

1. [TurtleBot3 시뮬레이션 패키지 설치](#1-turtlebot3-시뮬레이션-패키지-설치)
2. [Gazebo 시뮬레이션 실행](#2-gazebo-시뮬레이션-실행)
3. [키보드 제어 및 센서 데이터 확인](#3-키보드-제어-및-센서-데이터-확인)
4. [Fake Node 시뮬레이션](#4-fake-node-시뮬레이션)
5. [문제 해결](#5-문제-해결)

---

## 1. TurtleBot3 시뮬레이션 패키지 설치

### 1.1 필수 패키지 설치

04장에서 설정한 ROS 2 Humble 환경에서 TurtleBot3에 필요한 추가 패키지를 설치합니다.

```bash
source /opt/ros/humble/setup.bash
sudo apt update
```

Gazebo Classic 기반 Humble 패키지와 TurtleBot3 전체 Workspace 빌드에 필요한 의존성을 설치합니다. Cartographer 및 Navigation2는 다음 챕터에서도 사용합니다.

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

장애물이 배치된 환경입니다. 다음 챕터인 [06_SLAM_Navi](../06_SLAM_Navi/README.md)에서도 사용할 기본 환경입니다.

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

Fixed Frame을 `odom`으로 설정하고 LaserScan의 Topic은 `/scan`으로 설정합니다. 지도 좌표계는 다음 챕터에서 다룹니다.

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

## 4. Fake Node 시뮬레이션

Fake Node는 Gazebo 물리 시뮬레이터 없이 ROS 2의 가상 TurtleBot3 모델을 구동할 수 있는 간단한 시뮬레이션 노드입니다.

센서 모의 없이 기본 로봇 모델, 이동 명령, odometry 및 TF 관계를 테스트할 때 사용합니다.

### 4.1 Fake Node 실행

이전에 실행한 Gazebo, RViz2, Teleoperation 및 장애물 회피 노드를 모두 종료합니다.

**터미널 1**

```bash
source ~/turtlebot3_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_fake_node turtlebot3_fake_node.launch.py
```

RViz2에서 가상 로봇 모델을 확인합니다.

### 4.2 키보드 제어

**터미널 2**

```bash
source ~/turtlebot3_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=burger
ros2 run turtlebot3_teleop teleop_keyboard
```

로봇을 움직이고 RViz2에 나타난 이동 경로를 확인합니다.

### 4.3 Gazebo와 Fake Node 비교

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

## 5. 문제 해결

### 5.1 turtlebot3_gazebo 패키지를 찾을 수 없는 경우

```bash
source ~/turtlebot3_ws/install/setup.bash
ros2 pkg prefix turtlebot3_gazebo
```

패키지가 없다면 1장의 설치 및 빌드 순서를 확인합니다.

### 5.2 gazebo_ros 패키지를 찾을 수 없는 경우

이 자료에서 사용하는 Gazebo Classic 기반 Humble 환경이라면:

```bash
sudo apt update
sudo apt install ros-humble-gazebo-ros-pkgs
source /opt/ros/humble/setup.bash
ros2 pkg prefix gazebo_ros
```

### 5.3 로봇이 움직이지 않는 경우

- Teleoperation 터미널이 활성화되어 있는지 확인합니다.
- 모든 터미널에서 동일한 로봇 모델을 설정했는지 확인합니다.
- `/cmd_vel` 토픽에 명령이 발행되는지 확인합니다.
- Gazebo 시뮬레이션이 일시정지 상태가 아닌지 확인합니다.
- 모든 터미널의 ROS_DOMAIN_ID 및 ROS_LOCALHOST_ONLY 설정이 일치하는지 확인합니다.

```bash
ros2 topic info /cmd_vel
ros2 topic echo /cmd_vel
```

### 5.4 RViz2에 LiDAR가 표시되지 않는 경우

```bash
ros2 topic info /scan --verbose
```

- LaserScan 표시의 Topic을 `/scan`으로 설정합니다.
- Fixed Frame 및 TF 연결을 확인합니다.
- 발행자의 QoS가 Best Effort인 경우 RViz2 LaserScan의 Reliability Policy를 Best Effort로 설정합니다.


---

## 실습 완료 체크리스트

- [ ] TurtleBot3 시뮬레이션 패키지 설치 및 빌드
- [ ] Empty World / TurtleBot3 World / House 실행
- [ ] 키보드 구동 및 `/cmd_vel` 토픽 확인
- [ ] LiDAR, Odometry, IMU 정보 확인
- [ ] RViz2에서 로봇 및 센서 정보 시각화
- [ ] (선택) 장애물 회피 주행
- [ ] Fake Node 시뮬레이션 실행

## 다음 실습

다음 챕터: [06_SLAM_Navi — SLAM 및 Navigation 시뮬레이션](../06_SLAM_Navi/README.md)

05에서 구성한 TurtleBot3 Workspace와 Gazebo 환경을 그대로 사용하여 지도 생성, 위치 추정 및 자율주행을 실습합니다.

## 참고 자료

- [ROBOTIS TurtleBot3 — PC Setup](https://emanual.robotis.com/docs/en/platform/turtlebot3/quick-start/)
- [ROBOTIS TurtleBot3 — Gazebo Simulation](https://docs.robotis.com/docs/systems/turtlebot3/simulation/gazebo_simulation/)
- [ROBOTIS TurtleBot3 — Fake Node Simulation](https://emanual.robotis.com/docs/en/platform/turtlebot3/fakenode_simulation/)
- [TurtleBot3 Simulations GitHub (Humble)](https://github.com/ROBOTIS-GIT/turtlebot3_simulations/tree/humble)
