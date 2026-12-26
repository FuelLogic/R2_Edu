# 실제 TurtleBot3 Waffle – OpenCR, SLAM 및 Navigation

실제 TurtleBot3 Waffle을 ROS 2 Humble로 구동하고, LiDAR 센서 데이터를 시각화한 뒤 Cartographer SLAM으로 지도를 생성합니다. 생성한 지도를 저장하고 Navigation2(Nav2)를 실행하여 지도 위에서 로봇의 초기 위치와 목표 위치를 지정하는 실습입니다.

이 문서는 Gazebo 시뮬레이션이 아닌 **실제 로봇**을 기준으로 합니다.

## 실습 환경

| 항목 | 환경 |
| --- | --- |
| 로봇 | TurtleBot3 Waffle |
| SBC | Raspberry Pi 4 / Ubuntu Server 22.04 LTS (arm64) |
| Remote PC | Ubuntu Desktop 22.04 LTS / ROS 2 Humble Desktop |
| 제어 보드 | OpenCR |
| SLAM | Cartographer |
| 위치 추정 | Nav2 AMCL |
| 자율주행 | Navigation2 |
| 시각화 | RViz2 |
| ROS_DOMAIN_ID | 30 (예시, 조별 지정 값 사용 가능) |
| TURTLEBOT3_MODEL | `waffle` |
| 지도 저장 경로 | Remote PC의 `~/map.pgm`, `~/map.yaml` |

사전 설치 문서:

- [01. Raspberry Pi OS 설치](../01_OS_Install/README.md)
- [02. SSH 접속 및 초기 시스템 확인](../02_ROS_Install/README.md)
- [03. ROS 2 Humble 및 TurtleBot3 패키지 설치](../03_TurtleBot3_Setup/README.md)

## 실습 장치 및 역할

| 실행 장치 | 주요 역할 |
| --- | --- |
| TurtleBot3 SBC | OpenCR 통신, 모터 및 센서 Bringup |
| Remote PC | RViz2, 키보드 제어, Cartographer SLAM, 지도 저장, AMCL 및 Navigation2 |

> [!CAUTION]
> 실제 TurtleBot3가 갑자기 움직이거나 회전할 수 있습니다. 로봇을 장애물과 사람이 없는 평평한 바닥에 놓고 주변 공간을 확보한 상태에서 실습합니다. 책상이나 단차가 있는 곳에서는 구동하지 않습니다. 조별 ROS Domain ID 및 로봇을 확인하고, 이상 동작 시 속도 명령을 중단하고 안전한 방법으로 로봇을 정지할 수 있도록 준비합니다.

## 0. 실습 전 준비

### 0-1. ROS 2 환경 및 패키지 확인

아래 명령어는 **[Remote PC의 로컬 터미널]**에서 실행합니다.

ROS 2를 설치하지 않았다면 [Desktop PC 설치 가이드](../../Desktop_PC/README.md)를 먼저 완료합니다.

```bash
source /opt/ros/humble/setup.bash
```

Remote PC에도 `~/turtlebot3_ws`를 빌드하여 사용하고 있다면 다음 명령어로 해당 작업공간을 불러옵니다.

```bash
source ~/turtlebot3_ws/install/setup.bash
```

> 작업공간이 다른 경로에 설치되었거나 APT 패키지만 사용하는 환경에서는 실제 설치 구성에 맞게 설정합니다. `.bashrc`에서 위 환경을 자동으로 불러오는 경우 매번 실행할 필요는 없습니다.

설치된 주요 패키지를 확인합니다.

```bash
ros2 pkg list | grep -E '^(turtlebot3_teleop|turtlebot3_cartographer|turtlebot3_navigation2|nav2_map_server|rviz2)$'
```

위 다섯 패키지가 표시되는지 확인합니다. Cartographer와 Nav2 관련 의존성이 누락되어 있다면 다음 명령어를 필요한 경우에만 실행합니다.

```bash
sudo apt update
```

```bash
sudo apt install ros-humble-cartographer ros-humble-cartographer-ros
```

```bash
sudo apt install ros-humble-navigation2 ros-humble-nav2-bringup
```

TurtleBot3의 Remote PC용 패키지가 설치되지 않은 경우 [ROBOTIS 공식 PC Setup](https://emanual.robotis.com/docs/en/platform/turtlebot3/quick-start/#pc-setup)에 따라 Humble용 Remote PC 작업공간을 구성합니다. 03단계에서 SBC용 작업공간에 제외했던 Cartographer 및 Navigation2 패키지는 **Remote PC에는 필요합니다.**

### 0-2. ROS Domain ID 및 모델 확인

**[TurtleBot3 SBC와 Remote PC 각각에서 실행]**

```bash
echo "$ROS_DOMAIN_ID"
```

두 장치의 값이 동일해야 합니다. 지정된 조의 Domain ID가 30이라면 각 장치에서 다음과 같이 설정합니다.

```bash
export ROS_DOMAIN_ID=30
```

> 다른 실습 조에서는 31, 32 등 배정된 값을 사용합니다. 위 `export` 명령어는 현재 터미널에만 적용됩니다. 이후 새로 여는 터미널에서도 동일한 값을 설정하거나, 각 장치의 `.bashrc`를 03단계와 같이 설정합니다. ROS Domain ID를 바꾼 경우 이미 실행 중인 노드는 종료 후 다시 실행합니다.

전 과정에서 실제 로봇 모델과 일치하는 Waffle 값을 사용합니다.

```bash
export TURTLEBOT3_MODEL=waffle
```

```bash
echo "$TURTLEBOT3_MODEL"
```

출력 결과가 `waffle`인지 확인합니다.

## 1. OpenCR 펌웨어 설정 (필요한 경우에만)

**[TurtleBot3 SBC에서 실행]**

OpenCR은 모터 및 센서를 제어하는 보드입니다. 03단계에서는 USB 포트 설정을 하였으며, 이 단계에서는 새로운 OpenCR을 사용하거나 펌웨어 버전이 맞지 않는 경우 펌웨어를 설치합니다.

> [!IMPORTANT]
> 이미 올바른 ROS 2 Waffle 펌웨어가 설치되어 Bringup이 정상 동작한다면 이 단계를 생략합니다. 펌웨어를 업데이트하는 동안 로봇을 안전한 상태로 유지하고, USB 케이블 및 전원 연결을 해제하지 않습니다. 공식 최신 펌웨어 파일의 버전은 다운로드 시점에 따라 달라질 수 있습니다.

### 1-1. OpenCR USB 연결 확인

Raspberry Pi와 OpenCR을 데이터 통신이 가능한 Micro USB 케이블로 연결합니다.

```bash
ls -l /dev/ttyACM*
```

OpenCR의 실제 시리얼 장치 경로를 확인합니다. 아래 예시는 `/dev/ttyACM0`을 사용하는 경우입니다.

펌웨어 업로드 전에 OpenCR 시리얼 포트를 사용하는 Bringup 및 다른 프로그램을 종료합니다.

### 1-2. 펌웨어 업로더 실행 환경 설치

OpenCR 펌웨어 업로더에 필요한 armhf 아키텍처 및 라이브러리를 설정합니다.

```bash
sudo dpkg --add-architecture armhf
```

```bash
sudo apt update
```

```bash
sudo apt install libc6:armhf
```

다운로드 도구가 설치되어 있지 않다면 설치합니다.

```bash
sudo apt install wget
```

### 1-3. USB 포트와 Waffle 모델 지정

```bash
export OPENCR_PORT=/dev/ttyACM0
```

실제 포트 번호가 다르면 해당 시리얼 장치 경로로 변경합니다.

```bash
export OPENCR_MODEL=waffle
```

### 1-4. OpenCR 펌웨어 다운로드 및 압축 해제

이 실습에서는 홈 디렉터리 아래에 전용 작업 폴더를 만들어 기존 파일을 무조건 삭제하지 않도록 합니다.

```bash
mkdir -p ~/opencr_firmware
```

```bash
cd ~/opencr_firmware
```

> 같은 이름의 다운로드 파일이나 압축 해제한 폴더가 이미 있다면 현재 파일을 확인한 뒤 새 디렉터리에서 진행합니다. 기존 펌웨어 자료를 소실하지 않도록 주의합니다.

ROBOTIS의 ROS 2용 OpenCR 펌웨어와 업로더를 다운로드합니다.

```bash
wget -O opencr_update.tar.bz2 https://github.com/ROBOTIS-GIT/OpenCR-Binaries/raw/master/turtlebot3/ROS2/latest/opencr_update.tar.bz2
```

```bash
tar -xvf opencr_update.tar.bz2
```

### 1-5. OpenCR 펌웨어 업로드

환경 변수를 설정한 동일한 터미널에서 실행합니다.

```bash
cd ~/opencr_firmware/opencr_update
```

```bash
ls -l update.sh waffle.opencr
```

Waffle 펌웨어 파일과 업로드 스크립트가 존재하는지 확인합니다.

```bash
./update.sh "$OPENCR_PORT" "${OPENCR_MODEL}.opencr"
```

공식 업로더의 성공 여부를 확인한 뒤 다음 단계로 진행합니다. 실패했을 경우 03단계의 USB 포트 설정 및 [ROBOTIS OpenCR Setup](https://emanual.robotis.com/docs/en/platform/turtlebot3/opencr_setup/)의 복구 절차를 확인합니다.

## 2. TurtleBot3 Bringup 및 토픽 확인

### 2-1. Terminal 1 – Raspberry Pi SSH 접속

**[Remote PC에서 시작하여 TurtleBot3 SBC로 접속]**

Remote PC에서 `Ctrl + Alt + T`로 새 터미널을 열고 SSH 접속합니다.

```bash
ssh gnetbot009@gnet009.local
```

위 사용자 이름과 호스트 이름은 02단계에서 설정한 예시입니다. `.local`으로 접속할 수 없는 경우 실제 Raspberry Pi의 IP 주소를 사용합니다.

```bash
ssh gnetbot009@192.168.0.100
```

> 두 SSH 명령어는 대체 방법입니다. 첫 번째 접속이 성공하면 두 번째를 실행하지 않습니다. IP 주소는 예시이므로 실제 주소로 변경합니다.

### 2-2. Terminal 1 – Robot Bringup 실행

**[SSH로 연결된 TurtleBot3 SBC]**

```bash
source /opt/ros/humble/setup.bash
```

```bash
source ~/turtlebot3_ws/install/setup.bash
```

```bash
export TURTLEBOT3_MODEL=waffle
```

ROS Domain ID가 실습 조와 일치하는지, 실제 장착한 LiDAR 모델이 설정되어 있는지 확인합니다.

```bash
echo "$ROS_DOMAIN_ID"
```

```bash
echo "$LDS_MODEL"
```

```bash
ros2 launch turtlebot3_bringup robot.launch.py
```

모터 및 센서 관련 노드가 정상적으로 시작되는지 확인합니다.

> [!IMPORTANT]
> Bringup 터미널은 지도 생성과 Navigation 실습이 끝날 때까지 유지합니다. 이미 정상 실행 중인 경우 Bringup을 다시 실행하지 않습니다.

### 2-3. Remote PC에서 토픽 및 서비스 확인

**[Remote PC의 새 로컬 터미널]**

SSH 접속 상태가 아닌 로컬 터미널을 새로 열고 0단계의 ROS 2 환경과 Domain ID가 적용되었는지 확인합니다.

```bash
ros2 topic list
```

```bash
ros2 service list
```

실제 로봇의 구성에 따라 다음과 같은 토픽을 확인할 수 있습니다.

| 토픽 | 역할 |
| --- | --- |
| `/scan` | LiDAR의 거리 측정 데이터 (LaserScan) |
| `/odom` | 로봇의 주행 거리 및 위치 변화 추정 정보 |
| `/imu` | IMU 센서 정보 |
| `/joint_states` | 관절 상태 |
| `/cmd_vel` | 이동 속도 및 회전 속도 명령 |
| `/tf`, `/tf_static` | 로봇 좌표계 간 변환 정보 |

LiDAR 발행 상태를 확인합니다.

```bash
ros2 topic info /scan -v
```

LiDAR 메시지 한 개를 출력하여 실제 데이터가 수신되는지 확인합니다.

```bash
ros2 topic echo /scan --qos-reliability best_effort --once
```

## 3. RViz2를 이용한 LiDAR 센서 시각화

**[Remote PC의 로컬 터미널]**

### 3-1. RViz2 실행

```bash
rviz2
```

RViz2 왼쪽의 **Displays → Global Options → Fixed Frame**을 `base_scan`으로 설정합니다.

<p align="center">
  <img src="images/01_rviz_fixed_frame.png" alt="RViz2에서 Fixed Frame을 base_scan으로 설정하는 원본 예시" width="750" />
</p>

> `base_scan`은 이 예제의 LiDAR 좌표계입니다. 실제 센서 프레임 명칭이 다른 경우 `/scan`의 header.frame_id와 TF 정보를 확인하여 해당 프레임을 사용합니다.

### 3-2. LaserScan 추가 및 표시 설정

1. Displays 하단의 **Add**를 누릅니다.
2. **By display type → LaserScan**을 추가합니다.
3. Topic을 `/scan`으로 설정합니다.
4. Topic 왼쪽의 화살표를 눌러 QoS 세부 설정을 확인합니다.

| 항목 | 권장 설정값 |
| --- | --- |
| Fixed Frame | `base_scan` |
| Topic | `/scan` |
| Reliability Policy | Best Effort |
| Durability Policy | Volatile |
| Style | Points |
| Size (Pixels) | 5 |
| Alpha | 1 |
| Decay Time | 0 |
| Color Transformer | FlatColor |
| Color | 빨간색 (255, 0, 0) |

<p align="center">
  <img src="images/02_lidar_scan.png" alt="RViz2에서 LiDAR 측정점이 빨간색으로 표시되는 원본 실습 화면" width="750" />
</p>

원본 사진은 **Flat Squares, Size (m) 0.05** 스타일을 사용한 예시입니다. Points 스타일 또는 Flat Squares 스타일 중 보기 편한 방식을 선택할 수 있습니다.

> [!NOTE]
> LaserScan이 표시되지 않는 경우 Topic 이름, QoS의 Best Effort, Fixed Frame, ROS Domain ID 및 센서 발행 여부를 확인합니다.

LiDAR 단독 시각화는 SLAM 결과를 보여주는 것이 아닙니다. 현재 로봇 주변의 거리 측정 데이터를 표시한 것입니다.

## 4. 실제 로봇 키보드 제어

**[Remote PC의 새 로컬 터미널]**

Bringup이 계속 실행되는 상태에서 Teleoperation 노드를 실행합니다.

```bash
export TURTLEBOT3_MODEL=waffle
```

```bash
ros2 run turtlebot3_teleop teleop_keyboard
```

<p align="center">
  <img src="images/03_teleop_keyboard.png" alt="Waffle 키보드 제어 프로그램 실행 화면과 모델 설정 오류 해결 예시" width="750" />
</p>

| 키 | 기능 |
| --- | --- |
| `w` | 선속도 증가 (전진 방향) |
| `x` | 선속도 감소 (후진 방향) |
| `a` | 각속도 증가 (좌회전 방향) |
| `d` | 각속도 감소 (우회전 방향) |
| `s` 또는 Space | 선속도 및 각속도를 0으로 설정하여 정지 |
| `Ctrl + C` | Teleoperation 노드 종료 |

> [!CAUTION]
> 각 키는 속도를 일정량씩 변경하므로 반복 입력할 때 속도가 누적될 수 있습니다. 낮은 속도에서 동작을 확인하고, 정지 키로 로봇이 멈춘 것을 확인한 뒤 노드를 종료합니다. 키보드 제어와 Nav2 자율주행 명령을 동시에 사용하지 않습니다.

원본 스크린샷 상단의 `KeyError: 'TURTLEBOT3_MODEL'`는 모델 환경 변수가 설정되지 않았을 때 나타날 수 있는 오류입니다. `waffle`로 모델을 지정한 뒤 다시 실행합니다.

구동 테스트를 완료하면 로봇을 정지시키고 Teleoperation을 종료합니다. LiDAR 시각화용 RViz2도 닫습니다. Bringup은 유지합니다.

## 5. 실제 SLAM 지도 생성 (Cartographer)

SLAM(Simultaneous Localization and Mapping)은 센서 측정과 로봇의 자세 정보를 사용하여 주변 환경의 지도를 생성하면서 로봇의 위치를 동시에 추정하는 기술입니다.

이 실습에서는 LiDAR, Odometry, TF 정보를 기반으로 Cartographer를 사용해 2차원 점유 격자 지도(Occupancy Grid Map)를 생성합니다.

### 5-1. 실행 터미널 구성

| 터미널 | 실행 장치 | 실행 내용 | 상태 |
| --- | --- | --- | --- |
| Terminal 1 | SBC (SSH) | Robot Bringup | 계속 실행 |
| Terminal 2 | Remote PC | Cartographer SLAM + RViz2 | 계속 실행 |
| Terminal 3 | Remote PC | 키보드 제어 | 지도 생성 시 실행 |
| Terminal 4 | Remote PC | 지도 저장 | 지도 생성 완료 후 실행 |

### 5-2. Terminal 2 – Cartographer SLAM 실행

**[Remote PC의 로컬 터미널]**

Terminal 1의 Bringup이 아직 정상 실행 중인지 확인한 뒤 새 터미널에서 SLAM을 실행합니다.

```bash
export TURTLEBOT3_MODEL=waffle
```

```bash
ros2 launch turtlebot3_cartographer cartographer.launch.py use_sim_time:=False
```

실제 로봇을 사용하므로 시뮬레이션 시간(`use_sim_time:=True`)을 사용하지 않습니다.

Cartographer 및 RViz2가 실행되면 Fixed Frame이 `map`인지 확인합니다.

<p align="center">
  <img src="images/04_slam_mapping.png" alt="실제 Waffle의 초기 Cartographer SLAM 지도 생성 예시" width="750" />
</p>

### 5-3. Terminal 3 – 키보드로 지도 생성

**[Remote PC의 로컬 터미널]**

새 터미널에서 다음 명령어를 실행합니다.

```bash
export TURTLEBOT3_MODEL=waffle
```

```bash
ros2 run turtlebot3_teleop teleop_keyboard
```

실제 로봇을 천천히 움직이면서 실습 공간의 벽, 장애물, 코너를 충분히 스캔합니다.

- 급가속, 급회전 및 급정지를 피합니다.
- 로봇이 손으로 밀리거나 바퀴가 헛돌지 않도록 합니다.
- 벽에서 안전거리를 유지합니다.
- 실습 구역을 빈틈없이 탐색합니다.
- 가능한 경우 처음 스캔한 위치 주변으로 다시 돌아와 지도 중복과 정렬 상태를 확인합니다.

> [!IMPORTANT]
> 위 첨부 사진은 SLAM을 시작한 뒤 일부 영역만 스캔한 예시입니다. 이 상태를 완성된 Navigation용 지도라고 판단하지 않습니다. 자율주행을 진행할 경로와 주행 공간이 충분히 탐색되었는지 확인하고 지도가 크게 뒤틀리거나 중복되지 않는지 검토합니다.

### 5-4. 지도 생성 상태 확인 (선택)

**[Remote PC의 새 로컬 터미널]**

```bash
ros2 topic info /map
```

`/map` 토픽이 발행 중이고 RViz2에 점유 격자 지도가 나타나는지 확인합니다.

## 6. SLAM 지도 저장

**[Terminal 4 – Remote PC의 로컬 터미널]**

지도 생성이 완료되면 키보드 제어의 `s` 또는 Space 키로 로봇을 정지시킵니다. Cartographer와 Bringup은 아직 종료하지 않습니다.

### 6-1. 지도 파일 저장

새로운 로컬 터미널을 열고 ROS 환경 및 Domain ID가 적용된 상태에서 다음 명령어를 실행합니다.

```bash
ros2 run nav2_map_server map_saver_cli -f ~/map
```

`-f ~/map`은 저장할 파일의 경로 및 공통 파일명입니다. `map`이라는 폴더를 생성하는 명령어가 아니며, 다음 두 파일을 Remote PC 홈 디렉터리에 저장합니다.

```text
~/
├── map.pgm
└── map.yaml
```

> 이미 같은 이름의 지도 파일이 존재하는 경우 덮어쓰지 않도록 다른 이름으로 저장합니다(예: `-f ~/map_waffle`). 이때 이후 Navigation 명령어에서도 동일한 YAML 경로를 사용합니다.

### 6-2. 지도 저장 결과 확인

```bash
ls -lh ~/map.pgm ~/map.yaml
```

```bash
cat ~/map.yaml
```

Ubuntu 이미지 뷰어에서 PGM 지도를 열어 확인할 수도 있습니다.

```bash
xdg-open ~/map.pgm
```

<p align="center">
  <img src="images/05_saved_map.png" alt="저장된 PGM 지도와 Cartographer RViz2 지도를 비교하는 실습 예시" width="750" />
</p>

| 파일 | 역할 |
| --- | --- |
| `map.pgm` | 점유 격자 지도 이미지 |
| `map.yaml` | 이미지 경로, 지도 해상도, 원점, 점유 및 자유 공간 임계값 등 지도 설정 정보 |

일반적인 기본 점유 격자 지도에서:

- **흰색:** 탐색된 자유 공간
- **검은색:** 벽, 장애물 등 점유 공간
- **회색:** 탐색하지 않았거나 알 수 없는 영역

두 파일을 함께 보관합니다. 이미지 파일 이름이나 위치를 변경할 경우 YAML의 `image` 경로도 실제 이미지와 일치해야 합니다.

> [!CAUTION]
> 흰색으로 표시된 곳이 완전히 안전한 주행 공간이라는 보장은 없습니다. 실제 로봇보다 작거나 LiDAR 높이 밖에 있는 물체, 계단 및 단차 등 지도에 반영되지 않은 위험 요소를 현장에서 확인합니다.

### 6-3. SLAM 종료 후 Navigation 준비

지도 파일이 저장되었는지 확인한 후 다음 순서로 종료합니다.

1. Terminal 3의 Teleoperation에서 로봇을 정지시킨 뒤 `Ctrl + C`를 누릅니다.
2. Terminal 2의 Cartographer SLAM을 `Ctrl + C`로 종료합니다.
3. Terminal 1의 Robot Bringup은 종료하지 않고 계속 실행합니다.

Cartographer를 실행한 상태에서 일반적인 저장 지도 기반 Navigation2를 동시에 시작하면 지도 및 `map → odom` 변환을 발행하는 노드가 중복되어 문제가 발생할 수 있습니다. 이 실습에서는 지도 생성 단계와 저장 지도 기반 자율주행 단계를 분리합니다.

## 7. 실제 Navigation2 자율주행

Navigation2는 저장된 지도에서 로봇의 위치를 추정하고, 목표점까지 이동할 경로를 계산하며 센서 데이터를 활용해 주행 제어 명령을 생성합니다.

### 7-1. Navigation2 실행

**[Remote PC의 새 로컬 터미널]**

Terminal 1의 Bringup이 유지되고 있으면 다시 실행할 필요가 없습니다. 로봇을 재부팅했거나 Bringup이 종료되었다면 2단계를 참고하여 Bringup을 다시 실행합니다.

```bash
export TURTLEBOT3_MODEL=waffle
```

```bash
ros2 launch turtlebot3_navigation2 navigation2.launch.py map:=$HOME/map.yaml use_sim_time:=False
```

이 실습의 지도는 6단계에서 Remote PC의 홈 디렉터리에 저장한 `map.yaml`입니다. 다른 경로로 저장한 경우 `map:=` 뒤의 YAML 경로를 변경합니다.

Navigation2와 RViz2가 실행되면 지도 및 로봇 관련 표시를 확인합니다. RViz2의 Fixed Frame은 일반적으로 `map`으로 설정합니다. 자동 활성화되지 않은 경우에는 Navigation2 패널의 Startup 버튼이 제공되는지 확인하고 활성화합니다.

### 7-2. 초기 위치 추정 (2D Pose Estimate)

처음 저장된 지도를 불러오면 로봇의 정확한 위치와 방향을 시스템이 알지 못할 수 있습니다. 따라서 자율주행 목표를 지정하기 전에 실제 로봇의 대략적인 위치와 방향을 지도에 알려 줍니다.

1. 실제 TurtleBot3가 놓인 위치와 앞쪽 방향을 확인합니다.
2. RViz2 상단에서 **2D Pose Estimate**를 선택합니다.
3. 지도상 실제 위치를 클릭하고 로봇이 바라보는 방향으로 화살표를 드래그합니다.
4. LiDAR 측정점이 지도상의 벽과 대체로 일치하는지 확인합니다.

AMCL(Adaptive Monte Carlo Localization)은 파티클 필터를 이용하여 로봇의 위치 후보를 표현하고, 지도와 LiDAR 측정값 및 Odometry를 비교하여 위치 추정을 보정합니다.

> [!IMPORTANT]
> **2D Pose Estimate**는 로봇을 이동시키는 명령이 아니라 초기 위치와 방향을 알려주는 기능입니다. 위치 후보가 넓게 퍼져 있거나 LiDAR가 지도와 맞지 않으면 실제 위치·방향을 다시 확인하여 초기 위치를 재설정합니다.

초기화가 된 상태에서 위치 추정을 개선할 필요가 있다면, 아직 Navigation 목표가 없는 상태에서 키보드 제어로 안전한 공간에서 저속으로 짧게 이동하거나 회전합니다.

**[Remote PC의 추가 로컬 터미널 – 필요한 경우에만]**

```bash
export TURTLEBOT3_MODEL=waffle
```

```bash
ros2 run turtlebot3_teleop teleop_keyboard
```

위치 추정이 안정되면 정지 키로 로봇을 멈추고 `Ctrl + C`로 Teleoperation을 종료합니다. 이후 Navigation 목표를 설정합니다.

### 7-3. Navigation Goal 설정

1. RViz2에서 Navigation이 활성 상태이고 로봇의 위치 추정이 안정되었는지 확인합니다.
2. 상단의 **Navigation2 Goal** 또는 **Nav2 Goal**을 선택합니다.
3. 지도상의 안전한 주행 가능 공간에서 원하는 목표 위치를 클릭합니다.
4. 목표 지점에서 로봇이 바라볼 방향으로 화살표를 드래그한 뒤 마우스를 놓습니다.
5. 생성된 경로와 실제 TurtleBot3의 주행 상태를 관찰합니다. 첫 실습 목표는 가까운 열린 공간으로 설정합니다.

<p align="center">
  <img src="images/06_navigation_goal.png" alt="ROBOTIS 공식 RViz2 Navigation2 Goal 선택 방법 안내 예시" width="750" />
</p>

<sub>위 이미지는 첨부 문서에 포함된 ROBOTIS 공식 목표 설정 설명 및 예시 화면입니다. 앞 단계에서 실제 Waffle로 생성한 지도와 동일한 장소의 자율주행 결과를 의미하지 않습니다. 원문: <a href="https://docs.robotis.com/docs/systems/turtlebot3/navigation/">ROBOTIS Navigation</a>.</sub>

목표 위치를 선택하는 화살표의 시작점은 목표의 위치 `(x, y)`, 화살표 방향은 목표의 자세각 `θ`를 나타냅니다.

> [!CAUTION]
> 목표 위치를 확정하면 실제 로봇이 즉시 이동하거나 회전할 수 있습니다. 사람, 장애물, 계단 또는 단차가 있는 공간에 목표를 설정하지 않습니다. 주행 경로를 사람이 관찰하며 위험할 경우 즉시 Nav2의 목표 취소 및 로봇 정지 조치를 취합니다.

### 7-4. 초기 위치와 목표 위치 기능 비교

| RViz2 기능 | 의미 | 실제 로봇 움직임 |
| --- | --- | --- |
| 2D Pose Estimate | 현재 실제 위치 및 진행 방향 초기화 | 직접 이동 명령을 발행하지 않음 |
| Navigation2 Goal | 이동할 목표 위치 및 최종 방향 지정 | Nav2 경로 계산 및 주행을 시작할 수 있음 |

### 7-5. Navigation 종료

1. 목표가 진행 중이면 RViz2의 Navigation2 패널에서 현재 목표를 취소합니다.
2. 로봇이 정지한 것을 확인한 뒤 Navigation2 터미널을 `Ctrl + C`로 종료합니다.
3. 추가 Teleoperation 노드가 없는지 확인합니다.
4. 모든 실습을 종료할 때 마지막으로 SBC의 Bringup을 `Ctrl + C`로 종료합니다.

## 8. 주요 오류 및 해결 방법

| 문제 | 확인 사항 |
| --- | --- |
| `KeyError: TURTLEBOT3_MODEL` | 실행할 터미널에서 Waffle 모델을 지정했는지 확인 |
| Remote PC에서 로봇 토픽이 보이지 않음 | Bringup 실행 상태, 같은 네트워크 및 ROS Domain ID 확인 |
| RViz2에 LiDAR 데이터가 보이지 않음 | Fixed Frame, LaserScan Topic, Best Effort QoS 확인 |
| SLAM 지도 생성이 되지 않음 | `/scan`, `/odom`, TF, Waffle 모델 및 Cartographer 실행 상태 확인 |
| 지도 저장 실패 | Cartographer를 실행 상태로 유지하고 `/map` 발행 여부 및 저장 경로 권한 확인 |
| Navigation에서 지도 로드 실패 | YAML 실제 경로 및 YAML의 `image` 경로 확인 |
| AMCL 위치가 실제 로봇과 다름 | 2D Pose Estimate 다시 설정, 센서 정렬 확인 |
| Navigation 목표가 실행되지 않음 | 초기 위치 추정, Nav2 활성 상태, 지도 및 TF, 목표점이 주행 가능 영역인지 확인 |
| 예기치 않은 이동 | 목표 취소 및 안전 정지 후 중복된 속도 명령 발행자, Domain ID를 확인 |

필요한 경우 Remote PC에서 다음 명령어로 통신 상태를 진단합니다.

```bash
ros2 node list
```

```bash
ros2 topic info /cmd_vel -v
```

```bash
ros2 topic info /scan -v
```

SLAM 또는 Navigation이 실행된 상태에서 지도 좌표계와 주행 좌표계의 변환을 확인할 수 있습니다.

```bash
ros2 run tf2_ros tf2_echo map odom
```

TF 출력 확인을 마치면 `Ctrl + C`로 종료합니다.

## 9. 실습 완료 확인

- [ ] OpenCR USB 통신 및 Waffle 펌웨어 확인
- [ ] Raspberry Pi에서 Bringup 정상 구동
- [ ] Remote PC의 RViz2에서 실제 LiDAR 데이터 확인
- [ ] 키보드 제어 및 안전한 정지 방법 확인
- [ ] 실제 TurtleBot3 Waffle을 이용한 SLAM 지도 생성
- [ ] PGM 및 YAML 지도 파일 저장
- [ ] SLAM 종료 후 저장 지도 기반 Navigation2 실행
- [ ] AMCL 초기 위치 및 방향 설정
- [ ] 가까운 목표점까지 실제 로봇 주행 확인
- [ ] 목표 취소 및 실습 안전 종료

## 교육 일정 참고

원본 교육운영 계획에 따른 예상 소요 시간입니다.

| 실습 | 예상 시간 |
| --- | --- |
| 01. Raspberry Pi Ubuntu 설치 | 1시간 |
| 02. Raspberry Pi SSH | 30분 |
| 03. TurtleBot3 패키지 설치 및 빌드 | 1시간 30분 |
| 04. OpenCR, 실제 SLAM 및 Navigation | 2시간 |
| 합계 | 5시간 |

실제 펌웨어 설치, 소스 빌드, Wi-Fi 연결 및 지도 생성 과정에서 발생하는 문제에 따라 소요 시간이 달라질 수 있습니다.

## 참고 자료

- [ROBOTIS OpenCR Setup](https://emanual.robotis.com/docs/en/platform/turtlebot3/opencr_setup/)
- [ROBOTIS TurtleBot3 PC Setup](https://emanual.robotis.com/docs/en/platform/turtlebot3/quick-start/#pc-setup)
- [ROBOTIS TurtleBot3 SLAM](https://emanual.robotis.com/docs/en/platform/turtlebot3/slam/)
- [ROBOTIS TurtleBot3 Navigation](https://docs.robotis.com/docs/systems/turtlebot3/navigation/)
- [ROBOTIS Basic Operation](https://docs.robotis.com/docs/systems/turtlebot3/quick_start_guide/basic_operation/)
- [GitHub – TurtleBot3 Humble](https://github.com/ROBOTIS-GIT/turtlebot3/tree/humble)

---

**FuelLogic | 퓰로직**
