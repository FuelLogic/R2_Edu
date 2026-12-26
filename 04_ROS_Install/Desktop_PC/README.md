# ROS 2 Humble 설치 – Ubuntu Desktop PC

본 문서는 Ubuntu 22.04 LTS가 설치된 데스크톱 PC 또는 노트북에서 ROS 2 Humble을 설치하고, 예제 노드를 실행하여 설치 상태를 확인하는 과정을 안내합니다.

## 설치 환경

| 항목 | 환경 |
| --- | --- |
| 운영체제 | Ubuntu Desktop 22.04 LTS (Jammy Jellyfish) |
| ROS 버전 | ROS 2 Humble Hawksbill |
| 아키텍처 | amd64 (64비트 x86) 또는 arm64 (64비트 ARM) |
| 설치 패키지 | `ros-humble-desktop` |

- [ROS 2 Humble 공식 설치 가이드](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)
- ROS 2 Humble 패키지 상태: [amd64](https://repo.ros2.org/status_page/ros_humble_default.html), [arm64](https://repo.ros2.org/status_page/ros_humble_ujv8.html)

> 터미널은 `Ctrl + Alt + T`로 실행합니다. 각 코드 블록의 명령어를 위에서부터 하나씩 복사하여 실행하고, 실행이 완료된 후 다음 단계로 이동합니다. 설치 과정 중 `sudo` 비밀번호 입력 시 화면에 문자가 표시되지 않는 것은 정상입니다.

### Ubuntu 버전 확인

```bash
lsb_release -a
```

Ubuntu 22.04 및 `jammy`인지 확인합니다. 다른 Ubuntu 버전에서는 아래 설치 절차를 그대로 진행하지 않습니다.

### 시스템 아키텍처 확인

```bash
dpkg --print-architecture
```

일반적인 Intel 또는 AMD 기반 PC는 `amd64`로 표시됩니다.

## 1. 로케일(Locale) 설정

ROS 2를 설치하기 전에 UTF-8 문자 인코딩이 설정되어 있는지 확인합니다.

```bash
locale
```

이미 `en_US.UTF-8`, `ko_KR.UTF-8` 등 UTF-8 로케일이 정상적으로 설정되어 있다면 2단계로 이동해도 됩니다. 그렇지 않은 경우 아래 명령어를 순서대로 실행합니다. 다음 예제는 미국 영어 로케일을 설정합니다.

APT 패키지 목록을 갱신합니다.

```bash
sudo apt update
```

로케일 관리 패키지를 설치합니다.

```bash
sudo apt install locales
```

UTF-8 로케일을 생성합니다.

```bash
sudo locale-gen en_US en_US.UTF-8
```

시스템의 기본 로케일을 설정합니다.

```bash
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
```

현재 터미널의 언어 환경 변수도 설정합니다.

```bash
export LANG=en_US.UTF-8
```

설정 결과를 확인합니다.

```bash
locale
```

## 2. Ubuntu Universe 저장소 활성화

ROS 2 설치에 필요한 Ubuntu 패키지를 사용할 수 있도록 Universe 저장소를 활성화합니다.

```bash
sudo apt update
```

저장소 관리 도구를 설치합니다.

```bash
sudo apt install software-properties-common
```

Universe 저장소를 활성화합니다.

```bash
sudo add-apt-repository universe
```

## 3. ROS 2 APT 저장소 구성

ROS 2 패키지를 APT로 설치할 수 있도록 공식 ROS 2 저장소를 등록합니다.

APT 패키지 목록을 갱신합니다.

```bash
sudo apt update
```

파일 다운로드에 필요한 `curl`을 설치합니다.

```bash
sudo apt install curl -y
```

`ros-apt-source`의 최신 릴리스 버전을 가져와 환경 변수에 저장합니다.

```bash
export ROS_APT_SOURCE_VERSION=$(curl -fsSL -o /dev/null -w '%{url_effective}' https://github.com/ros-infrastructure/ros-apt-source/releases/latest | awk -F/ '{print $NF}')
```

가져온 버전을 확인합니다.

```bash
echo "$ROS_APT_SOURCE_VERSION"
```

> 버전이 비어 있거나 오류가 발생한 경우 다음 명령어를 실행하기 전에 인터넷 연결을 확인합니다. 아래 다운로드 명령어는 환경 변수를 설정한 동일한 터미널에서 실행합니다.

현재 Ubuntu 버전에 맞는 ROS 2 저장소 설정 패키지를 다운로드합니다.

```bash
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
```

다운로드한 패키지를 설치하여 ROS 2 APT 저장소와 서명 검증 정보를 등록합니다.

```bash
sudo dpkg -i /tmp/ros2-apt-source.deb
```

## 4. ROS 2 Humble Desktop 설치

새로 등록한 저장소의 패키지 목록을 갱신합니다.

```bash
sudo apt update
```

기존 Ubuntu 패키지를 최신 상태로 업데이트합니다.

```bash
sudo apt upgrade
```

> Ubuntu 22.04를 새로 설치한 환경에서는 ROS 2 설치 전에 `systemd`, `udev` 등의 시스템 패키지를 업데이트하는 것이 중요합니다. 패키지 제거 안내가 나타나면 목록을 확인하고, 재부팅이 필요한 업데이트가 적용되었다면 재부팅한 뒤 진행합니다.

ROS 2 통신 기능, RViz, 데모 및 튜토리얼 등을 포함한 Desktop 패키지를 설치합니다.

```bash
sudo apt install ros-humble-desktop
```

### ROS 2 개발 도구 설치 (패키지 개발 실습 시 권장)

이후 ROS 2 패키지를 직접 작성하고 빌드하는 실습을 진행한다면 개발 도구도 설치합니다.

```bash
sudo apt install ros-dev-tools
```

처음부터 예제 노드만 실행하는 경우에는 이 명령어를 생략해도 됩니다.

## 5. ROS 2 환경 설정

현재 터미널에서 ROS 2 명령어와 패키지를 사용할 수 있도록 ROS 2 환경을 불러옵니다.

```bash
source /opt/ros/humble/setup.bash
```

설정된 ROS 2 배포판을 확인합니다.

```bash
echo $ROS_DISTRO
```

출력 결과가 `humble`인지 확인합니다.

### 새 터미널에서 자동으로 환경 설정하기 (선택)

기본적으로 새 터미널을 열면 ROS 2 환경을 다시 불러와야 합니다. Bash를 사용하는 경우 다음 명령어로 자동 설정할 수 있습니다.

```bash
grep -qxF 'source /opt/ros/humble/setup.bash' ~/.bashrc || echo 'source /opt/ros/humble/setup.bash' >> ~/.bashrc
```

변경 사항을 현재 터미널에 적용합니다.

```bash
source ~/.bashrc
```

> 이미 다른 ROS 배포판이나 작업공간이 `.bashrc`에 설정되어 있다면 버전 충돌이 발생하지 않도록 기존 설정을 확인합니다.

## 6. 예제 노드 실행 및 통신 테스트

`ros-humble-desktop`을 설치하면 C++ 기반 Talker 노드와 Python 기반 Listener 노드를 실행하여 메시지 송수신을 확인할 수 있습니다.

### 터미널 1 – Talker (C++ / Publisher)

ROS 2 환경을 불러옵니다. `.bashrc`에서 자동 설정한 경우에는 생략할 수 있습니다.

```bash
source /opt/ros/humble/setup.bash
```

Talker 노드를 실행합니다.

```bash
ros2 run demo_nodes_cpp talker
```

Talker는 `/chatter` 토픽을 통해 메시지를 주기적으로 발행합니다.

### 터미널 2 – Listener (Python / Subscriber)

터미널 1을 종료하지 않고 `Ctrl + Alt + T`로 새로운 터미널을 실행합니다.

ROS 2 환경을 불러옵니다. `.bashrc`에서 자동 설정한 경우에는 생략할 수 있습니다.

```bash
source /opt/ros/humble/setup.bash
```

Listener 노드를 실행합니다.

```bash
ros2 run demo_nodes_py listener
```

Listener는 `/chatter` 토픽을 구독하여 Talker가 발행한 메시지를 수신합니다.

### 실행 결과 확인

두 터미널에서 다음과 유사한 메시지가 지속적으로 표시되는지 확인합니다.

| 터미널 | 예상 출력 예시 |
| --- | --- |
| Talker | `Publishing: 'Hello World: 1'` |
| Listener | `I heard: [Hello World: 1]` |

두 노드 간 메시지가 정상적으로 전달되면 ROS 2 Humble 설치와 C++ 및 Python 노드 간 토픽 통신이 정상적으로 동작하는 것을 확인한 것입니다.

테스트를 종료하려면 각 터미널에서 `Ctrl + C`를 누릅니다.

## 7. ROS 2 제거 및 재설치 준비 (필요한 경우에만)

> [!CAUTION]
> 정상적으로 설치된 경우 이 단계를 실행하지 마세요.
> 아래 명령어는 ROS 2 Humble 관련 패키지를 제거합니다.

> **주의:** 정상적으로 설치된 경우 이 단계는 실행하지 않습니다. 아래 명령어는 ROS 2 Humble 관련 APT 패키지를 제거하기 위한 것이며, 모든 설치 오류를 해결하는 방법은 아닙니다. ROS 2를 완전히 제거하거나 초기화 후 재설치해야 하는 경우에만 사용합니다. 제거할 패키지 목록을 반드시 확인합니다.

ROS 2 Humble 관련 APT 패키지를 제거합니다.

```bash
sudo apt remove '~nros-humble-*'
```

더 이상 필요하지 않은 의존성 패키지를 확인한 뒤 제거합니다.

```bash
sudo apt autoremove
```

### ROS 2 APT 저장소까지 제거하는 경우 (선택)

ROS 2 저장소 설정 패키지도 제거하려는 경우 아래 명령어를 실행합니다. 다른 ROS 2 배포판에서 같은 저장소를 사용 중이라면 제거하지 않습니다.

```bash
sudo apt remove ros2-apt-source
```

APT 패키지 목록을 갱신합니다.

```bash
sudo apt update
```

필요하지 않은 의존성 패키지를 확인한 뒤 제거합니다.

```bash
sudo apt autoremove
```

필요한 경우 Ubuntu 패키지를 업데이트합니다.

```bash
sudo apt upgrade
```

자동 환경 설정을 추가했다면 아래 명령어로 `.bashrc`를 열고 `source /opt/ros/humble/setup.bash` 줄을 삭제한 뒤 저장합니다.

```bash
nano ~/.bashrc
```

> 위 명령어는 사용자가 생성한 ROS 2 작업공간(예: `~/ros2_ws`)을 삭제하지 않습니다. 재설치하려면 새 터미널에서 2~6단계를 다시 진행합니다.

## 참고 자료

- [ROS 2 Humble 공식 설치 문서 – Ubuntu (deb packages)](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)
- [ROS 2 APT 저장소 설정 패키지 – GitHub](https://github.com/ros-infrastructure/ros-apt-source)
- [ROS 2 Humble 튜토리얼](https://docs.ros.org/en/humble/Tutorials.html)

---

**FuelLogic | 퓰로직**
