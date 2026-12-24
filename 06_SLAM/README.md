# 06. TurtleBot3 SLAM 실습

> FuelLogic | ROS2 Humble | Ubuntu 22.04 LTS

## 1. SLAM이란?

SLAM(Simultaneous Localization and Mapping)은 로봇이 처음 방문하는 공간에서 자신의 위치를 추정하면서 동시에 지도를 만드는 기술입니다.

TurtleBot3는 LiDAR로 장애물까지의 거리를 측정하고, 바퀴의 회전 정보로 이동량을 계산합니다. Cartographer는 이러한 센서 정보와 좌표계 정보를 이용하여 2차원 지도를 생성합니다.

| 정보 | ROS2 토픽 | 역할 |
| --- | --- | --- |
| LiDAR | `/scan` | 벽과 장애물까지의 거리 측정 |
| Odometry | `/odom` | 바퀴 회전에 따른 이동량과 위치 추정 |
| IMU | `/imu` | 각속도 및 가속도 측정 (SLAM 설정에 따라 활용) |
| TF | `/tf`, `/tf_static` | 로봇과 센서 사이의 좌표계 관계 전달 |
| Map | `/map` | SLAM으로 생성한 지도 |

이번 실습에서는 TurtleBot3를 키보드로 직접 움직이면서 지도를 생성하고 저장합니다. 목표 지점까지 스스로 이동하는 Navigation은 다음 단계에서 학습합니다.

## 2. 실습 환경

- Remote PC: Ubuntu 22.04, ROS2 Humble (학생 PC)
- TurtleBot3 SBC: Raspberry Pi, ROS2 Humble
- SLAM 알고리즘: Cartographer 2D
- 시각화 도구: RViz2
- 로봇과 PC가 동일한 로컬 네트워크에 연결되어 있어야 합니다.

### 시스템 구성

```text
TurtleBot3 (Raspberry Pi)         Remote PC
┌─────────────────────┐          ┌─────────────────────┐
│ LiDAR / OpenCR / IMU │          │ Cartographer (SLAM) │
│ robot.launch.py     │ ───────> │ RViz2 (지도 확인)   │
│                     │ <─────── │ 키보드 제어 (/cmd_vel)│
└─────────────────────┘          └─────────────────────┘
```

### 환경변수 설정

이 문서는 **Burger 모델, ROS_DOMAIN_ID=30**을 예시로 사용합니다. 실제 로봇에 맞게 모델을 변경하세요.

| TurtleBot3 모델 | 환경변수 값 |
| --- | --- |
| Burger | `burger` |
| Waffle | `waffle` |
| Waffle Pi | `waffle_pi` |

**모든 터미널과 Raspberry Pi에서 ROS_DOMAIN_ID를 동일하게 설정해야 합니다.** 다른 실습 조가 있다면 강사가 지정한 번호를 사용하세요.

새 터미널을 열 때마다 ROS2 환경을 불러옵니다. TurtleBot3 패키지를 소스로 빌드한 경우, 자신의 워크스페이스도 불러와야 합니다.

```bash
source /opt/ros/humble/setup.bash
if [ -f ~/turtlebot3_ws/install/setup.bash ]; then
    source ~/turtlebot3_ws/install/setup.bash
fi
export ROS_DOMAIN_ID=30
export TURTLEBOT3_MODEL=waffle
```

> 워크스페이스 이름이 다르다면 `~/turtlebot3_ws`를 자신의 경로로 변경하세요. 위 설정은 각 단계의 명령어에도 포함되어 있습니다.

## 3. TurtleBot3 실행 (Bringup)

![TurtleBot3 로봇](./images/map.jpg)

### 터미널 1 — Raspberry Pi 접속

Remote PC에서 터미널을 열고(`Ctrl + Alt + T`) Raspberry Pi의 IP 주소를 입력합니다.

```bash
read -rp "TurtleBot3 IP 주소: " ROBOT_IP
ssh ubuntu@"$ROBOT_IP"
```

> Raspberry Pi의 사용자 이름이 ubuntu가 아니라면 자신의 사용자 이름으로 변경하세요.

SSH 접속이 완료되면 **Raspberry Pi 터미널에서** 다음 명령어를 실행합니다.

```bash
source /opt/ros/humble/setup.bash
if [ -f ~/turtlebot3_ws/install/setup.bash ]; then
    source ~/turtlebot3_ws/install/setup.bash
fi
export ROS_DOMAIN_ID=30
export TURTLEBOT3_MODEL=waffle
ros2 launch turtlebot3_bringup robot.launch.py
```

Bringup은 로봇의 모터와 LiDAR 등을 초기화하고 센서 데이터를 ROS2로 전달합니다. 이미 동일한 환경에서 Bringup을 실행 중이면 다시 실행하지 않아도 됩니다.

**실행 중인 터미널은 종료하지 마세요.**

## 4. 센서 데이터 확인

### 터미널 2 — Remote PC

새 터미널을 열고 다음 명령어를 실행합니다.

```bash
source /opt/ros/humble/setup.bash
if [ -f ~/turtlebot3_ws/install/setup.bash ]; then
    source ~/turtlebot3_ws/install/setup.bash
fi
export ROS_DOMAIN_ID=30
export TURTLEBOT3_MODEL=waffle

ros2 topic list
```

토픽 목록에서 다음 항목이 존재하는지 확인합니다.

- `/scan` : LiDAR 센서 데이터
- `/odom` : 로봇의 이동 정보
- `/imu` : IMU 센서 데이터
- `/cmd_vel` : 로봇 속도 명령
- `/tf` : 좌표계 변환 정보

LiDAR 센서 데이터가 계속 수신되는지 확인합니다.

```bash
ros2 topic hz /scan
```

주기적으로 수신 주파수(Hz)가 표시되면 LiDAR 데이터를 받고 있는 것입니다. 확인 후 `Ctrl + C`를 누릅니다.

Odometry 메시지도 한 번 확인해 봅니다.

```bash
ros2 topic echo /odom --once
```

## 5. SLAM 실행

### 터미널 2 — Remote PC (노트북)

Cartographer SLAM 노드를 실행합니다.

```bash
ros2 launch turtlebot3_cartographer cartographer.launch.py
```

기본 실행 설정에서는 RViz2도 함께 열립니다.

### RViz2에서 확인할 내용

- Map: 생성 중인 지도
- LaserScan: LiDAR가 측정한 벽과 장애물
- RobotModel: 로봇 모델
- TF: 각 좌표계 사이의 관계

RViz2가 열리지 않는다면 새 터미널에서 같은 ROS 환경을 설정하고 `rviz2`를 실행한 후, Fixed Frame을 `map`으로 지정하고 Map 및 LaserScan 디스플레이를 추가합니다. 토픽은 각각 `/map`, `/scan`으로 선택합니다.

> SLAM을 실행하는 동안 터미널 1(Bringup)과 터미널 2(Cartographer)를 유지합니다.

## 6. 키보드로 로봇 조작하기

### 터미널 3 — Remote PC (노트북)
![TurtleBot3 지도생성](./images/create_map.jpg)

새 터미널을 열고 키보드 제어 노드를 실행합니다.
## 실습 전 환경 설정

ROS 2 및 TurtleBot3 환경이 `~/.bashrc`에 설정되어 있다면 아래 과정은 생략합니다.

만약 `ros2` 명령어가 실행되지 않거나 TurtleBot3 패키지를 찾을 수 없는 경우, 다음 명령어를 실행하여 환경을 불러옵니다.

```bash
source /opt/ros/humble/setup.bash
source ~/turtlebot3_ws/install/setup.bash
```

> 워크스페이스 경로가 다른 경우 자신의 환경에 맞게 수정합니다.

Raspberry Pi와 노트북의 `ROS_DOMAIN_ID`는 동일하게 설정해야 합니다.

```bash
export ROS_DOMAIN_ID=30
```

## 키보드를 이용한 로봇 제어

**실행 위치: Remote PC (노트북)**

새 터미널을 열고 키보드 제어 노드를 실행합니다.

```bash
export TURTLEBOT3_MODEL=waffle
ros2 run turtlebot3_teleop teleop_keyboard
```

> 명령어가 정상적으로 실행되지 않는 경우, 상단의 '실습 전 환경 설정'을 확인합니다.


키보드 조작 방법은 다음과 같습니다.

```text
        W
    A   S   D
        X
```

| 키 | 기능 |
| --- | --- |
| W | 선속도 증가 (전진 방향) |
| X | 선속도 감소 (후진 방향) |
| A | 각속도 증가 (좌회전 방향) |
| D | 각속도 감소 (우회전 방향) |
| S 또는 Space | 즉시 정지 명령 |
| Ctrl + C | 키보드 제어 종료 |

영문 입력 상태에서 키보드 제어 터미널을 클릭한 뒤 조작합니다. W, X, A, D는 한 번 누를 때마다 목표 속도를 변경하는 방식이므로 현재 속도에 따라 바로 방향이 바뀌지 않을 수 있습니다.

### 지도 생성 방법

1. 로봇 주변에 사람이나 충돌 위험이 없는지 확인합니다.
2. 낮은 속도로 전진하며 RViz2에 지도가 생성되는지 확인합니다.
3. 로봇을 천천히 회전하여 주변 환경을 측정합니다.
4. 벽면과 공간의 모서리까지 탐색합니다.
5. 가능하면 처음 방문했던 장소로 다시 이동해 지도의 정합 상태를 확인합니다.
6. 원하는 공간의 지도가 완성되면 S 또는 Space를 눌러 정지합니다.

**주의:** 급가속과 급회전을 피하고 벽이나 사람에게 가까이 접근하지 않습니다. 제어가 끊겼거나 로봇이 예상과 다르게 움직이면 실습을 중단하고 강사의 안내에 따라 정지시킵니다.

## 7. 지도 저장하기

### 터미널 4 — Remote PC

로봇을 정지한 상태에서 SLAM 노드가 실행 중인지 확인합니다.

새 터미널에서 지도 저장 명령어를 실행합니다.

```bash
source /opt/ros/humble/setup.bash
if [ -f ~/turtlebot3_ws/install/setup.bash ]; then
    source ~/turtlebot3_ws/install/setup.bash
fi
export ROS_DOMAIN_ID=30

mkdir -p ~/map
ros2 run nav2_map_server map_saver_cli -f ~/map/map
```

저장 결과를 확인합니다.

```bash
ls -lh ~/map
```

기본 설정에서는 다음 두 파일이 생성됩니다.

```text
~/map/
├── map.pgm
└── map.yaml
```

| 파일 | 역할 |
| --- | --- |
| `map.pgm` | 지도를 이미지로 저장 |
| `map.yaml` | 지도 이미지 경로, 해상도, 원점, 점유 판정 기준 등 설정 정보 저장 |

파일 탐색기에서 지도 저장 폴더를 열려면 다음 명령어를 사용합니다.

```bash
xdg-open ~/map
```

지도 설정 파일을 터미널에서 확인할 수도 있습니다.

```bash
cat ~/map/map.yaml
```

### 지도 읽는 방법

TurtleBot3의 지도는 2차원 점유 격자 지도(Occupancy Grid Map)입니다.

| 색상 | 의미 |
| --- | --- |
| 흰색 | 장애물이 없는 공간 |
| 검은색 | 벽 또는 장애물이 있는 공간 |
| 회색 | 아직 탐색하지 않았거나 상태를 알 수 없는 공간 |

`resolution`은 지도 이미지의 한 픽셀이 실제 몇 미터에 해당하는지를 나타냅니다. 예를 들어 0.05라면 한 픽셀은 5cm입니다.

`origin`은 지도 이미지의 원점 위치 및 방향을 나타냅니다.

> 이 두 파일은 다음 Navigation 실습에서 사용하므로 함께 보관합니다.

## 8. 실습 종료

지도 저장이 완료된 것을 확인한 후 다음 순서로 종료합니다.

1. 터미널 3에서 S 또는 Space로 로봇을 정지합니다.
2. 터미널 3에서 `Ctrl + C`로 키보드 제어를 종료합니다.
3. 터미널 2에서 `Ctrl + C`로 SLAM을 종료합니다.
4. 더 이상 로봇을 사용하지 않는다면 터미널 1에서 `Ctrl + C`로 Bringup을 종료합니다.

다음 Navigation 실습을 바로 진행한다면 Bringup은 유지해도 됩니다.

## 9. 문제 해결

| 문제 | 확인 방법 |
| --- | --- |
| Remote PC에서 로봇 토픽이 보이지 않음 | 네트워크 연결, ROS_DOMAIN_ID 일치, Bringup 실행 상태 확인 |
| SLAM 패키지를 찾을 수 없음 | 패키지 설치 및 워크스페이스 source 여부 확인 |
| RViz에 LiDAR 데이터가 보이지 않음 | LaserScan의 Topic을 `/scan`으로 지정하고 Reliability Policy를 Best Effort로 변경 |
| 지도가 생성되지 않음 | `/scan`, `/odom`, `/tf` 수신 및 Cartographer 실행 로그 확인 |
| 지도가 비뚤어지거나 중복됨 | 속도를 낮추고 충분한 주변 공간을 탐색하며 TF 및 센서 상태 확인 |
| 지도 저장 실패 | SLAM을 종료하지 않았는지, `/map`이 발행되는지 확인 |

패키지 설치 여부 확인:

```bash
ros2 pkg list | grep -E 'turtlebot3_cartographer|turtlebot3_teleop|nav2_map_server'
```

ROS2 통신 설정 확인:

```bash
echo "$ROS_DOMAIN_ID"
echo "$TURTLEBOT3_MODEL"
ros2 node list
ros2 topic list
```

필수 패키지가 없는 경우 Remote PC에서 설치할 수 있습니다. 소스 빌드로 이미 설치했다면 다시 설치할 필요가 없습니다.

```bash
sudo apt update
sudo apt install -y ros-humble-turtlebot3-cartographer ros-humble-turtlebot3-teleop ros-humble-nav2-map-server
```

## 10. 심화 학습: Cartographer 설정

Cartographer의 동작은 `turtlebot3_cartographer/config/turtlebot3_lds_2d.lua` 설정 파일을 통해 조정할 수 있습니다.

설치된 설정 파일 위치 확인:

```bash
ros2 pkg prefix --share turtlebot3_cartographer
```

| 설정 항목 | 의미 |
| --- | --- |
| `TRAJECTORY_BUILDER_2D.min_range` | 사용 가능한 최소 LiDAR 측정 거리 |
| `TRAJECTORY_BUILDER_2D.max_range` | 사용 가능한 최대 LiDAR 측정 거리 |
| `TRAJECTORY_BUILDER_2D.missing_data_ray_length` | 유효 범위 밖 측정값의 광선 처리 길이 |
| `TRAJECTORY_BUILDER_2D.use_imu_data` | IMU 데이터 활용 여부 |
| `TRAJECTORY_BUILDER_2D.use_online_correlative_scan_matching` | 실시간 상관 스캔 매칭 사용 여부 |
| `TRAJECTORY_BUILDER_2D.motion_filter.max_angle_radians` | 스캔 삽입을 결정하는 회전 변화량 기준 중 하나 |
| `POSE_GRAPH.optimize_every_n_nodes` | 전역 지도 최적화 실행 간격 |
| `POSE_GRAPH.constraint_builder.min_score` | 스캔 정합 결과를 채택하는 최소 점수 |
| `POSE_GRAPH.constraint_builder.global_localization_min_score` | 전역 정합 결과를 채택하는 최소 점수 |

기초 실습에서는 기본 설정 그대로 진행합니다. 파라미터를 변경하는 경우 원본을 보관하고 변경 전후의 지도를 비교합니다.

## 11. 실습 완료 체크리스트

- [ ] Raspberry Pi에 SSH 접속하고 Bringup을 실행했다.
- [ ] Remote PC에서 LiDAR와 Odometry 토픽을 확인했다.
- [ ] Cartographer 및 RViz2를 실행했다.
- [ ] 키보드로 로봇을 움직여 지도를 생성했다.
- [ ] `map.pgm` 및 `map.yaml`을 저장했다.
- [ ] 지도에서 장애물, 이동 가능한 공간, 미탐색 공간을 구분할 수 있다.



# 06. TurtleBot3 SLAM [요약본]

SLAM(Simultaneous Localization and Mapping)은 로봇이 자신의 위치를 추정하면서 주변 환경의 지도를 생성하는 기술입니다.

이번 실습에서는 TurtleBot3와 Cartographer를 활용하여 지도를 생성하고 저장합니다.

## 1. TurtleBot3 Bringup 실행

**실행 위치: Raspberry Pi (TurtleBot3)**

TurtleBot3의 모터 및 센서를 활성화합니다.

```bash
export TURTLEBOT3_MODEL=waffle
ros2 launch turtlebot3_bringup robot.launch.py
```

## 2. SLAM 실행 및 지도 생성

**실행 위치: 노트북 — 터미널 1**

Cartographer를 실행하여 RViz2에서 지도를 확인합니다.

```bash
export TURTLEBOT3_MODEL=waffle
ros2 launch turtlebot3_cartographer cartographer.launch.py
```

## 3. 키보드를 이용한 로봇 제어

**실행 위치: 노트북 — 터미널 2**

새로운 터미널을 열어 키보드 제어 노드를 실행합니다.

```bash
export TURTLEBOT3_MODEL=waffle
ros2 run turtlebot3_teleop teleop_keyboard
```

### 키보드 조작 방법

| 키 | 기능 |
|---|---|
| W | 전진 방향 속도 증가 |
| X | 후진 방향 속도 증가 |
| A | 좌회전 방향 각속도 증가 |
| D | 우회전 방향 각속도 증가 |
| S 또는 Space | 정지 |
| Ctrl + C | 종료 |

로봇을 천천히 이동시키면서 RViz2에서 지도가 생성되는 과정을 확인합니다.

## 4. 지도 저장하기

**실행 위치: 노트북 — 터미널 3**

지도 생성이 완료되면 로봇을 정지하고, SLAM이 실행 중인 상태에서 다음 명령어를 입력합니다.

```bash
ros2 run nav2_map_server map_saver_cli -f ~/map
```

## 5. 저장된 지도 확인하기

저장된 지도 파일을 확인합니다.

```bash
ls -lh ~/map.pgm ~/map.yaml
```

| 파일 | 설명 |
|---|---|
| map.pgm | 생성된 지도 이미지 |
| map.yaml | 지도의 해상도, 원점 및 설정 정보 |

### 지도 이미지 열기

```bash
xdg-open ~/map.pgm
```

### 지도 설정 정보 확인하기

```bash
cat ~/map.yaml
```

### 지도 색상의 의미

- 흰색: 이동 가능한 공간
- 검은색: 벽 및 장애물
- 회색: 탐색하지 않은 영역

저장된 지도는 다음 Navigation 실습에서 사용합니다.


## 참고 자료

- [ROBOTIS 공식 TurtleBot3 SLAM 문서 (Humble 탭)](https://docs.robotis.com/docs/systems/turtlebot3/slam/)

본 실습은 실제 TurtleBot3를 기준으로 구성하였습니다.

