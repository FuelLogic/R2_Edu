# 06. SLAM & Navigation — 시뮬레이션 실습

**FuelLogic (퓰로직) | ROS 2 Humble | Ubuntu 22.04 LTS | Gazebo Classic**

이번 장에서는 Gazebo의 TurtleBot3를 이용하여 지도를 생성하고 저장한 뒤, 저장된 지도에서 로봇의 위치를 추정하고 목표 지점까지 자율주행합니다.

> 선수 학습: [04. ROS 2 설치](../04_ROS_Install/README.md), [05. Simulator](../05_Simulator/README.md). 패키지 설치, Gazebo 기본 실행 방법, 키보드 조작, 센서 토픽 및 RViz2의 기본 사용법은 앞의 장에서 완료한 것으로 가정합니다. 실제 로봇 실습은 [07. TurtleBot3](../07_TurtleBot3/README.md)에서 진행합니다.

## 목차

1. [SLAM과 Navigation의 이해](#1-slam과-navigation의-이해)
2. [시뮬레이션 환경 준비](#2-시뮬레이션-환경-준비)
3. [SLAM 실행 및 지도 생성](#3-slam-실행-및-지도-생성)
4. [지도 저장 및 확인](#4-지도-저장-및-확인)
5. [Navigation2 자율주행](#5-navigation2-자율주행)
6. [실습 종료](#6-실습-종료)
7. [문제 해결](#7-문제-해결)
8. [심화 학습](#8-심화-학습)

---

## 1. SLAM과 Navigation의 이해

### 1.1 SLAM (Simultaneous Localization and Mapping)

SLAM은 로봇이 자신의 위치를 추정하면서 동시에 주변 환경의 지도를 만드는 기술입니다. 이번 실습에서는 Cartographer 2D를 사용합니다.

05장에서 확인한 LiDAR, Odometry, TF 데이터를 활용하여 로봇의 이동량과 주변 구조를 추정하고, 2차원 점유격자 지도(Occupancy Grid Map)를 `/map` 토픽으로 발행합니다. IMU 사용 여부는 Cartographer의 설정에 따라 달라집니다.

### 1.2 Navigation (자율주행)

Navigation2(Nav2)는 저장된 지도에서 로봇의 위치를 추정하고 목표 지점까지의 경로를 계획하며, 센서로 감지한 장애물을 고려해 로봇을 제어하는 ROS 2 프레임워크입니다.

```mermaid
flowchart LR
    A["LiDAR / Odometry / TF"] --> B["Cartographer SLAM"]
    B --> C["지도 저장: PGM + YAML"]
    C --> D["Nav2"]
    A --> D
    E["목표 지점"] --> D
    D --> F["/cmd_vel"]
    F --> G["TurtleBot3"]
```

| 구분 | SLAM | Navigation |
| --- | --- | --- |
| 목적 | 지도 생성 및 위치 추정 | 저장된 지도에서 위치 추정 및 목표점 이동 |
| 패키지 | turtlebot3_cartographer | turtlebot3_navigation2 |
| 로봇 구동 | 키보드로 공간 탐색 | 목표 지점 설정 후 자율주행 |
| 결과 | PGM, YAML 지도 파일 | 주행 경로 및 목표 도달 |

---

## 2. 시뮬레이션 환경 준비

### 2.1 공통 환경변수

모든 실습 터미널은 Remote PC(노트북)에서 실행합니다. 새 터미널마다 아래 환경을 적용합니다. 동일한 값이 이미 `~/.bashrc`에 등록되어 있으면 생략할 수 있습니다.

```bash
export ROS_DOMAIN_ID=30
export ROS_LOCALHOST_ONLY=1
export TURTLEBOT3_MODEL=waffle
```

강사가 다른 ROS_DOMAIN_ID를 지정했다면 그 값을 사용합니다. 모델을 변경할 경우 모든 터미널에 동일한 모델을 설정합니다.

ROS 2 명령 또는 패키지를 찾지 못할 때만 다음 명령으로 환경을 불러옵니다.

```bash
source /opt/ros/humble/setup.bash
if [ -f ~/turtlebot3_ws/install/setup.bash ]; then
    source ~/turtlebot3_ws/install/setup.bash
fi
```

> 시뮬레이션에서는 Gazebo의 시간을 사용하므로 SLAM과 Navigation 실행 시 `use_sim_time:=true`를 지정합니다.

### 2.2 Gazebo 실행

**터미널 1 — Gazebo**

05장에서 같은 World와 Waffle 모델을 실행한 상태라면 이 단계는 생략합니다. Fake Node, 장애물 회피 노드, 이전 키보드 제어, 독립 실행 RViz2는 종료합니다.

```bash
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

Gazebo 창이 열리면 로봇이 정상적으로 표시되고 시뮬레이션이 일시 정지되어 있지 않은지 확인합니다.

---

## 3. SLAM 실행 및 지도 생성

### 3.1 Cartographer 실행

**터미널 2 — SLAM**

```bash
ros2 launch turtlebot3_cartographer cartographer.launch.py use_sim_time:=true
```

기본 launch 설정에서는 RViz2가 함께 열립니다. 생성 중인 지도가 표시되는지 확인합니다.

| RViz2 항목 | 설정 또는 확인 내용 |
| --- | --- |
| Fixed Frame | `map` |
| Map | Topic: `/map` |
| LaserScan | 지도와 LiDAR 데이터가 일치하는지 확인 |

RViz2가 자동 실행되지 않는 경우에만 새 터미널에서 다음 명령을 실행하고 위 표시 항목을 설정합니다.

```bash
rviz2 --ros-args -p use_sim_time:=true
```

터미널 1과 2는 지도 생성 중 계속 실행합니다.

### 3.2 키보드로 공간 탐색

**터미널 3 — Teleop**

```bash
ros2 run turtlebot3_teleop teleop_keyboard
```

키보드 조작 방법은 [05. Simulator](../05_Simulator/README.md)를 참고합니다.

1. Gazebo World의 벽과 장애물 주변을 천천히 탐색합니다.
2. RViz2에서 새로운 공간이 지도에 표시되는지 확인합니다.
3. 급격한 회전을 피하고, 아직 탐색하지 않은 영역으로 이동합니다.
4. 가능하면 이전에 방문한 위치를 다시 지나가 지도 정합 상태를 비교합니다.
5. 충분히 탐색했다면 S 또는 Space로 정지합니다.

---

## 4. 지도 저장 및 확인

### 4.1 지도 저장

**터미널 4 — Map Saver**

Cartographer가 실행 중이고 로봇이 정지한 상태에서 지도를 저장합니다.

```bash
mkdir -p ~/maps
ros2 run nav2_map_server map_saver_cli -f ~/maps/tb3_world --ros-args -p use_sim_time:=true
```

### 4.2 지도 파일 확인

```bash
ls -lh ~/maps/tb3_world.pgm ~/maps/tb3_world.yaml
cat ~/maps/tb3_world.yaml
xdg-open ~/maps/tb3_world.pgm
```

```text
~/maps/
├── tb3_world.pgm
└── tb3_world.yaml
```

| 파일 | 역할 |
| --- | --- |
| PGM | 점유격자 지도 이미지 |
| YAML | 이미지 경로, 해상도, 원점 및 점유 판정 기준 |

기본적인 점유격자 지도에서 흰색은 이동 가능한 공간, 검은색은 장애물, 회색은 아직 알 수 없는 공간을 의미합니다.

YAML 파일의 주요 항목:

- `image`: 지도 이미지 파일 경로
- `resolution`: 한 픽셀이 나타내는 공간의 크기(m/pixel). 0.05는 5cm를 의미합니다.
- `origin`: 지도 원점의 위치(x, y)와 방향(yaw).
- `occupied_thresh`, `free_thresh`: 점유 및 비점유 판정 기준.

> PGM과 YAML 파일은 함께 보관합니다. 실제 로봇에서 생성한 지도와 시뮬레이션 지도는 서로 교체하여 사용하지 않습니다.

---

## 5. Navigation2 자율주행

### 5.1 SLAM에서 Navigation으로 전환

지도 파일이 정상적으로 저장되었는지 확인합니다.

1. 터미널 3에서 로봇을 정지한 후 Ctrl+C로 Teleop을 종료합니다.
2. 터미널 2에서 Ctrl+C로 Cartographer 및 함께 열린 RViz2를 종료합니다.
3. 따로 실행한 RViz2가 있다면 종료합니다.
4. 터미널 1의 Gazebo는 계속 실행합니다.

### 5.2 Navigation2 실행

**터미널 2 — Navigation**

```bash
ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:=true map:=$HOME/maps/tb3_world.yaml
```

```mermaid
flowchart LR
    A["저장된 지도"] --> C["AMCL 위치 추정"]
    B["LiDAR / Odometry / TF"] --> C
    B --> F["Costmap"]
    C --> E["경로 계획 및 제어"]
    F --> E
    D["목표 지점"] --> E
    E --> G["/cmd_vel"]
    G --> H["TurtleBot3"]
```

### 5.3 초기 위치 및 방향 설정 (2D Pose Estimate)

AMCL(Adaptive Monte Carlo Localization)은 센서 정보와 저장된 지도를 이용하여 로봇의 위치 및 방향을 추정합니다.

1. RViz2 상단의 **2D Pose Estimate**를 클릭합니다.
2. Gazebo에서 로봇이 있는 위치에 대응하는 지도상의 지점을 클릭합니다.
3. 로봇이 바라보는 방향으로 마우스를 드래그합니다.
4. LiDAR 측정값과 지도상의 벽이 잘 일치하는지 확인합니다.

위치 주변에 분포하는 입자는 AMCL이 추정하는 여러 가능한 자세를 나타냅니다.

필요하면 Navigation 목표를 실행하지 않은 상태에서 Teleop으로 로봇을 조금 움직여 위치 추정이 수렴하도록 합니다. 정지 후 Teleop을 종료합니다.

### 5.4 Costmap 확인

| 구분 | 역할 |
| --- | --- |
| Global Costmap | 전체 지도에서 목표점까지의 경로 계획 |
| Local Costmap | 로봇 주변의 장애물 처리와 이동 제어 |
| Inflation | 장애물 주변에 높은 이동 비용을 설정하여 여유 공간 확보 |

RViz2에서 지도 위에 표시된 Costmap을 확인하고 벽이나 장애물에 접근할 때 이동 비용이 어떻게 달라지는지 관찰합니다.

### 5.5 Navigation Goal 설정

1. RViz2 상단의 **Nav2 Goal** 또는 **Navigation Goal**을 클릭합니다.
2. 주행 가능한 지도상의 지점을 클릭합니다.
3. 마우스를 드래그하여 도착 시 로봇의 방향을 지정합니다.
4. 로봇이 계산된 경로를 따라 목표 지점으로 이동하는지 확인합니다.

다른 위치에도 목표를 설정하여 경로가 달라지는지 비교합니다.

### 5.6 자율주행 데이터 확인

**새 터미널**

```bash
ros2 topic list | grep -E 'map|costmap|plan|cmd_vel'
ros2 action info /navigate_to_pose
ros2 topic echo /cmd_vel
```

Navigation 중 선속도와 각속도가 변화하는 모습을 확인합니다. 확인 후 Ctrl+C로 종료합니다.

---

## 6. 실습 종료

1. Navigation 목표를 취소하고 로봇이 정지했는지 확인합니다.
2. 키보드 제어가 실행 중이라면 종료합니다.
3. 터미널 2에서 Navigation2를 종료합니다.
4. 터미널 1에서 Gazebo를 종료합니다.

실제 로봇 실습으로 넘어가기 전에는 모든 시뮬레이션 노드를 종료합니다.

---

## 7. 문제 해결

| 증상 | 확인 사항 |
| --- | --- |
| 패키지를 찾을 수 없음 | [05. Simulator](../05_Simulator/README.md)의 설치 및 빌드 환경 |
| SLAM 지도 생성 실패 | Gazebo 실행 여부, /scan, /odom, TF, 시뮬레이션 시간 |
| RViz2의 시간 또는 TF 오류 | use_sim_time:=true 및 Fixed Frame: map |
| 지도 저장 실패 | Cartographer 실행 여부, /map 발행, 저장 경로 |
| AMCL 위치 추정 실패 | Gazebo World와 지도 일치 여부, 2D Pose Estimate |
| 경로 생성 실패 | 초기 위치, 목표 위치, Costmap, 장애물 |
| 로봇이 서로 다른 속도 명령을 받음 | 이전 Teleop 또는 장애물 회피 노드 종료 여부 |

필요한 경우 다음 명령으로 확인합니다.

```bash
ros2 topic echo /clock --once
ros2 topic info /map
ros2 run tf2_ros tf2_echo map base_footprint
```

TF 확인은 SLAM 또는 Nav2를 실행한 후 진행합니다. 기본 센서 및 QoS 관련 문제는 [05. Simulator](../05_Simulator/README.md)를 참고합니다.

---

## 8. 심화 학습

Cartographer 파라미터는 LiDAR 범위, 스캔 매칭, 지도 최적화 등에 영향을 줍니다.

```bash
ros2 pkg prefix --share turtlebot3_cartographer
```

대표적인 설정 파일은 `config/turtlebot3_lds_2d.lua`입니다. 실제 파일은 설치 버전에 따라 다를 수 있습니다.

| 파라미터 | 의미 |
| --- | --- |
| TRAJECTORY_BUILDER_2D.min_range / max_range | 사용하는 LiDAR 거리 범위 |
| TRAJECTORY_BUILDER_2D.missing_data_ray_length | 최대 범위를 넘는 관측 처리 길이 |
| TRAJECTORY_BUILDER_2D.use_imu_data | IMU 데이터 사용 여부 |
| TRAJECTORY_BUILDER_2D.use_online_correlative_scan_matching | 실시간 상관 스캔 매칭 사용 여부 |
| TRAJECTORY_BUILDER_2D.motion_filter.max_angle_radians | 스캔 삽입 판단의 회전량 기준 |
| POSE_GRAPH.optimize_every_n_nodes | 전역 지도 최적화 간격 |
| POSE_GRAPH.constraint_builder.min_score | 스캔 정합 결과 채택 최소 점수 |
| POSE_GRAPH.constraint_builder.global_localization_min_score | 전역 정합 결과 채택 최소 점수 |

기초 실습에서는 기본 설정을 사용합니다. 심화 실습에서 수정할 경우 원본을 보관하고 한 번에 한 가지 값을 변경하여 결과를 비교합니다.

## 실습 완료 체크리스트

- [ ] Gazebo에서 시뮬레이션 SLAM을 실행했다.
- [ ] 지도를 생성하고 PGM, YAML 파일을 저장했다.
- [ ] Nav2를 실행하고 AMCL 초기 자세를 설정했다.
- [ ] Global / Local Costmap 및 계획된 경로를 확인했다.
- [ ] 목표 지점으로 자율주행하고 정상적으로 정지했다.

**다음 장:** [07. 실제 TurtleBot3 실습](../07_TurtleBot3/README.md)

## 참고 자료

- [ROBOTIS TurtleBot3 SLAM Simulation](https://emanual.robotis.com/docs/en/platform/turtlebot3/slam_simulation/)
- [ROBOTIS TurtleBot3 Navigation Simulation](https://emanual.robotis.com/docs/en/platform/turtlebot3/nav_simulation/)
- [Nav2 공식 문서](https://docs.nav2.org/)
