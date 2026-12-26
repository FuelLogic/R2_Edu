# Raspberry Pi 4 – ROS 2 Humble 및 TurtleBot3 패키지 설치

Raspberry Pi 4(SBC)에 ROS 2 Humble을 설치하고, TurtleBot3 ROS 2 패키지를 소스 코드로 다운로드하여 빌드합니다. 이후 OpenCR USB 통신, ROS Domain ID, LiDAR 및 카메라를 설정하고 Remote PC에서 로봇의 ROS 2 토픽을 확인합니다.

## 실습 환경

| 항목 | 설정 |
| --- | --- |
| SBC | Raspberry Pi 4 |
| SBC 운영체제 | Ubuntu Server 22.04 LTS (arm64) |
| Remote PC | Ubuntu Desktop 22.04 LTS, ROS 2 Humble |
| ROS 2 배포판 | Humble Hawksbill (ROS-Base) |
| 실습 로봇 | TurtleBot3 Waffle (다른 모델 사용 시 변경) |
| 작업공간 | `~/turtlebot3_ws` |
| ROS_DOMAIN_ID | `30` (실습 조별 지정 번호 사용 가능) |
| 예상 소요 시간 | ROS 2 설치 약 30분, 빌드 약 1시간 이상 (환경에 따라 달라짐) |

> [!IMPORTANT]
> **[TurtleBot3 SBC]**는 SSH로 Raspberry Pi에 접속한 터미널에서, **[Remote PC]**는 노트북의 로컬 터미널에서 명령어를 실행합니다. 빌드 중 전원이 차단되지 않도록 안정적인 전원을 사용합니다.

사전 실습: [Raspberry Pi OS 설치](../01_OS_Install/README.md) → [SSH 접속 및 초기 시스템 확인](../02_ROS_Install/README.md)

## 1. ROS 2 Humble ROS-Base 설치

**[TurtleBot3 SBC에서 실행]**

Raspberry Pi에는 GUI 도구가 포함된 Desktop 패키지 대신 비교적 가벼운 ROS-Base 패키지를 설치합니다. RViz 등 시각화 도구는 Remote PC에서 사용합니다.

### 1-1. Ubuntu 및 로케일 확인

Ubuntu 22.04 LTS인지 확인합니다.

```bash
lsb_release -a
```

아키텍처가 `arm64`인지 확인합니다.

```bash
dpkg --print-architecture
```

UTF-8 로케일이 설정되어 있는지 확인합니다.

```bash
locale
```

UTF-8 환경이 아니라면 [ROS 2 공식 설치 가이드](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)의 Set locale 절차를 먼저 수행합니다.

### 1-2. Ubuntu Universe 저장소 활성화

```bash
sudo apt update
```

```bash
sudo apt install software-properties-common
```

```bash
sudo add-apt-repository universe
```

### 1-3. ROS 2 APT 저장소 구성

```bash
sudo apt update
```

```bash
sudo apt install curl -y
```

최신 ROS APT 저장소 설정 패키지의 릴리스 버전을 환경 변수에 저장합니다.

```bash
export ROS_APT_SOURCE_VERSION=$(curl -fsSL -o /dev/null -w '%{url_effective}' https://github.com/ros-infrastructure/ros-apt-source/releases/latest | awk -F/ '{print $NF}')
```

버전이 정상적으로 확인되는지 확인합니다.

```bash
echo "$ROS_APT_SOURCE_VERSION"
```

같은 터미널에서 Ubuntu 버전에 맞는 저장소 설정 패키지를 다운로드합니다.

```bash
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
```

```bash
sudo dpkg -i /tmp/ros2-apt-source.deb
```

> 이미 ROS 2 APT 저장소가 등록되어 정상 동작한다면 중복 설정하지 않습니다.

### 1-4. ROS 2 패키지 설치

```bash
sudo apt update
```

```bash
sudo apt upgrade
```

업데이트 과정에서 서비스 재시작 확인 창이 나타나는 경우 내용을 확인한 뒤 진행합니다. 시스템 재부팅이 필요한 경우 재부팅하고 SSH로 다시 접속합니다.

Ubuntu 22.04에서 시스템 패키지를 업데이트한 뒤 ROS-Base를 설치합니다.

```bash
sudo apt install ros-humble-ros-base
```

ROS 2 환경을 불러옵니다.

```bash
source /opt/ros/humble/setup.bash
```

```bash
echo "$ROS_DISTRO"
```

출력이 `humble`인지 확인합니다.

## 2. TurtleBot3 패키지 설치 및 빌드

**[TurtleBot3 SBC에서 실행]**

<p align="center">
  <img src="images/02_build_workflow.png" alt="ROS 2 및 TurtleBot3 패키지 설치와 빌드 과정" width="750" />
</p>

### 2-1. 필수 개발 패키지 설치

```bash
sudo apt update
```

```bash
sudo apt install -y git python3-argcomplete python3-colcon-common-extensions libboost-system-dev build-essential libudev-dev
```

| 패키지 | 역할 |
| --- | --- |
| `git` | GitHub 소스 코드 다운로드 |
| `python3-argcomplete` | 명령어 자동 완성 지원 |
| `python3-colcon-common-extensions` | ROS 2 작업공간 빌드 |
| `libboost-system-dev` | Boost System 개발 라이브러리 |
| `build-essential` | C/C++ 컴파일 및 빌드 도구 |
| `libudev-dev` | USB·시리얼 장치 탐색 관련 개발 라이브러리 |

### 2-2. TurtleBot3 의존성 패키지 설치

각 패키지를 순서대로 설치합니다.

```bash
sudo apt install -y ros-humble-hls-lfcd-lds-driver
```

```bash
sudo apt install -y ros-humble-turtlebot3-msgs
```

```bash
sudo apt install -y ros-humble-dynamixel-sdk
```

```bash
sudo apt install -y ros-humble-xacro
```

### 2-3. ROS 2 작업공간 생성

```bash
mkdir -p ~/turtlebot3_ws/src
```

```bash
cd ~/turtlebot3_ws/src
```

### 2-4. GitHub에서 소스 코드 다운로드

TurtleBot3 Humble 브랜치를 다운로드합니다.

```bash
git clone -b humble https://github.com/ROBOTIS-GIT/turtlebot3.git
```

LDS-02용 드라이버를 다운로드합니다.

```bash
git clone -b humble https://github.com/ROBOTIS-GIT/ld08_driver.git
```

LDS-03용 드라이버를 다운로드합니다.

```bash
git clone -b humble https://github.com/ROBOTIS-GIT/coin_d4_driver.git
```

> 이미 같은 이름의 저장소 폴더가 존재하면 다시 clone하지 않고 현재 브랜치와 저장소 상태를 확인합니다.

### 2-5. SBC에서 불필요한 SLAM 및 Navigation 패키지 제외

이 교육에서는 SLAM과 Navigation 연산을 Remote PC에서 수행하므로 Raspberry Pi에서 해당 패키지를 빌드하지 않습니다.

```bash
cd ~/turtlebot3_ws/src/turtlebot3
```

```bash
ls
```

파일을 삭제하지 않고 Colcon의 빌드 탐색 대상에서 제외합니다.

```bash
touch turtlebot3_cartographer/COLCON_IGNORE
```

```bash
touch turtlebot3_navigation2/COLCON_IGNORE
```

> ROBOTIS 공식 가이드에서는 두 패키지 폴더를 제거하지만, 이 문서에서는 소스 코드를 보존하기 위해 `COLCON_IGNORE`를 사용합니다. 이후 SBC에서 직접 SLAM이나 Navigation을 수행하려는 경우에는 해당 표시 파일을 제거하고 의존성을 설치한 후 다시 빌드해야 합니다.

### 2-6. ROS 2 환경 설정

작업공간의 최상위 경로로 이동합니다.

```bash
cd ~/turtlebot3_ws
```

새 Bash 터미널을 열 때 ROS 2 환경이 자동으로 설정되도록 등록합니다. 아래 명령어는 동일한 줄이 이미 있을 경우 중복 추가하지 않습니다.

```bash
grep -qxF 'source /opt/ros/humble/setup.bash' ~/.bashrc || echo 'source /opt/ros/humble/setup.bash' >> ~/.bashrc
```

```bash
source ~/.bashrc
```

> [!NOTE]
> 기존에 다른 ROS 배포판이나 아직 빌드하지 않은 작업공간을 `.bashrc`에서 불러오도록 설정했다면 해당 설정을 먼저 확인합니다. 최초 빌드 환경은 Humble의 기본 환경을 기준으로 합니다.

### 2-7. TurtleBot3 패키지 빌드

SBC의 메모리 상태를 확인합니다.

```bash
free -h
```

빌드 프로세스를 한 개 패키지씩 실행하도록 제한합니다.

```bash
colcon build --symlink-install --parallel-workers 1
```

- `--symlink-install`: 가능한 파일은 심볼릭 링크 방식으로 설치합니다.
- `--parallel-workers 1`: 동시에 빌드하는 패키지 수를 1개로 제한합니다. 패키지 내부의 컴파일 작업 수까지 제한하는 옵션은 아닙니다.

> [!IMPORTANT]
> 빌드에 1시간 이상 걸릴 수 있습니다. 2GB RAM 모델에서 메모리 부족 문제가 발생할 경우 ROBOTIS 공식 SBC 설정 가이드의 swap 설정을 참고합니다. 필요하면 패키지 내부 빌드 병렬도를 추가로 줄일 수 있습니다.
>
> 완료 메시지에서 실패한 패키지가 없는지 확인한 뒤 다음 단계로 진행합니다. 메모리 부족이 아닌 오류라면 먼저 실패한 패키지의 로그를 확인합니다.

메모리 부족으로 빌드가 실패한 경우에만 다음 명령어로 재시도할 수 있습니다.

```bash
CMAKE_BUILD_PARALLEL_LEVEL=1 MAKEFLAGS=-j1 colcon build --symlink-install --parallel-workers 1
```

### 2-8. 빌드된 작업공간 환경 설정

빌드가 완료된 후 작업공간을 자동으로 불러오도록 설정합니다.

```bash
grep -qxF 'source ~/turtlebot3_ws/install/setup.bash' ~/.bashrc || echo 'source ~/turtlebot3_ws/install/setup.bash' >> ~/.bashrc
```

```bash
source ~/.bashrc
```

### 2-9. 패키지 설치 결과 확인

```bash
ros2 pkg list | grep turtlebot3
```

`turtlebot3_bringup`, `turtlebot3_node`, `turtlebot3_msgs` 등의 패키지가 표시되는지 확인합니다.

```bash
ros2 pkg prefix turtlebot3_bringup
```

빌드한 작업공간의 설치 경로가 표시되는지 확인합니다.

## 3. OpenCR USB 포트 설정

**[TurtleBot3 SBC에서 실행]**

OpenCR은 TurtleBot3의 모터 및 센서 통신을 위한 제어 보드입니다. Raspberry Pi와 OpenCR 간 USB 시리얼 통신을 사용할 수 있도록 udev 규칙을 등록합니다.

### 3-1. udev 규칙 파일 복사

```bash
sudo cp "$(ros2 pkg prefix turtlebot3_bringup)/share/turtlebot3_bringup/script/99-turtlebot3-cdc.rules" /etc/udev/rules.d/
```

### 3-2. udev 규칙 갱신

```bash
sudo udevadm control --reload-rules
```

```bash
sudo udevadm trigger
```

### 3-3. OpenCR USB 장치 연결 확인

Raspberry Pi와 OpenCR이 USB 케이블로 연결되어 있는지 확인합니다.

```bash
ls -l /dev/ttyACM*
```

일반적으로 `/dev/ttyACM0` 등의 시리얼 장치가 표시됩니다. 표시되지 않으면 OpenCR 전원, USB 케이블 및 연결 상태를 확인합니다.

> [!IMPORTANT]
> USB 포트 설정은 OpenCR 펌웨어 업데이트와 다른 작업입니다. 펌웨어가 설치되어 있지 않거나 버전이 맞지 않는 경우 [ROBOTIS 공식 OpenCR Setup](https://emanual.robotis.com/docs/en/platform/turtlebot3/opencr_setup/)에서 사용하는 TurtleBot3 모델에 맞게 펌웨어를 설정합니다.

## 4. ROS 2 환경 변수 설정

### 4-1. ROS Domain ID 설정

ROS 2는 DDS 기반 통신을 사용합니다. 같은 ROS Domain ID를 사용하는 장치끼리 서로 노드 및 토픽을 발견할 수 있습니다(네트워크와 DDS 설정도 통신 가능해야 함).

공식 TurtleBot3 권장값은 `30`입니다. 교육 중 여러 조가 같은 네트워크를 공유한다면 조별로 서로 다른 Domain ID를 부여합니다.

| 실습 조 | Remote PC | 해당 TurtleBot3 SBC |
| --- | --- | --- |
| A조 | 30 | 30 |
| B조 | 31 | 31 |
| C조 | 32 | 32 |

<p align="center">
  <img src="images/03_domain_id_conflict.png" alt="여러 로봇이 같은 ROS Domain ID를 사용했을 때 토픽이 섞일 수 있는 문제" width="750" />
</p>

> [!CAUTION]
> 같은 네트워크에서 동일한 토픽 이름과 Domain ID를 사용하면 다른 조의 속도 명령이 다른 로봇에 전달될 수 있습니다. 로봇을 구동하기 전에 Remote PC와 해당 로봇의 Domain ID를 반드시 확인합니다.

**[TurtleBot3 SBC 및 Remote PC 각각에서 실행]**

기존 설정을 확인합니다.

```bash
grep -n 'ROS_DOMAIN_ID' ~/.bashrc
```

`.bashrc`에 기존 Domain ID 설정이 있다면 아래 명령어로 열어 중복 설정 없이 기존 값을 수정합니다.

```bash
nano ~/.bashrc
```

예시 설정값 (A조):

```bash
export ROS_DOMAIN_ID=30
```

위 줄은 `.bashrc`에 입력할 내용입니다. 기존 줄을 변경하거나 파일 마지막에 한 번만 추가합니다. B조라면 `31` 등 지정된 값을 사용하며, 두 장치에 동일한 값을 적용합니다.

```bash
source ~/.bashrc
```

```bash
echo "$ROS_DOMAIN_ID"
```

ROS Domain ID가 변경되면 이미 실행 중인 ROS 2 노드를 종료하고 변경된 환경에서 다시 실행합니다.

### 4-2. TurtleBot3 모델 설정

**[TurtleBot3 SBC 및 Remote PC 각각에서 설정]**

실제 사용 중인 모델과 일치하는 값을 지정합니다.

| 실제 모델 | 환경 변수 값 |
| --- | --- |
| Burger | `burger` |
| Waffle | `waffle` |
| Waffle Pi | `waffle_pi` |

```bash
nano ~/.bashrc
```

본 실습에서 사용하는 Waffle의 설정 예시입니다. 실제 모델이 다른 경우 해당 값으로 변경합니다.

```bash
export TURTLEBOT3_MODEL=waffle
```

위 줄을 `.bashrc`에 한 번만 등록하고 저장합니다.

```bash
source ~/.bashrc
```

```bash
echo "$TURTLEBOT3_MODEL"
```

### 4-3. LiDAR 모델 설정

**[TurtleBot3 SBC에서 설정]**

실제 장착된 LiDAR 제품의 모델명을 확인합니다. TurtleBot3의 생산 시기 및 구성에 따라 사용하는 LiDAR가 다를 수 있습니다.

```bash
nano ~/.bashrc
```

장착된 센서 모델에 맞게 **다음 세 가지 중 하나만** `.bashrc`에 설정합니다.

| 장착 센서 | 설정값 |
| --- | --- |
| LDS-01 | `export LDS_MODEL=LDS-01` |
| LDS-02 | `export LDS_MODEL=LDS-02` |
| LDS-03 | `export LDS_MODEL=LDS-03` |

예를 들어 LDS-02가 장착된 경우 다음 줄을 등록합니다.

```bash
export LDS_MODEL=LDS-02
```

```bash
source ~/.bashrc
```

```bash
echo "$LDS_MODEL"
```

## 5. TurtleBot3 구동 환경 및 ROS 2 통신 확인

### 5-1. 실제 로봇 Bringup 실행

**[TurtleBot3 SBC에서 실행]**

> [!CAUTION]
> 실제 로봇의 구동 상태와 주변 안전을 확인합니다. 최초 통신 테스트에서는 속도 명령을 발행하지 않습니다. 실행 중 이상 현상이 발생하면 노드를 종료하고 로봇 전원을 안전하게 차단할 수 있도록 준비합니다.

OpenCR 펌웨어와 USB 설정, TurtleBot3 모델 및 LiDAR 모델이 올바르게 준비되었는지 확인한 후 실행합니다.

```bash
ros2 launch turtlebot3_bringup robot.launch.py
```

오류가 발생하지 않고 모터 및 LiDAR 관련 노드가 실행되는지 확인합니다. Bringup 터미널은 유지합니다.

### 5-2. Remote PC에서 통신 확인

**[Remote PC의 로컬 터미널에서 실행]**

ROS 2 Desktop 및 TurtleBot3 관련 Remote PC 패키지가 준비되어 있어야 합니다.

```bash
source /opt/ros/humble/setup.bash
```

```bash
echo "$ROS_DOMAIN_ID"
```

SBC와 값이 동일한지 확인합니다.

```bash
ros2 topic list
```

`/scan`, `/odom`, `/imu` 등 실제 로봇에서 발행하는 토픽이 나타나는지 확인합니다. 사용 중인 모델과 설정에 따라 토픽 목록은 달라질 수 있습니다.

LiDAR 토픽 정보 확인 예시:

```bash
ros2 topic info /scan
```

테스트를 종료할 경우 Bringup 터미널에서 `Ctrl + C`를 누릅니다.

## 6. 카메라 설정 (선택)

카메라가 장착되어 있고 영상 실습이 필요한 경우에만 진행합니다. LiDAR 기반 SLAM 및 Navigation의 필수 설치 단계는 아닙니다.

ROBOTIS에서 안내하는 카메라 방식은 크게 libcamera 기반 `camera_ros`와 V4L2 기반 `v4l2_camera`로 구분됩니다. 원본 교육자료는 Raspberry Pi 4 + Ubuntu 22.04 환경에서 **Legacy 방식의 V4L2 카메라 설정**을 사용하는 예제입니다.

> [!IMPORTANT]
> 이미 libcamera 또는 `camera_ros`를 사용하여 카메라가 정상 동작하는 경우 아래 Legacy 설정을 적용하지 않습니다. Legacy 설정을 활성화하면 libcamera 기반 카메라 구성이 동작하지 않을 수 있습니다. USB UVC 카메라처럼 이미 V4L2 장치로 인식되는 카메라 역시 Legacy 설정이 필요하지 않습니다.

### 6-1. V4L2 카메라 관련 패키지 설치

**[TurtleBot3 SBC에서 실행]**

```bash
sudo apt update
```

```bash
sudo apt install -y ros-humble-v4l2-camera ros-humble-image-transport-plugins v4l-utils
```

현재 카메라 장치가 V4L2로 인식되는지 확인합니다.

```bash
v4l2-ctl --list-devices
```

이미 올바른 영상 캡처 장치가 인식된다면 Legacy 설정을 생략하고 6-4단계로 진행합니다.

### 6-2. Legacy Camera 활성화 (필요한 CSI 카메라에 한해 적용)

**[TurtleBot3 SBC]**

Ubuntu 22.04 / Raspberry Pi 4 환경에서 Legacy V4L2 방식이 필요한 카메라에만 적용합니다.

```bash
sudo apt install -y raspi-config
```

```bash
sudo raspi-config
```

메뉴에서 **Interface Options → I1 Legacy Camera**가 존재하는 경우 Legacy Camera를 활성화합니다.

<p align="center">
  <img src="images/04_legacy_camera_menu.png" alt="raspi-config Interface Options에서 Legacy Camera 활성화 예시" width="750" />
</p>

> 메뉴가 없는 경우 동일 메뉴가 있다고 가정하지 않습니다. 사용하는 Ubuntu 이미지, 펌웨어, 카메라 모듈의 호환성을 공식 가이드에서 확인합니다.

### 6-3. 카메라 부팅 설정 수정 (Legacy 방식에 필요한 경우)

현재 설정을 보존해 둡니다. 백업 파일이 이미 있는 경우 덮어쓰지 않고 기존 백업을 확인합니다.

```bash
sudo cp -n /boot/firmware/config.txt /boot/firmware/config.txt.pre-legacy
```

```bash
sudo nano /boot/firmware/config.txt
```

기존 카메라 관련 설정을 확인하고 필요한 경우 다음 값을 적용합니다. 동일 설정을 여러 곳에 중복 추가하지 않습니다.

```ini
# Disable libcamera auto detection
camera_auto_detect=0

# Enable legacy camera stack
start_x=1
```

저장: `Ctrl + O` → Enter, 종료: `Ctrl + X`.

설정 변경이 완료되면 시스템을 재부팅합니다.

```bash
sudo reboot
```

> 재부팅하면 SSH 접속이 종료됩니다. Raspberry Pi 부팅 후 다시 SSH로 접속합니다. Legacy 설정 때문에 libcamera 카메라가 인식되지 않으면 변경한 설정을 복원하고 재부팅한 뒤 libcamera 방식으로 진행합니다.

### 6-4. 카메라 장치 확인

**[TurtleBot3 SBC]**

```bash
v4l2-ctl --list-devices
```

영상 캡처 장치로 표시되는 `/dev/videoX`를 확인합니다. `/dev/video0`은 예시이며 실제 장치 번호는 환경에 따라 다릅니다.

### 6-5. 카메라 노드 실행

**[TurtleBot3 SBC]**

해당 카메라를 이미 사용하는 다른 노드가 실행 중이라면 먼저 종료한 뒤 V4L2 카메라 노드를 실행합니다.

```bash
ros2 run v4l2_camera v4l2_camera_node --ros-args -r __ns:=/camera -p video_device:=/dev/video0
```

`/dev/video0`은 앞 단계에서 확인한 카메라 장치로 변경합니다. 네임스페이스를 `/camera`로 설정했으므로 정상 실행 시 일반적으로 `/camera/image_raw` 등의 토픽이 생성됩니다.

카메라 노드는 종료하지 않고 실행 상태를 유지합니다.

### 6-6. Remote PC 영상 시각화 도구 설치

**[Remote PC의 로컬 터미널에서 실행]**

```bash
sudo apt update
```

```bash
sudo apt install -y ros-humble-rqt-image-view
```

```bash
sudo apt install -y ros-humble-image-transport-plugins
```

```bash
source /opt/ros/humble/setup.bash
```

```bash
echo "$ROS_DOMAIN_ID"
```

Raspberry Pi와 동일한 ROS Domain ID인지 확인합니다.

### 6-7. 영상 토픽 확인 및 rqt_image_view 실행

```bash
ros2 topic list
```

<p align="center">
  <img src="images/06_camera_topics.png" alt="카메라 이미지 관련 토픽이 표시된 ros2 topic list 실행 화면" width="750" />
</p>

원본 실행 화면은 네임스페이스를 지정하지 않은 예시이므로 `/image_raw`와 `/image_raw/compressed`가 표시됩니다. 6-5단계의 명령어로 실행한 경우에는 `/camera/image_raw`를 확인합니다.

```bash
ros2 run rqt_image_view rqt_image_view
```

rqt_image_view의 토픽 목록에서 실제 발행 중인 영상의 기본 토픽(예: `/camera/image_raw` 또는 `/image_raw`)을 선택하여 영상이 출력되는지 확인합니다.

### 6-8. 압축 영상 및 image_transport 경고 확인

카메라 영상은 압축 토픽으로 전송하는 경우 네트워크 사용량을 줄일 수 있습니다. 압축 토픽의 실제 존재 여부와 수신 상태를 확인합니다.

```bash
ros2 topic info /camera/image_raw/compressed
```

```bash
ros2 topic hz /camera/image_raw/compressed
```

실제 토픽 이름에 맞게 명령어를 수정합니다. `ros2 topic hz`는 `Ctrl + C`로 종료할 수 있습니다.

<p align="center">
  <img src="images/05_image_transport_warning.png" alt="압축 영상 토픽을 직접 구독할 때 나타날 수 있는 image_transport 경고 예시" width="750" />
</p>

> [!NOTE]
> 위 사진은 정상 영상 출력이 아니라 **image_transport 경고 예시**입니다. 압축 토픽을 일반 Image 타입의 기본 토픽으로 구독하면 연결 문제가 발생할 수 있습니다. 먼저 기본 영상 토픽을 선택하여 정상 수신을 확인하고, rqt의 압축 transport 선택 기능이 제공되는 환경에서는 기본 토픽에 `compressed` transport를 사용합니다. 토픽 경로 및 메시지 타입을 실제 실행 결과에 맞게 확인합니다.

| 토픽 예시 | 메시지 타입 |
| --- | --- |
| `/camera/image_raw` | `sensor_msgs/msg/Image` |
| `/camera/image_raw/compressed` | `sensor_msgs/msg/CompressedImage` |

## 7. SBC 시스템 옵션 (필요한 경우에만)

기본 설치와 통신이 정상적으로 완료된 뒤, 무인 로봇의 특수한 운영 환경에서만 검토합니다.

### 7-1. 네트워크 연결 대기로 인한 부팅 지연 진단

**[TurtleBot3 SBC]**

<p align="center">
  <img src="images/01_boot_network_wait.png" alt="네트워크 연결 대기 서비스가 부팅에 미치는 영향을 설명하는 그림" width="750" />
</p>

네트워크 연결 실패로 부팅이 지연된다면 먼저 실제 원인을 확인합니다.

```bash
systemd-analyze blame
```

```bash
systemctl status systemd-networkd-wait-online.service
```

> [!CAUTION]
> 이 서비스를 마스킹하면 네트워크가 준비될 때까지 기다리는 동작을 생략하므로 네트워크에 의존하는 서비스의 시작에 영향을 줄 수 있습니다. 단순한 ROS 2 설치에 필요한 설정이 아니며 기본적으로 유지하는 것을 권장합니다. 실제 부팅 지연이 확인되고 해당 서비스에 의존하는 작업을 검토한 경우에만 관리자 판단으로 적용합니다.

필요한 경우에만 다음 명령어를 실행합니다.

```bash
sudo systemctl mask systemd-networkd-wait-online.service
```

원래 동작을 복원하려면:

```bash
sudo systemctl unmask systemd-networkd-wait-online.service
```

### 7-2. 절전 및 최대 절전 모드 설정 (선택)

Ubuntu Server의 기본 상태에서 절전으로 인한 문제가 발생하지 않는다면 생략합니다.

배터리로 운영되는 로봇에서 절전이 사라지면 소비 전력 및 운영 시간이 달라질 수 있으므로 장시간 상시 구동이 필요한 경우에만 시스템 전체 설정을 검토합니다.

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

원래 설정으로 되돌리려면:

```bash
sudo systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

## 8. 설치 완료 확인

- [ ] Raspberry Pi의 ROS 2 Humble (ROS-Base) 설치
- [ ] TurtleBot3 소스 다운로드 및 빌드 완료
- [ ] OpenCR USB 통신 및 펌웨어 확인
- [ ] Remote PC와 SBC의 ROS Domain ID 일치
- [ ] TurtleBot3 모델 및 LiDAR 모델 확인
- [ ] 실제 로봇 Bringup 실행 및 토픽 수신 확인
- [ ] 카메라 노드 실행 및 영상 수신 확인 (선택)

## 참고 자료

- [ROS 2 Humble 공식 Ubuntu 설치 가이드](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)
- [ROBOTIS TurtleBot3 SBC Setup](https://docs.robotis.com/docs/systems/turtlebot3/quick_start_guide/sbc_setup/)
- [ROBOTIS OpenCR Setup](https://emanual.robotis.com/docs/en/platform/turtlebot3/opencr_setup/)
- [ROBOTIS TurtleBot3 GitHub](https://github.com/ROBOTIS-GIT/turtlebot3)
- [ROBOTIS Raspberry Pi Camera 참고 자료](https://emanual.robotis.com/docs/en/platform/turtlebot3/appendix_raspi_cam/)

---

**FuelLogic | 퓰로직**
