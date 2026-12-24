# ROS 2 Humble 설치 및 기초 실습

**FuelLogic(퓰로직) | ROS 2 자율주행 로봇 실습 교육**

이번 챕터에서는 Ubuntu에 ROS 2 Humble을 설치하고, 노드 간 통신 및 Turtlesim 시뮬레이션을 실습합니다. 이후 실제 로봇에 사용되는 Raspberry Pi 4에 Ubuntu Server를 설치하고 노트북에서 원격으로 접속하는 방법을 학습합니다.

## 실습 환경

| 구분 | 노트북 (Remote PC) | Raspberry Pi 4 (SBC) |
| --- | --- | --- |
| 운영체제 | Ubuntu 22.04 LTS Desktop | Ubuntu 22.04 LTS Server (64-bit) |
| ROS 버전 | ROS 2 Humble | ROS 2 Humble |
| 설치 유형 | Desktop | ROS Base |
| 역할 | 로봇 제어, 시각화, 알고리즘 실행 | 센서 및 모터 연결, 로봇 데이터 송수신 |

> Ubuntu 버전에 맞는 ROS 2 배포판을 설치해야 합니다. 이 교육에서는 Ubuntu 22.04 LTS와 ROS 2 Humble을 기준으로 진행합니다.

## 목차

1. [ROS 2 Humble 설치](#1-ros-2-humble-설치)
2. [ROS 2 설치 확인 및 환경 설정](#2-ros-2-설치-확인-및-환경-설정)
3. [Turtlesim 2D 실습](#3-turtlesim-2d-실습)
4. [rqt 설치 및 활용](#4-rqt-설치-및-활용)
5. [Raspberry Pi 4 Ubuntu 설치](#5-raspberry-pi-4-ubuntu-설치)
6. [SSH 원격 접속 및 VS Code](#6-ssh-원격-접속-및-vs-code)
7. [Raspberry Pi ROS 2 설치 및 통신 확인](#7-raspberry-pi-ros-2-설치-및-통신-확인)

---

## 1. ROS 2 Humble 설치

**실행 위치: 노트북 (Remote PC)**

공식 설치 문서: [ROS 2 Humble — Ubuntu (Debian packages)](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)

터미널을 여는 단축키: `Ctrl + Alt + T`

### 1.1 Ubuntu 버전 확인

```bash
lsb_release -a
```

출력에서 다음 내용을 확인합니다.

```text
Release:        22.04
Codename:       jammy
```

### 1.2 UTF-8 Locale 설정

ROS 2는 UTF-8 문자 인코딩 환경을 사용합니다. 먼저 현재 언어 환경을 확인합니다.

```bash
locale
```

UTF-8 환경을 설정합니다.

```bash
sudo apt update
sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
```

설정 확인:

```bash
locale
```

### 1.3 Ubuntu Universe 저장소 활성화

ROS 2 설치에 필요한 의존성 패키지를 내려받을 수 있도록 Universe 저장소를 활성화합니다.

```bash
sudo apt install software-properties-common
sudo add-apt-repository universe
```

### 1.4 ROS 2 APT 저장소 및 키 등록

Ubuntu가 ROS 2 공식 패키지를 찾고 설치할 수 있도록 APT 저장소를 설정합니다.

```bash
sudo apt update
sudo apt install curl -y
```

최신 ROS APT Source 릴리스 버전을 확인합니다.

```bash
export ROS_APT_SOURCE_VERSION=$(curl -fsSL -o /dev/null -w '%{url_effective}' https://github.com/ros-infrastructure/ros-apt-source/releases/latest | awk -F/ '{print $NF}')
```

현재 Ubuntu 버전에 맞는 설치 패키지를 다운로드하고 등록합니다.

```bash
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
```

### 1.5 시스템 패키지 목록 갱신 및 업데이트

```bash
sudo apt update
sudo apt upgrade
```

> `apt update`는 패키지 목록을 갱신하고, `apt upgrade`는 설치된 패키지를 업데이트합니다. ROS 패키지를 소스에서 빌드하는 명령어는 아닙니다.

### 1.6 ROS 2 Humble Desktop 설치

노트북에서는 RViz, 데모 및 교육용 패키지가 포함된 Desktop 버전을 설치합니다.

```bash
sudo apt install ros-humble-desktop
```

| 설치 유형 | 명령어 | 용도 |
| --- | --- | --- |
| Desktop | `sudo apt install ros-humble-desktop` | 노트북, RViz, GUI, 기초 실습 |
| ROS Base | `sudo apt install ros-humble-ros-base` | Raspberry Pi, 서버, GUI가 필요 없는 환경 |

> 노트북에서는 Desktop 설치를 권장합니다. Raspberry Pi에는 7장에서 ROS Base를 설치합니다.

### 1.7 ROS 2 환경 불러오기

```bash
source /opt/ros/humble/setup.bash
```

`source` 명령어는 현재 터미널에 ROS 2 명령어 및 패키지 검색에 필요한 환경 변수를 적용합니다.

---

## 2. ROS 2 설치 확인 및 환경 설정

### 2.1 Talker / Listener 통신 실습

두 개의 터미널에서 각각 Talker와 Listener 노드를 실행합니다.

- **Talker (Publisher):** 메시지를 발행하는 노드
- **Listener (Subscriber):** 발행된 메시지를 구독하는 노드
- **Topic:** 노드 사이에서 메시지가 전달되는 통신 경로

```mermaid
flowchart LR
    A["Talker<br/>Publisher"] --> B["/chatter<br/>Topic"]
    B --> C["Listener<br/>Subscriber"]
```

#### 터미널 1 — Talker 실행

```bash
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_cpp talker
```

출력 예시:

```text
[INFO] [talker]: Publishing: 'Hello World: 1'
[INFO] [talker]: Publishing: 'Hello World: 2'
```

#### 터미널 2 — Listener 실행

```bash
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_py listener
```

출력 예시:

```text
[INFO] [listener]: I heard: [Hello World: 1]
[INFO] [listener]: I heard: [Hello World: 2]
```

Listener에서 Talker가 발행한 메시지가 출력되면 ROS 2 통신이 정상적으로 작동하는 것입니다.

실습 종료 시 각 터미널에서 `Ctrl + C`를 누릅니다.

### 2.2 ROS 2 자동 환경 설정

새 터미널을 열 때마다 `source /opt/ros/humble/setup.bash`를 입력하지 않도록 Bash 설정 파일에 등록합니다.

```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

> 위의 `echo` 명령어는 한 번만 실행하면 됩니다. 이후 새로운 Bash 터미널을 열면 ROS 2 환경이 자동으로 설정됩니다.

### 2.3 환경 변수 확인

```bash
printenv | grep -i ROS
```

확인할 주요 항목:

```text
ROS_VERSION=2
ROS_DISTRO=humble
```

---

## 3. Turtlesim 2D 실습

Turtlesim은 ROS 2의 노드, 토픽, 서비스 및 액션을 학습하기 위한 간단한 2D 시뮬레이터입니다. 실제 로봇을 사용하기 전에 ROS 2 통신과 이동 명령을 실습할 수 있습니다.

**실행 위치: 노트북**

### 3.1 Turtlesim 설치

```bash
sudo apt update
sudo apt install ros-humble-turtlesim
```

### 3.2 설치된 실행 파일 확인

```bash
ros2 pkg executables turtlesim
```

출력 예시:

```text
turtlesim draw_square
turtlesim mimic
turtlesim turtle_teleop_key
turtlesim turtlesim_node
```

### 3.3 Turtlesim 실행

#### 터미널 1 — 시뮬레이터 실행

```bash
ros2 run turtlesim turtlesim_node
```

파란색 2D 화면과 거북이가 나타납니다. 이 터미널은 종료하지 않고 유지합니다.

#### 터미널 2 — 키보드 제어

```bash
ros2 run turtlesim turtle_teleop_key
```

터미널 2를 선택한 상태에서 방향키를 사용해 거북이를 움직입니다.

| 키 | 동작 |
| --- | --- |
| ↑ | 전진 |
| ↓ | 후진 |
| ← | 왼쪽 회전 |
| → | 오른쪽 회전 |

### 3.4 ROS 2 통신 구조 확인

시뮬레이터와 키보드 제어 노드를 실행해 둔 상태에서 새 터미널(터미널 3)을 엽니다.

#### 실행 중인 노드 확인

```bash
ros2 node list
```

#### 토픽 목록 확인

```bash
ros2 topic list
```

#### 서비스 목록 확인

```bash
ros2 service list
```

#### 액션 목록 확인

```bash
ros2 action list
```

| 구분 | 설명 | Turtlesim 예시 |
| --- | --- | --- |
| Node | 독립적으로 실행되는 프로그램 단위 | `/turtlesim`, `/teleop_turtle` |
| Topic | 데이터를 지속적으로 발행·구독하는 통신 경로 | `/turtle1/cmd_vel`, `/turtle1/pose` |
| Service | 요청을 보내고 응답을 받는 통신 방식 | `/clear`, `/spawn` |
| Action | 목표를 전달하고 진행 상태 및 결과를 받는 방식 | `/turtle1/rotate_absolute` |

#### (추가 실습) 이동 명령 확인

터미널 3에서 다음 명령을 실행한 후 터미널 2에서 거북이를 조작합니다.

```bash
ros2 topic echo /turtle1/cmd_vel
```

`linear.x`와 `angular.z` 값이 변화하는 것을 확인합니다.

---

## 4. rqt 설치 및 활용

rqt는 ROS 2의 데이터를 확인하고 서비스 호출 등의 기능을 사용할 수 있는 GUI 도구입니다.

### 4.1 rqt 설치

```bash
sudo apt update
sudo apt install ros-humble-rqt ros-humble-rqt-common-plugins
```

### 4.2 rqt 실행

Turtlesim 노드가 실행 중인 상태에서 새 터미널을 열어 실행합니다.

```bash
rqt
```

상단 메뉴에서 다음 항목을 선택합니다.

```text
Plugins → Services → Service Caller
```

### 4.3 서비스 호출 — 그려진 경로 지우기

1. Service 목록에서 `/clear`를 선택합니다.
2. **Call** 버튼을 클릭합니다.
3. 시뮬레이터 화면에서 거북이가 그린 경로가 지워지는지 확인합니다.

동일한 작업은 터미널에서도 실행할 수 있습니다.

```bash
ros2 service call /clear std_srvs/srv/Empty "{}"
```

### 4.4 서비스 호출 — 두 번째 거북이 생성

1. Service 목록에서 `/spawn`을 선택합니다.
2. 요청 필드에 다음 값을 입력합니다.

| 필드 | 값 | 의미 |
| --- | --- | --- |
| x | 1.0 | 생성 위치의 x좌표 |
| y | 1.0 | 생성 위치의 y좌표 |
| theta | 0.0 | 초기 방향 (rad) |
| name | `'turtle2'` | 새 거북이 이름 |

3. **Call** 버튼을 클릭합니다.
4. Turtlesim 창에 두 번째 거북이가 생성되는지 확인합니다.

rqt 대신 명령어로 생성할 수도 있습니다. 이미 `turtle2`를 생성했다면 다시 호출하지 않습니다.

```bash
ros2 service call /spawn turtlesim/srv/Spawn "{x: 1.0, y: 1.0, theta: 0.0, name: 'turtle2'}"
```

### 4.5 두 번째 거북이 키보드 제어 (Remapping)

기본 키보드 제어 노드는 `turtle1`에 이동 명령을 전달합니다. 다음 명령어로 통신 경로를 변경하면 `turtle2`를 제어할 수 있습니다.

#### 터미널 4 — turtle2 제어

```bash
ros2 run turtlesim turtle_teleop_key --ros-args \
  --remap __node:=teleop_turtle2 \
  --remap turtle1/cmd_vel:=turtle2/cmd_vel \
  --remap turtle1/rotate_absolute:=turtle2/rotate_absolute
```

| 옵션 | 의미 |
| --- | --- |
| `--ros-args` | ROS 2 전용 옵션 입력 |
| `--remap __node` | 두 번째 제어 노드의 이름 변경 |
| `turtle1/cmd_vel:=turtle2/cmd_vel` | 이동 명령의 토픽 변경 |
| `turtle1/rotate_absolute:=turtle2/rotate_absolute` | 회전 액션 이름 변경 |

#### 결과 확인

```bash
ros2 node list
ros2 topic list
ros2 action list
```

`/turtle1/cmd_vel`과 `/turtle2/cmd_vel`이 각각 존재하는지 확인합니다.

---

## 5. Raspberry Pi 4 Ubuntu 설치

실제 로봇에서는 Raspberry Pi가 센서 데이터 수집과 모터 제어 등을 수행합니다. Ubuntu Server와 SSH를 사용하면 별도의 모니터 없이 노트북에서 Raspberry Pi를 조작할 수 있습니다.

### 5.1 준비물

- Raspberry Pi 4 및 전원 공급 장치
- microSD 카드 및 카드 리더기
- Ubuntu 노트북
- 노트북과 Raspberry Pi가 연결될 Wi-Fi 네트워크

### 5.2 Raspberry Pi Imager 설치 및 실행

1. [Raspberry Pi Imager 공식 웹사이트](https://www.raspberrypi.com/software/)에 접속합니다.
2. Linux (x86_64)용 Imager를 다운로드합니다. (Intel/AMD 노트북 기준)
3. 다운로드 폴더로 이동하고 파일명을 확인합니다.

```bash
cd ~/Downloads
ls
```

4. AppImage 파일의 실행 권한을 부여하고 실행합니다.

```bash
chmod +x imager_2.0.12_amd64.AppImage
./imager_2.0.12_amd64.AppImage
```

> 위 파일명은 교육자료에 사용된 예시입니다. 실제로 다운로드된 Imager 파일명 또는 배포 형식에 맞게 실행합니다.

### 5.3 Raspberry Pi 기기 및 운영체제 선택

Raspberry Pi Imager에서 다음 항목을 선택합니다.

| 항목 | 선택 |
| --- | --- |
| Raspberry Pi Device | Raspberry Pi 4 |
| Operating System | Other general-purpose OS → Ubuntu → Ubuntu Server 22.04.5 LTS (64-bit) |
| Storage | Raspberry Pi에 사용할 microSD 카드 |

> [!WARNING]
> 이미지 기록 과정에서 선택한 저장장치의 기존 데이터가 삭제됩니다. microSD 카드를 정확하게 선택했는지 확인하세요.

### 5.4 OS 사용자 설정 (Customisation)

Imager에서 초기 설정을 진행합니다.

| 항목 | 설정 예시 |
| --- | --- |
| Hostname | `fl1` |
| Capital city / 시간대 | Seoul / Asia/Seoul |
| Username | `fl1` |
| Password | 본인이 직접 설정한 강력한 비밀번호 |
| Wireless LAN | 연결할 Wi-Fi 이름 및 비밀번호 |
| Enable SSH | 활성화 |
| SSH authentication | 비밀번호 또는 공개키 인증 |

1. 설정 완료 후 저장장치에 이미지를 기록합니다.
2. 기록 및 검증이 완료될 때까지 microSD 카드를 분리하지 않습니다.
3. microSD 카드를 Raspberry Pi에 삽입하고 전원을 연결합니다.
4. 첫 부팅 및 Wi-Fi 연결이 완료될 때까지 기다립니다.

> 실제 교육에서 여러 장비를 사용하는 경우 hostname을 `fl1`, `fl2` 등 서로 다르게 설정하는 것을 권장합니다. Imager 버전에 따라 메뉴 이름이나 Ubuntu 이미지의 표시 버전은 달라질 수 있습니다.

---

## 6. SSH 원격 접속 및 VS Code

**실행 위치: 노트북**

SSH(Secure Shell)는 네트워크를 통해 다른 컴퓨터의 터미널에 접속하고 명령어를 실행하도록 해 주는 프로토콜입니다.

```mermaid
flowchart LR
    A["노트북<br/>Ubuntu Desktop"] <-->|"SSH / Wi-Fi"| B["Raspberry Pi 4<br/>Ubuntu Server"]
```

### 6.1 노트북 SSH 클라이언트 설치

```bash
sudo apt update
sudo apt install openssh-client
```

### 6.2 Raspberry Pi IP 주소 확인

노트북과 Raspberry Pi를 같은 Wi-Fi 네트워크에 연결합니다.

공유기의 연결 기기 목록에서 앞서 설정한 Raspberry Pi의 hostname(`fl1`)과 IP 주소를 확인합니다. 또는 네트워크에서 mDNS가 동작한다면 다음 명령으로 확인할 수 있습니다.

```bash
ping -c 3 fl1.local
```

### 6.3 SSH 접속

확인한 IP 주소로 Raspberry Pi에 접속합니다.

예시 (IP 주소는 자신의 환경에 맞게 변경):

```bash
ssh fl1@192.168.0.100
```

mDNS 이름으로 접속 가능한 환경이라면 다음 방법도 사용할 수 있습니다.

```bash
ssh fl1@fl1.local
```

첫 접속 시 호스트 키를 확인한 후 진행하고, Imager에서 설정한 사용자 비밀번호를 입력합니다. 터미널에서 비밀번호를 입력해도 화면에 글자가 표시되지 않는 것은 정상입니다.

접속 후 다음 명령으로 Raspberry Pi에 들어왔는지 확인합니다.

```bash
hostname
whoami
hostname -I
lsb_release -a
```

정상적으로 접속한 경우 터미널 프롬프트가 다음과 유사하게 바뀝니다.

```text
fl1@fl1:~$
```

> SSH 접속 후 입력하는 명령어는 노트북이 아닌 Raspberry Pi에서 실행됩니다.

### 6.4 VS Code 설치 및 Remote - SSH 연결

1. 노트북에서 [Visual Studio Code 공식 다운로드 페이지](https://code.visualstudio.com/download)에 접속합니다.
2. Ubuntu용 `.deb` 패키지를 다운로드합니다.
3. 다운로드한 패키지를 설치합니다. 아래 명령의 파일명은 실제 파일명으로 바꿉니다.

```bash
cd ~/Downloads
ls
sudo apt install ./code_버전_amd64.deb
```

4. VS Code를 실행합니다.

```bash
code
```

5. Extensions(`Ctrl + Shift + X`)에서 Microsoft의 **Remote - SSH** 확장 프로그램을 설치합니다.
6. `Ctrl + Shift + P` → **Remote-SSH: Connect to Host...** 를 선택합니다.
7. `fl1@192.168.0.100`과 같이 자신의 Raspberry Pi의 사용자 이름과 IP 주소를 입력합니다.
8. 연결 후 터미널을 열거나 Raspberry Pi의 폴더를 열어 작업합니다.

### 6.5 (선택) 교육용 장비의 자동 APT 업데이트 설정

**실행 위치: Raspberry Pi (SSH 접속 후)**

자동 업데이트가 설치 실습 중 다른 APT 작업과 충돌하는 것을 방지할 필요가 있을 때만 설정을 변경합니다.

```bash
sudo nano /etc/apt/apt.conf.d/20auto-upgrades
```

교육 실습 중 자동 업데이트를 일시 중지하려면 기존 설정을 확인하고 다음 두 값을 설정합니다.

```text
APT::Periodic::Update-Package-Lists "0";
APT::Periodic::Unattended-Upgrade "0";
```

nano 저장 및 종료:

- `Ctrl + O`: 저장
- `Enter`: 파일명 확인
- `Ctrl + X`: 종료

변경 내용 확인:

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

> [!IMPORTANT]
> 자동 보안 업데이트 중지는 실습 중 필요한 경우에만 일시적으로 적용하세요. 실습 종료 후 변경 전 설정으로 복원하고 보안 업데이트를 적용합니다. 이미 실행 중인 APT 작업을 강제로 종료하지 않습니다.

SSH 연결을 종료하려면:

```bash
exit
```

---

## 7. Raspberry Pi ROS 2 설치 및 통신 확인

**실행 위치: Raspberry Pi (SSH 접속 후)**

### 7.1 ROS 2 설치

Raspberry Pi에 SSH로 접속한 후 [1.1~1.5의 설치 절차](#1-ros-2-humble-설치)를 동일하게 수행합니다.

Raspberry Pi에서는 GUI 프로그램이 포함되지 않은 ROS Base를 설치합니다.

```bash
sudo apt install ros-humble-ros-base
```

환경을 설정합니다.

```bash
source /opt/ros/humble/setup.bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

설치 결과를 확인합니다.

```bash
printenv | grep -i ROS
ros2 node list
```

실행 중인 노드가 없으면 `ros2 node list` 출력이 비어 있을 수 있습니다.

### 7.2 (추가 실습) 노트북과 Raspberry Pi 간 ROS 2 통신

노트북과 Raspberry Pi가 같은 로컬 네트워크에 연결되어 있어야 합니다. 두 장치에 동일한 ROS_DOMAIN_ID를 적용합니다. 아래에서는 교육용 예시로 30을 사용합니다.

**노트북 터미널:**

```bash
source /opt/ros/humble/setup.bash
export ROS_DOMAIN_ID=30
unset ROS_LOCALHOST_ONLY
ros2 run demo_nodes_cpp talker
```

**Raspberry Pi 터미널 (SSH로 접속):**

ROS Base에는 데모 노드가 포함되지 않을 수 있으므로 별도로 설치합니다.

```bash
sudo apt install ros-humble-demo-nodes-py
source /opt/ros/humble/setup.bash
export ROS_DOMAIN_ID=30
unset ROS_LOCALHOST_ONLY
ros2 run demo_nodes_py listener
```

Raspberry Pi의 Listener에서 노트북의 Talker 메시지가 수신되면 두 장치 간 ROS 2 통신이 확인된 것입니다.

> ROS 2 통신에 실패하면 두 장치의 네트워크 연결, 동일한 ROS_DOMAIN_ID, 방화벽 및 공유기의 기기 간 통신 제한 설정을 확인합니다.

---

## 실습 완료 체크리스트

- [ ] Ubuntu 22.04 LTS 및 ROS 2 Humble 설치 완료
- [ ] Talker / Listener 메시지 송수신 확인
- [ ] ROS 2 환경 자동 설정 완료
- [ ] Turtlesim 실행 및 키보드 제어
- [ ] Node / Topic / Service / Action 목록 확인
- [ ] rqt를 활용한 서비스 호출 및 turtle2 생성
- [ ] Remapping을 활용한 turtle2 제어
- [ ] Raspberry Pi 4 Ubuntu Server 설치
- [ ] 노트북에서 SSH 및 VS Code 원격 접속
- [ ] Raspberry Pi ROS Base 설치 및 ROS 2 네트워크 통신 확인

## 참고 자료

- [ROS 2 Humble Ubuntu 설치 공식 문서](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)
- [ROS 2 Humble Turtlesim 및 rqt 실습](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Introducing-Turtlesim/Introducing-Turtlesim.html)
- [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
- [Visual Studio Code 다운로드](https://code.visualstudio.com/download)

