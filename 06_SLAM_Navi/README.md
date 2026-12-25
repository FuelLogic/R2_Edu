# 06. TurtleBot3 SLAM 및 Navigation (Cartographer & Nav2)

**FuelLogic(퓰로직) | ROS 2 Humble | Ubuntu 22.04 LTS**

TurtleBot3를 이용하여 주변 환경의 지도를 생성하고 저장한 뒤, 저장한 지도를 기반으로 로봇의 위치를 추정하고 목표 지점까지 자율주행합니다.

시뮬레이션(Gazebo)과 실제 로봇(Raspberry Pi) 모두 동일한 ROS 2 기반 SLAM 및 Navigation 절차를 사용합니다. 두 환경의 차이는 로봇 실행 방법, 통신 설정, 시뮬레이션 시간 사용 여부입니다.

> 선수 학습: [04_ROS_Install](../04_ROS_Install/README.md), [05_Simulator](../05_Simulator/README.md). ROS 2 및 TurtleBot3 Workspace가 설치된 상태에서 진행합니다.

## 목차

1. [SLAM과 Navigation의 이해](#1-slam과-navigation의-이해)
2. [실습 환경 설정](#2-실습-환경-설정)
3. [TurtleBot3 실행](#3-turtlebot3-실행)
4. [SLAM 실행 및 지도 생성](#4-slam-실행-및-지도-생성)
5. [지도 저장 및 확인](#5-지도-저장-및-확인)
6. [Navigation2 자율주행](#6-navigation2-자율주행)
7. [실습 종료](#7-실습-종료)
8. [문제 해결](#8-문제-해결)
9. [심화 학습](#9-심화-학습)

---

## 1. SLAM과 Navigation의 이해

### 1.1 SLAM (지도 생성 및 위치 추정)

SLAM(Simultaneous Localization and Mapping)은 로봇이 자신의 위치를 추정하면서 동시에 주변 환경의 지도를 만드는 기술입니다.

TurtleBot3는 LiDAR로 주변 벽과 장애물까지의 거리를 측정하고, Odometry 및 좌표계 정보를 이용해 이동량을 추정합니다. 이 과정에서는 Cartographer 2D를 사용합니다.

| 정보 | ROS 2 토픽 | 역할 |
| --- | --- | --- |
| LiDAR | `/scan` | 벽과 장애물까지의 거리 측정 |
| Odometry | `/odom` | 바퀴 회전 등에 기반한 이동 정보와 위치 추정 |
| IMU | `/imu` | 각속도 및 가속도 측정 (알고리즘 설정에 따라 사용) |
| TF | `/tf`, `/tf_static` | 로봇과 센서 사이의 좌표계 관계 |
| Map | `/map` | SLAM으로 생성한 2차원 지도 |

### 1.2 Navigation (자율주행)

Navigation2(Nav2)는 저장된 지도를 활용하여 로봇의 위치를 추정하고, 목표 지점까지의 경로를 계산하며, 센서로 감지한 장애물을 고려하여 로봇을 제어하는 ROS 2 프레임워크입니다.

```mermaid
flowchart LR
    A["LiDAR / Odometry / TF"] --> B["SLAM<br/>Cartographer"]
    B --> C["지도 저장<br/>PGM + YAML"]
    C --> D["Navigation2<br/>AMCL / Costmap / 경로 계획"]
    A --> D
    E["목표 지점"] --> D
    D --> F["/cmd_vel"]
    F --> G["TurtleBot3"]
```

| 구분 | SLAM | Navigation |
| --- | --- | --- |
| 목표 | 알지 못하는 공간의 지도 생성 및 위치 추정 | 저장된 지도에서 위치 추정 및 목표점 이동 |
| 사용하는 패키지 | turtlebot3_cartographer | turtlebot3_navigation2 |
| 로봇 구동 방법 | 키보드 제어로 공간 탐색 | RViz2에서 목표 설정 후 자율주행 |
| 결과 | 지도 파일(PGM, YAML) | 목표 지점까지의 경로 및 주행 결과 |

---

## 2. 실습 환경 설정

### 2.1 실습 환경 선택

아래 두 환경 중 하나를 선택합니다. 시뮬레이션을 먼저 완료한 후 실제 로봇 실습으로 진행하는 것을 권장합니다.

| 구분 | A. Gazebo 시뮬레이션 | B. 실제 TurtleBot3 |
| --- | --- | --- |
| 로봇 실행 | 노트북의 Gazebo | Raspberry Pi의 Bringup |
| SLAM / Navigation / RViz2 | 노트북 | 노트북(Remote PC) |
| 통신 범위 | 동일 PC 내부 | 동일 로컬 네트워크 |
| ROS_LOCALHOST_ONLY | 1 | 0 |
| use_sim_time | true | false |
| 지도 저장 경로 | `~/maps/tb3_world` | `~/map/map` |

> [!IMPORTANT]
> 시뮬레이션과 실제 로봇은 동시에 실행하지 않습니다. 환경을 전환할 때는 이전 Gazebo, Bringup, SLAM, Nav2, 키보드 제어 등 관련 프로세스를 종료하고 터미널 설정을 다시 적용합니다. 실제 로봇 실습 중에는 주변을 확인하고 비상 정지 수단을 준비합니다.

### 2.2 ROS 2 및 Workspace 환경 확인

`~/.bashrc`에 ROS 2와 TurtleBot3 Workspace 환경이 등록되어 있다면 다음 source 명령은 생략합니다.

ROS 2 명령이 실행되지 않거나 패키지를 찾을 수 없는 경우 해당 터미널에서 실행합니다.

```bash
source /opt/ros/humble/setup.bash
if [ -f ~/turtlebot3_ws/install/setup.bash ]; then
    source ~/turtlebot3_ws/install/setup.bash
fi
```

Workspace 경로가 다른 경우 자신의 경로로 변경합니다.

### 2.3 실습 공통 환경변수

새 터미널을 사용할 때마다 선택한 환경에 해당하는 블록을 적용합니다. 기존에 `.bashrc`에 같은 값이 등록되어 있다면 중복해서 설정하지 않아도 됩니다. 단, 실제 로봇과 시뮬레이션을 전환할 때는 반드시 값을 확인합니다.

**A. Gazebo 시뮬레이션 — 노트북의 모든 실습 터미널**

```bash
export ROS_DOMAIN_ID=30
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=waffle
export USE_SIM_TIME=true
export MAP_PREFIX="$HOME/maps/tb3_world"
```

**B. 실제 TurtleBot3 — 노트북의 모든 실습 터미널**

```bash
export ROS_DOMAIN_ID=30
export ROS_LOCALHOST_ONLY=0
export TURTLEBOT3_MODEL=waffle
export USE_SIM_TIME=false
export MAP_PREFIX="$HOME/map/map"
```

- `ROS_DOMAIN_ID`: 같은 실습 조의 노트북과 로봇은 동일한 값을 사용합니다. 여러 조가 동시에 진행한다면 강사가 지정한 값을 사용합니다.
- `TURTLEBOT3_MODEL`: 자신의 로봇에 맞게 `burger`, `waffle`, `waffle_pi` 중 하나를 선택합니다. 본 자료에서는 Waffle을 사용합니다.
- `USE_SIM_TIME`: ROS 2 자체의 환경변수가 아니라 이 교육자료에서 시간을 선택하기 위해 만든 변수입니다. launch 명령의 `use_sim_time` 인자로 전달합니다.
- `MAP_PREFIX`: 지도 저장 위치와 파일 이름입니다. 확장자(.yaml/.pgm)는 포함하지 않습니다.

설정을 확인합니다.

```bash
printenv ROS_DOMAIN_ID ROS_LOCALHOST_ONLY TURTLEBOT3_MODEL USE_SIM_TIME MAP_PREFIX
```

---

## 3. TurtleBot3 실행

선택한 실습 환경에 따라 **3.1 또는 3.2 중 하나만** 진행합니다.

### 3.1 A. Gazebo 시뮬레이션

**터미널 1 — Remote PC (노트북)**

2.3의 시뮬레이션 환경 설정을 완료한 상태에서 실행합니다.

```bash
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

05장에서 같은 TurtleBot3 World와 Waffle 모델을 이미 실행했다면 다시 실행하지 않습니다. Fake Node, 장애물 회피 노드, 이전 키보드 제어 및 별도로 실행한 RViz2는 종료합니다.

### 3.2 B. 실제 TurtleBot3 Bringup

**터미널 1 — Remote PC에서 Raspberry Pi에 SSH 접속**

![TurtleBot3 실제 로봇 실습](images/map.jpg)

노트북과 Raspberry Pi를 동일한 로컬 네트워크에 연결합니다.

```bash
read -rp "TurtleBot3 IP 주소: " ROBOT_IP
read -rp "Raspberry Pi 사용자 이름: " ROBOT_USER
ssh "$ROBOT_USER@$ROBOT_IP"
```

SSH 접속이 완료되면 **Raspberry Pi 터미널**에서 로봇의 통신 환경을 설정합니다. 필요한 경우 2.2의 source 명령으로 ROS 2 환경을 불러옵니다.

```bash
export ROS_DOMAIN_ID=30
export ROS_LOCALHOST_ONLY=0
export TURTLEBOT3_MODEL=waffle
ros2 launch turtlebot3_bringup robot.launch.py
```

Bringup은 로봇의 모터와 LiDAR 등을 초기화하고 센서 데이터를 ROS 2를 통해 발행합니다. 이미 실행 중이라면 중복 실행하지 않습니다.

```mermaid
flowchart LR
    A["TurtleBot3 SBC<br/>LiDAR / OpenCR / IMU<br/>robot.launch.py"] -->|"센서 데이터 및 TF"| B["Remote PC<br/>Cartographer / Nav2 / RViz2"]
    B -->|"/cmd_vel"| A
```

SSH 접속이나 Raspberry Pi 설치 방법은 [04_ROS_Install](../04_ROS_Install/README.md)을 참고합니다.

### 3.3 센서 데이터 확인 (공통)

이후 과정은 Gazebo와 실제 로봇에서 동일합니다.

**터미널 2 — Remote PC**

2.3에서 선택한 실습 환경을 적용한 후 실행합니다.

```bash
ros2 topic list
```

`/scan`, `/odom`, `/imu`, `/cmd_vel`, `/tf` 등 로봇의 토픽이 보이는지 확인합니다. 일부 토픽은 모델과 구성에 따라 다를 수 있습니다.

```bash
ros2 topic hz /scan
```

LiDAR 데이터 수신 주기(Hz)가 표시되면 `Ctrl + C`로 종료합니다. Odometry도 확인합니다.

```bash
ros2 topic echo /odom --once
```

---

## 4. SLAM 실행 및 지도 생성

### 4.1 Cartographer 실행

**터미널 2 — Remote PC**

선택한 환경에 해당하는 `USE_SIM_TIME` 값을 설정했는지 확인하고 실행합니다.

```bash
ros2 launch turtlebot3_cartographer cartographer.launch.py use_sim_time:="$USE_SIM_TIME"
```

기본 실행 설정에서는 RViz2도 함께 열립니다.

| RViz2 표시 항목 | 확인 내용 |
| --- | --- |
| Map | 생성 중인 지도 |
| LaserScan | LiDAR가 측정한 벽과 장애물 |
| RobotModel | 로봇의 모델 |
| TF | 각 좌표계 사이의 관계 |

RViz2가 자동으로 실행되지 않는 경우 새 터미널에서 환경 설정 후 `rviz2`를 실행합니다. Fixed Frame을 `map`으로 설정하고 Map과 LaserScan을 추가합니다. Topic은 각각 `/map`, `/scan`을 선택합니다. 시뮬레이션에서는 RViz2 역시 시뮬레이션 시간을 사용해야 합니다.

터미널 1(로봇 실행)과 터미널 2(Cartographer)는 지도 생성이 완료될 때까지 유지합니다.

### 4.2 키보드 주행

**터미널 3 — Remote PC**

2.3의 환경 설정을 적용한 후 새 터미널에서 실행합니다.

```bash
ros2 run turtlebot3_teleop teleop_keyboard
```

![TurtleBot3 지도 생성 실습](images/create_map.jpg)

키보드 제어 터미널을 선택하고 영문 입력 상태에서 조작합니다.

```text
        W
    A   S   D
        X
```

| 키 | 기능 |
| --- | --- |
| W | 전진 방향으로 선속도 증가 |
| X | 후진 방향으로 선속도 변화 |
| A | 좌회전 방향으로 각속도 증가 |
| D | 우회전 방향으로 각속도 변화 |
| S 또는 Space | 정지 명령 |
| Ctrl + C | 키보드 제어 종료 |

W, X, A, D는 목표 속도를 단계적으로 변경하기 때문에 현재 속도에 따라 한 번 눌러도 즉시 이동 방향이 바뀌지 않을 수 있습니다. 방향을 전환할 때는 먼저 정지하는 것을 권장합니다.

### 4.3 지도 생성 방법

1. 로봇 주변의 사람과 장애물을 확인합니다.
2. 천천히 전진하며 RViz2에서 지도가 생성되는지 확인합니다.
3. 낮은 속도로 회전하면서 주변 공간을 탐색합니다.
4. 벽면과 방의 모서리 등 필요한 영역을 충분히 탐색합니다.
5. 가능하면 이전에 방문했던 장소를 다시 지나 지도 정합 상태를 확인합니다.
6. 필요한 영역의 지도 생성이 완료되면 S 또는 Space를 눌러 정지합니다.

> 벽이나 사람에게 너무 가까이 접근하지 않고 급가속과 급회전을 피합니다. 실제 로봇이 예상과 다르게 움직이거나 제어가 끊기면 실습을 중단하고 안전하게 정지시킵니다.

---

## 5. 지도 저장 및 확인

### 5.1 지도 저장

**터미널 4 — Remote PC**

로봇을 정지한 상태에서 Cartographer가 실행 중인지 확인합니다. 새 터미널에서 2.3의 환경 설정을 적용한 후 실행합니다.

```bash
mkdir -p "$(dirname "$MAP_PREFIX")"
ros2 run nav2_map_server map_saver_cli -f "$MAP_PREFIX" --ros-args -p use_sim_time:="$USE_SIM_TIME"
```

### 5.2 저장한 파일 확인

```bash
ls -lh "${MAP_PREFIX}.pgm" "${MAP_PREFIX}.yaml"
cat "${MAP_PREFIX}.yaml"
xdg-open "${MAP_PREFIX}.pgm"
```

실습 환경에 따라 다음 위치에 지도 파일이 생성됩니다.

```text
Gazebo:
~/maps/
├── tb3_world.pgm
└── tb3_world.yaml

실제 TurtleBot3:
~/map/
├── map.pgm
└── map.yaml
```

| 파일 | 역할 |
| --- | --- |
| PGM | 2차원 점유격자 지도 이미지 |
| YAML | 이미지 경로, 해상도, 원점, 점유 판정 기준 등의 지도 설정 |

2차원 점유격자 지도(Occupancy Grid Map)는 공간의 점유 상태를 격자로 표시합니다.

| 색상 | 의미 |
| --- | --- |
| 흰색 | 장애물이 없는 공간 |
| 검은색 | 벽 또는 장애물이 있는 공간 |
| 회색 | 탐색하지 않았거나 상태를 알 수 없는 공간 |

- `resolution`: 한 픽셀이 실제 공간에서 나타내는 거리(m/pixel). 예를 들어 0.05는 5cm입니다.
- `origin`: 지도 원점의 위치와 방향.
- `image`: 지도 이미지 파일 경로.

> PGM과 YAML 파일은 함께 보관합니다. 실제 공간에서 생성한 지도와 Gazebo World에서 생성한 지도는 서로 바꿔 사용하지 않습니다. 기존 지도 경로가 다른 경우 `MAP_PREFIX`를 실제 저장 위치에 맞게 변경합니다.

---

## 6. Navigation2 자율주행

### 6.1 SLAM 종료 및 로봇 실행 유지

지도 저장이 완료되었는지 먼저 확인합니다.

1. 터미널 3에서 S 또는 Space로 로봇을 정지합니다.
2. 터미널 3에서 `Ctrl + C`로 키보드 제어를 종료합니다.
3. 터미널 2에서 `Ctrl + C`로 Cartographer 및 함께 열린 RViz2를 종료합니다.
4. 터미널 1의 Gazebo 또는 Raspberry Pi Bringup은 유지합니다.

로봇 실행을 종료한 경우 [3. TurtleBot3 실행](#3-turtlebot3-실행)의 해당 환경을 다시 실행합니다.

### 6.2 Navigation2 실행

**터미널 2 — Remote PC**

2.3에서 선택한 설정과 지도 파일을 확인한 후 실행합니다.

```bash
ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:="$USE_SIM_TIME" map:="${MAP_PREFIX}.yaml"
```

- Gazebo 시뮬레이션: `use_sim_time:=true`, Gazebo 지도 사용.
- 실제 TurtleBot3: `use_sim_time:=false`, 실제 공간 지도 사용.

```mermaid
flowchart LR
    A["저장된 지도"] --> C["AMCL 위치 추정"]
    B["LiDAR / Odometry / TF"] --> C
    C --> E["경로 계획 및 제어"]
    B --> F["Costmap"]
    F --> E
    D["목표 지점"] --> E
    E --> G["/cmd_vel"]
    G --> H["TurtleBot3"]
```

### 6.3 초기 자세 추정 (Estimate Initial Pose)

AMCL(Adaptive Monte Carlo Localization)은 저장된 지도와 LiDAR 측정값 등을 이용하여 로봇의 현재 위치 및 방향을 추정합니다. 일반적인 TurtleBot3 Navigation 실습에서는 먼저 초기 자세를 지정합니다.

1. RViz2 상단의 **2D Pose Estimate**를 선택합니다.
2. Gazebo 또는 실제 공간의 로봇 위치와 유사한 지도상의 지점을 클릭합니다.
3. 마우스를 드래그하여 로봇이 바라보는 방향을 설정합니다.
4. LiDAR 데이터와 지도상의 벽 및 장애물이 잘 일치하는지 확인합니다.

초기 위치 주변에 작은 화살표 또는 입자가 분포한다면 가능한 로봇 위치의 확률 분포를 표시하는 것입니다.

필요하면 4.2의 키보드 제어를 다시 실행해 로봇을 천천히 움직여 위치 추정이 수렴하도록 합니다. 비교 후 즉시 정지하고 키보드 제어를 종료합니다.

> Nav2와 키보드 제어 노드가 동시에 `/cmd_vel`에 명령을 발행하지 않도록 주의합니다.

### 6.4 Costmap 확인

Costmap은 로봇이 공간을 통과할 때의 이동 비용을 표현합니다.

| 구분 | 의미 |
| --- | --- |
| Global Costmap | 전체 지도에서 목표 지점까지 경로를 계획하는 데 사용 |
| Local Costmap | 로봇 주변 장애물과 이동 제어를 위해 사용 |
| Inflation | 장애물 주변의 비용을 높여 여유 공간을 확보하도록 하는 영역 |

지도에 없는 장애물도 센서로 감지되면 Costmap의 설정된 레이어에 반영될 수 있습니다.

### 6.5 목표 지점 설정 (Navigation Goal)

1. RViz2 상단의 **Nav2 Goal** 또는 **Navigation Goal**을 선택합니다.
2. 지도에서 이동 가능한 지점을 클릭합니다.
3. 마우스를 드래그하여 목표 위치에서 로봇이 바라볼 방향을 지정합니다.
4. 경로가 생성되고 로봇이 목표 지점까지 이동하는 모습을 확인합니다.

실제 로봇에서는 주변을 정리하고 짧은 거리의 목표부터 테스트합니다.

확인할 내용:

- 목표 지점까지의 경로가 생성되는가?
- 장애물을 회피하며 이동하는가?
- 설정한 위치에 도착하여 정지하는가?
- 지정한 목표 방향으로 회전하는가?

### 6.6 자율주행 관련 ROS 2 데이터 확인

**새 터미널 — Remote PC**

2.3의 환경 설정을 적용한 후 확인합니다.

```bash
ros2 topic list | grep -E "map|costmap|plan|cmd_vel"
ros2 action info /navigate_to_pose
```

주행 명령의 선속도와 각속도를 확인합니다.

```bash
ros2 topic echo /cmd_vel
```

확인이 끝나면 `Ctrl + C`로 종료합니다.

---

## 7. 실습 종료

1. 진행 중인 Navigation 목표를 취소하고 로봇이 정지했는지 확인합니다.
2. 속도 명령을 발행하는 키보드 제어를 종료합니다.
3. 터미널 2에서 Navigation2를 `Ctrl + C`로 종료합니다.
4. 터미널 1에서 Gazebo 또는 Raspberry Pi Bringup을 `Ctrl + C`로 종료합니다.
5. 실제 로봇을 사용하는 경우 강사의 안내에 따라 전원을 안전하게 종료합니다.

실제 로봇 통신으로 전환하기 전에는 `ROS_LOCALHOST_ONLY=0` 및 적절한 모델, 통신 도메인 설정을 다시 확인합니다.

---

## 8. 문제 해결

| 문제 | 확인 및 해결 방법 |
| --- | --- |
| 패키지를 찾을 수 없음 | 2.2의 source 설정 및 05의 Workspace 빌드 확인 |
| 실제 로봇 토픽이 보이지 않음 | 동일 네트워크, Bringup, ROS_DOMAIN_ID 및 ROS_LOCALHOST_ONLY 확인 |
| 시뮬레이션 로봇 토픽이 보이지 않음 | Gazebo 실행, 모든 터미널의 도메인 및 localhost 설정 확인 |
| RViz2에서 LiDAR가 표시되지 않음 | Topic을 /scan으로 지정하고 발행자 QoS에 맞게 Reliability Policy를 Best Effort로 설정 |
| 지도가 생성되지 않음 | /scan, /odom, /tf 수신 및 Cartographer 로그 확인 |
| 지도가 비뚤어지거나 중복됨 | 속도를 낮추고 TF, 센서 상태 및 탐색 경로 확인 |
| 지도 저장 실패 | SLAM이 실행 중인지, /map이 발행되는지, 저장 디렉터리 및 시간이 올바른지 확인 |
| Nav2에서 위치 추정이 안 됨 | 지도와 환경 일치 여부, 2D Pose Estimate, LiDAR 및 TF 확인 |
| 경로가 생성되지 않음 | 초기 자세, Costmap, 목표 지점 및 충돌 영역 확인 |

### 8.1 패키지 확인

```bash
ros2 pkg list | grep -E 'turtlebot3_cartographer|turtlebot3_teleop|turtlebot3_navigation2|nav2_map_server'
```

이미 소스 빌드로 설치했다면 중복 설치하지 않습니다. 패키지가 없다면 먼저 [05_Simulator](../05_Simulator/README.md)의 설치 및 빌드 절차를 확인합니다. APT 방식으로 설치하는 환경에서는 Remote PC에서 다음을 사용할 수 있습니다.

```bash
sudo apt update
sudo apt install ros-humble-turtlebot3-cartographer ros-humble-turtlebot3-teleop ros-humble-turtlebot3-navigation2 ros-humble-nav2-map-server
```

### 8.2 통신 및 센서 확인

```bash
printenv ROS_DOMAIN_ID ROS_LOCALHOST_ONLY TURTLEBOT3_MODEL USE_SIM_TIME MAP_PREFIX
ros2 node list
ros2 topic list
ros2 topic info /scan --verbose
```

좌표 변환 확인:

```bash
ros2 run tf2_ros tf2_echo map base_footprint
```

시뮬레이션의 경우 Gazebo 시간 발행 여부도 확인합니다.

```bash
ros2 topic echo /clock
```

### 8.3 지도 파일 확인

```bash
ls -lh "${MAP_PREFIX}.yaml" "${MAP_PREFIX}.pgm"
cat "${MAP_PREFIX}.yaml"
```

이전 SLAM 또는 키보드 제어가 계속 실행 중인지 확인합니다. 명령어를 실행하는 터미널의 설정과 Nav2에 전달한 지도 경로가 올바른지도 확인합니다.

---

## 9. 심화 학습

Cartographer의 설정 파일은 LiDAR 거리 범위, 스캔 정합, IMU 사용, 지도 최적화 등에 영향을 줍니다.

패키지의 설정 위치를 확인합니다.

```bash
ros2 pkg prefix --share turtlebot3_cartographer
```

대표적인 설정 파일은 `config/turtlebot3_lds_2d.lua`입니다. 설치 버전과 로봇 구성에 따라 파일 이름 및 설정이 다를 수 있습니다.

| 주요 파라미터 | 의미 |
| --- | --- |
| TRAJECTORY_BUILDER_2D.min_range | 사용하는 최소 LiDAR 거리 |
| TRAJECTORY_BUILDER_2D.max_range | 사용하는 최대 LiDAR 거리 |
| TRAJECTORY_BUILDER_2D.missing_data_ray_length | 최대 범위를 넘는 관측을 처리하는 광선 길이 |
| TRAJECTORY_BUILDER_2D.use_imu_data | IMU 데이터 활용 여부 |
| TRAJECTORY_BUILDER_2D.use_online_correlative_scan_matching | 실시간 상관 스캔 매칭 사용 여부 |
| TRAJECTORY_BUILDER_2D.motion_filter.max_angle_radians | 스캔 삽입을 결정하는 회전량 기준 중 하나 |
| POSE_GRAPH.optimize_every_n_nodes | 전역 지도 최적화 간격 |
| POSE_GRAPH.constraint_builder.min_score | 스캔 정합 결과 채택을 위한 최소 점수 |
| POSE_GRAPH.constraint_builder.global_localization_min_score | 전역 정합 결과 채택을 위한 최소 점수 |

기초 실습은 기본 설정으로 진행합니다. 파라미터를 변경할 경우 원본을 보관하고 한 가지 설정씩 변경하여 결과를 비교합니다.

---

## 실습 완료 체크리스트

- [ ] 실습 환경을 선택하고 통신 및 시간 설정을 확인했다.
- [ ] Gazebo 또는 실제 TurtleBot3를 실행했다.
- [ ] LiDAR 및 Odometry 토픽을 확인했다.
- [ ] Cartographer와 RViz2를 실행하고 키보드 주행으로 지도를 생성했다.
- [ ] PGM과 YAML 파일을 저장하고 지도 의미를 설명할 수 있다.
- [ ] Navigation2를 실행하고 초기 위치 및 방향을 설정했다.
- [ ] Global / Local Costmap과 주행 경로를 확인했다.
- [ ] 목표 지점을 설정하고 자율주행 결과를 확인했다.

## 참고 자료

- [ROBOTIS 공식 TurtleBot3 SLAM 문서](https://docs.robotis.com/docs/systems/turtlebot3/slam/)
- [ROBOTIS TurtleBot3 SLAM Simulation](https://emanual.robotis.com/docs/en/platform/turtlebot3/slam_simulation/)
- [ROBOTIS TurtleBot3 Navigation Simulation](https://emanual.robotis.com/docs/en/platform/turtlebot3/nav_simulation/)
- [Nav2 공식 문서](https://docs.nav2.org/)
