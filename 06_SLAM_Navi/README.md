# 06. SLAM 및 Navigation 시뮬레이션 (Cartographer & Nav2)

**FuelLogic(퓰로직) | ROS 2 자율주행 로봇 실습 교육**

05 챕터에서 실행한 TurtleBot3 Gazebo 환경을 기반으로 로봇 주변의 지도를 생성하고 저장한 뒤, 저장한 지도를 활용하여 목표 지점까지 자율주행합니다.

> 선수 학습: [05_Simulator](../05_Simulator/README.md). TurtleBot3 시뮬레이션 패키지 설치 및 빌드, Gazebo 실행, 키보드 제어, LiDAR와 RViz2 실습을 완료한 상태로 시작합니다. 모든 명령은 노트북(Remote PC)에서 실행하며 실제 로봇은 구동하지 않습니다.

## 실습 환경

| 구분 | 사용 환경 |
| --- | --- |
| ROS 2 | Humble |
| 시뮬레이터 | Gazebo |
| 로봇 | TurtleBot3 Waffle |
| 가상 환경 | TurtleBot3 World |
| 지도 생성 | Cartographer |
| 자율주행 | Navigation2 (Nav2) |
| 시각화 | RViz2 |

## 공통 환경 설정

05장에서 ROS 2와 TurtleBot3 Workspace를 이미 설치했으므로 다시 설치하지 않습니다. `~/.bashrc`에 ROS 2 및 Workspace 환경이 등록되어 있다면 새 터미널에서 자동으로 불러와집니다.

명령어가 인식되지 않거나 패키지를 찾을 수 없다면 해당 터미널에서 아래 명령어를 실행합니다.

```bash
source /opt/ros/humble/setup.bash
source ~/turtlebot3_ws/install/setup.bash
```

패키지 설치 여부 확인 (필요한 경우):

```bash
ros2 pkg prefix turtlebot3_cartographer
ros2 pkg prefix turtlebot3_navigation2
```

패키지가 없다면 05장의 의존성 설치 및 빌드를 확인합니다.

> 시뮬레이션 명령이 실제 로봇에 전달되지 않도록 각 실행 터미널에서 `ROS_LOCALHOST_ONLY=1`을 적용합니다. 모든 터미널의 ROS_DOMAIN_ID는 동일해야 하며, 실제 로봇과 동시에 구동하지 않습니다.

## 목차

1. [SLAM 시뮬레이션 및 지도 저장](#1-slam-시뮬레이션-및-지도-저장)
2. [Navigation 시뮬레이션](#2-navigation-시뮬레이션)
3. [문제 해결](#3-문제-해결)

---

## 1. SLAM 시뮬레이션 및 지도 저장

Navigation을 수행하려면 현재 시뮬레이션 환경과 일치하는 지도가 필요합니다. 이미 같은 World에서 생성한 지도가 있다면 이 단계를 건너뛸 수 있습니다.

SLAM(Simultaneous Localization and Mapping)은 센서 정보를 사용해 로봇의 위치를 추정하면서 주변 공간의 지도를 만드는 기술입니다.

### 1.1 Gazebo 실행

**터미널 1 — Gazebo**

```bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=waffle
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

같은 Gazebo World와 Waffle 모델이 이미 실행 중이면 다시 실행하지 않습니다. 05에서 사용한 Fake Node, 장애물 회피, 키보드 제어 및 별도로 실행한 RViz2는 먼저 종료합니다.

### 1.2 Cartographer 실행

**터미널 2 — SLAM**

```bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=waffle
ros2 launch turtlebot3_cartographer cartographer.launch.py use_sim_time:=True
```

Cartographer가 LiDAR, 좌표 변환 등의 정보를 이용하여 지도를 생성합니다. RViz2에서 지도 생성 상태를 확인합니다.

### 1.3 키보드로 로봇을 주행하며 지도 생성

**터미널 3 — Teleoperation**

```bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=waffle
ros2 run turtlebot3_teleop teleop_keyboard
```

로봇을 천천히 움직여 벽과 장애물의 주변 공간을 탐색합니다. 급격한 회전이나 빠른 이동은 피합니다.

### 1.4 지도 저장

지도 생성이 완료되면 로봇을 정지시키고 SLAM 노드를 실행한 상태에서 새 터미널을 엽니다.

**터미널 4 — 지도 저장**

```bash
export ROS_LOCALHOST_ONLY=1
mkdir -p ~/maps
ros2 run nav2_map_server map_saver_cli -f ~/maps/tb3_world --ros-args -p use_sim_time:=true
```

### 1.5 저장한 지도 확인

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

## 2. Navigation 시뮬레이션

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

### 2.1 시뮬레이션 실행

먼저 지도 저장이 완료되었는지 확인하고 SLAM, 키보드 제어, 장애물 회피 및 이전 RViz2 실행을 종료합니다. 동일한 Gazebo World와 Waffle 모델이 계속 실행 중이면 터미널 1은 유지하고 2.2로 이동합니다. Gazebo를 종료했다면 아래 명령어로 다시 실행합니다.

**터미널 1 — Gazebo**

```bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=waffle
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

### 2.2 Navigation 노드 실행

**터미널 2 — Navigation2**

```bash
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

### 2.3 초기 자세 추정 (Estimate Initial Pose)

AMCL은 지도와 LiDAR 측정값 등을 이용하여 로봇의 위치 및 방향을 추정합니다. 초기 위치 및 방향을 지정해야 위치 추정을 시작할 수 있습니다.

1. RViz2 상단의 **2D Pose Estimate** 버튼을 선택합니다.
2. Gazebo에 있는 로봇의 실제 가상 위치와 비슷한 지도상의 지점을 클릭합니다.
3. 마우스를 드래그해 로봇이 바라보는 방향을 지정합니다.
4. 지도와 LiDAR 측정 결과가 잘 일치하는지 확인합니다.

초기에 화면에 분포된 작은 화살표 또는 입자는 가능한 로봇 위치의 확률 분포를 나타냅니다.

### 2.4 로봇 위치 추정 확인 (선택)

초기 위치를 지정한 후 필요하면 로봇을 조금 움직여 위치 추정이 수렴하는지 확인합니다.

**터미널 3 — Teleoperation**

```bash
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=waffle
ros2 run turtlebot3_teleop teleop_keyboard
```

로봇을 천천히 전진시키거나 회전시킵니다. RViz2에서 이전보다 위치 추정 입자가 좁은 범위로 모이고 LiDAR 데이터가 지도와 일치하는지 확인합니다.

> 목표 지점 주행을 시작하기 전 키보드 제어를 정지하고 `Ctrl + C`로 종료합니다. Nav2와 키보드 제어가 동시에 속도 명령을 발행하지 않도록 합니다.

### 2.5 Costmap 확인

RViz2에 나타나는 Costmap은 로봇이 통과할 공간의 이동 비용을 표시합니다.

| 구분 | 의미 |
| --- | --- |
| Global Costmap | 전체 지도에서 목표점까지의 경로 계획에 사용 |
| Local Costmap | 로봇 주변의 장애물 및 주행 제어에 사용 |
| Inflation | 장애물 주변에 여유 공간을 확보하도록 비용을 증가시키는 영역 |

지도에 없는 장애물이 센서에 감지되면 설정된 Costmap 레이어가 이를 반영할 수 있습니다.

### 2.6 목표 지점 설정 (Navigation Goal)

1. RViz2 상단의 **Nav2 Goal** 또는 **Navigation Goal** 버튼을 선택합니다.
2. 이동 가능한 지도상의 지점을 클릭합니다.
3. 마우스를 드래그하여 도착 지점의 방향을 설정합니다.
4. 생성된 경로 및 로봇의 자율주행을 확인합니다.

확인할 내용:

- 목표 지점까지의 경로가 생성되는가?
- 로봇이 벽과 장애물을 피해서 이동하는가?
- 목표 지점에 도착한 후 정지하는가?
- 설정한 최종 방향으로 회전하는가?

### 2.7 자율주행 관련 데이터 확인

새 터미널에서 아래 시뮬레이션용 환경 변수를 설정합니다. (상단의 공통 환경 설정 참고)

```bash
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

## 3. 문제 해결

### 3.1 Navigation이 시작되지 않는 경우

지도 파일을 확인합니다.

```bash
ls -l ~/maps/tb3_world.yaml ~/maps/tb3_world.pgm
```

시뮬레이션 시간과 좌표 변환을 확인합니다.

```bash
export ROS_LOCALHOST_ONLY=1
ros2 topic echo /clock
```

다른 터미널에서 (공통 환경 설정 후):

```bash
export ROS_LOCALHOST_ONLY=1
ros2 run tf2_ros tf2_echo map base_footprint
```

- 지도와 Gazebo 환경이 일치하는지 확인합니다.
- 모든 관련 노드에서 시뮬레이션 시간을 사용하는지 확인합니다.
- RViz2에서 초기 위치를 설정했는지 확인합니다.
- 이전 SLAM 노드나 다른 속도 제어 노드가 실행 중이지 않은지 확인합니다.

---

## 실습 완료 체크리스트

- [ ] Gazebo의 TurtleBot3 World 및 Waffle 모델 확인
- [ ] Cartographer 실행 및 RViz2 지도 생성 확인
- [ ] 키보드 제어를 통한 지도 탐색
- [ ] PGM 및 YAML 지도 파일 저장 및 확인
- [ ] Navigation2 실행 및 시뮬레이션 시간 설정
- [ ] 2D Pose Estimate를 통한 초기 위치 지정
- [ ] Local / Global Costmap 및 경로 확인
- [ ] Nav2 Goal을 이용한 목표점 자율주행

## 다음 실습

실제 TurtleBot3에서 SBC Bringup과 센서 데이터를 확인한 후 SLAM, Navigation을 적용합니다.

## 참고 자료

- [ROBOTIS TurtleBot3 — SLAM Simulation](https://emanual.robotis.com/docs/en/platform/turtlebot3/slam_simulation/)
- [ROBOTIS TurtleBot3 — Navigation Simulation](https://emanual.robotis.com/docs/en/platform/turtlebot3/nav_simulation/)
- [Navigation2 공식 문서](https://docs.nav2.org/)
