# 03. Ubuntu 및 Linux 운영환경 이해

**FuelLogic(퓰로직) | ROS 2 자율주행 로봇 실습 교육**

ROS 2를 학습하기 전에 로봇 소프트웨어가 실행되는 운영체제를 이해하고, 터미널을 활용하여 파일 관리, 프로그램 설치, 시스템 정보 확인, 환경 설정 및 하드웨어 연결 상태를 확인합니다.

## 실습 환경

| 항목 | 환경 |
| --- | --- |
| 운영체제 | Ubuntu 22.04 LTS Desktop |
| 터미널 | Bash |
| 프로그래밍 언어 | Python 3 |
| 다음 챕터 | ROS 2 Humble 설치 |

> 이번 챕터는 ROS 2를 설치하기 전 진행하는 Linux 기초 실습입니다. 모든 기본 실습은 Ubuntu 노트북에서 진행합니다.

## 목차

1. [운영체제와 Linux](#1-운영체제와-linux)
2. [Ubuntu와 ROS 버전 호환성](#2-ubuntu와-ros-버전-호환성)
3. [터미널 및 단축키](#3-터미널-및-단축키)
4. [필수 Linux 명령어 및 실습](#4-필수-linux-명령어-및-실습)
5. [시스템 정보 확인](#5-시스템-정보-확인)
6. [프로그램 설치 및 패키지 관리](#6-프로그램-설치-및-패키지-관리)
7. [환경변수 및 환경 설정](#7-환경변수-및-환경-설정)
8. [네트워크와 SSH 원격 접속](#8-네트워크와-ssh-원격-접속)
9. [하드웨어 연결 상태 확인](#9-하드웨어-연결-상태-확인)
10. [종합 실습](#10-종합-실습)

---

## 1. 운영체제와 Linux

### 1.1 운영체제(OS)란?

운영체제(Operating System)는 컴퓨터의 하드웨어 자원을 관리하고 사용자가 프로그램을 실행할 수 있도록 지원하는 시스템 소프트웨어입니다.

대표적인 운영체제로 Windows, macOS, Linux 기반 운영체제(Ubuntu 등)가 있습니다.

```mermaid
flowchart TD
    A["응용 소프트웨어<br/>ROS 2 · Python · RViz2 · Gazebo"] <--> B["운영체제<br/>프로세스 · 메모리 · 파일 · 장치 관리"]
    B <--> C["하드웨어<br/>CPU · RAM · 저장장치 · 센서"]
```

| 운영체제의 역할 | 설명 |
| --- | --- |
| CPU 및 프로세스 관리 | 여러 프로그램의 실행 및 CPU 사용 관리 |
| 메모리 관리 | 프로그램에 필요한 메모리 할당 |
| 파일 및 저장장치 관리 | 파일과 디렉터리 저장 및 접근 |
| 하드웨어 관리 | 센서, 카메라, 모터 통신 장치 등의 인식 |
| 네트워크 통신 | 다른 컴퓨터 및 로봇과 데이터 교환 |
| 사용자 및 권한 관리 | 프로그램 실행 및 파일 접근 권한 관리 |

### 1.2 Linux와 Ubuntu의 관계

Linux는 오픈소스 운영체제의 핵심인 **커널(Kernel)** 입니다. Linux 커널에 시스템 도구, 라이브러리, 패키지 관리자 등을 조합하여 다양한 Linux 배포판(Distribution)을 구성합니다.

```mermaid
flowchart TD
    A["Linux Kernel"] --> B[Ubuntu]
    A --> C[Debian]
    A --> D[Fedora]
    A --> E[Arch Linux]
```

Ubuntu는 Linux 기반 배포판 중 하나로, 개발에 필요한 도구와 패키지를 쉽게 설치하고 관리할 수 있습니다.

### 1.3 Ubuntu Desktop과 Ubuntu Server

| 구분 | Ubuntu Desktop | Ubuntu Server |
| --- | --- | --- |
| 그래픽 화면(GUI) | 기본 제공 | 기본 설치에는 없음 |
| 사용 방식 | 마우스, 키보드, 터미널 | 터미널 및 SSH 원격 접속 |
| 주요 용도 | 개발, 시각화, 시뮬레이션 | 서비스 및 로봇 내부 프로그램 실행 |
| 교육 적용 | 학생용 노트북(Remote PC) | Raspberry Pi 등 로봇 내부 컴퓨터(SBC) |

Ubuntu Server에도 그래픽 환경을 추가할 수 있지만, 로봇 내부에서는 일반적으로 필요한 프로그램만 실행하여 자원을 효율적으로 사용합니다.

### 1.4 로봇 개발에 Ubuntu를 사용하는 이유

- ROS 2의 공식 지원 환경을 구성하기 용이합니다.
- 모터, 카메라, LiDAR 및 USB 통신 장치의 연결 상태를 확인할 수 있습니다.
- Python, C++, CMake 등 소프트웨어 개발 도구를 활용할 수 있습니다.
- SLAM, Navigation, MoveIt, AI Vision 등 로봇 소프트웨어를 통합할 수 있습니다.
- Raspberry Pi, NVIDIA Jetson, 일반 PC 및 산업용 PC 등 다양한 컴퓨터에서 활용할 수 있습니다.

```mermaid
flowchart TD
    A["로봇 응용 소프트웨어<br/>SLAM · Navigation · MoveIt · AI Vision"] --> B["ROS 2<br/>노드 및 데이터 통신"]
    B --> C["Ubuntu / Linux<br/>운영체제 및 드라이버"]
    C --> D[Raspberry Pi]
    C --> E[NVIDIA Jetson]
    C --> F[개발용 PC / 산업용 PC]
```

---

## 2. Ubuntu와 ROS 버전 호환성

### 2.1 Ubuntu 버전의 의미

예를 들어 Ubuntu **22.04 LTS**는 다음 의미를 갖습니다.

| 항목 | 의미 |
| --- | --- |
| 22 | 2022년 |
| 04 | 4월 출시 |
| LTS | Long Term Support, 장기 지원 버전 |

Ubuntu는 일반적으로 6개월마다 새로운 버전을 출시하며, LTS는 2년마다 출시됩니다.

### 2.2 Ubuntu 14.04부터 주요 ROS 버전

아래 표는 2026년 12월 24일 기준, 주요 공식 대상 Ubuntu 환경과 ROS 배포판을 역사적으로 정리한 것입니다. 과거에 지원되었던 버전도 포함하므로 모든 조합이 현재 지원된다는 뜻은 아닙니다.

| Ubuntu | 코드명 | ROS 1 | ROS 2 |
| --- | --- | --- | --- |
| 14.04 LTS | Trusty Tahr | Indigo, Jade | - |
| 16.04 LTS | Xenial Xerus | Kinetic, Lunar | Ardent |
| 18.04 LTS | Bionic Beaver | Melodic | Bouncy, Crystal, Dashing, Eloquent |
| 20.04 LTS | Focal Fossa | Noetic | Foxy, Galactic |
| **22.04 LTS** | **Jammy Jellyfish** | - | **Humble**, Iron |
| 24.04 LTS | Noble Numbat | - | Jazzy, Kilted |
| 26.04 LTS | Resolute Raccoon | - | Lyrical |
| 26.10 | Stonking Stingray | - | 일반적인 안정판 ROS 2의 공식 Tier 1 Ubuntu 대상 아님 |

ROS 1의 마지막 공식 지원 버전인 Noetic은 2025년 5월 31일 지원 종료되었습니다. 기존 프로그램을 계속 사용할 수는 있지만 신규 로봇 개발은 ROS 2를 중심으로 진행하는 것이 좋습니다.

ROS 2 Humble은 2027년 5월까지 공식 지원되는 LTS 배포판입니다. 이 과정에서는 TurtleBot3의 교육 환경과 호환성을 고려하여 Ubuntu 22.04 LTS + ROS 2 Humble을 사용합니다.

> 공식 지원 종료일은 [ROS 2 배포판 목록](https://docs.ros.org/en/rolling/Releases.html), 플랫폼별 지원 범위는 [REP-2000](https://www.ros.org/reps/rep-2000.html)을 참고합니다.

### 2.3 Ubuntu와 ROS 버전을 맞춰야 하는 이유

Ubuntu 버전이 변경되면 다음 구성 요소의 버전도 변경될 수 있습니다.

- Python
- C/C++ 컴파일러
- CMake
- OpenCV
- 시스템 라이브러리
- 하드웨어 드라이버
- Gazebo 및 ROS 패키지

따라서 Ubuntu의 최신 버전을 무조건 사용하는 것보다 개발 대상 로봇이 공식적으로 지원하는 Ubuntu 및 ROS 버전을 먼저 확인해야 합니다.

---

## 3. 터미널 및 단축키

### 3.1 터미널(Terminal)이란?

마우스로 프로그램을 실행하는 GUI와 달리, 터미널에서는 명령어를 입력하여 파일을 관리하고 프로그램을 설치하거나 실행할 수 있습니다.

터미널은 사용자의 입력을 Shell에 전달합니다. Bash는 Ubuntu에서 일반적으로 사용되는 Shell입니다.

```mermaid
flowchart TD
    A[사용자] --> B[Terminal]
    B --> C["Shell / Bash"]
    C --> D[운영체제]
    D --> E[하드웨어]
```

### 3.2 터미널 열기

- Ubuntu에서 `Ctrl + Alt + T`를 누릅니다.
- 또는 애플리케이션 메뉴에서 Terminal을 검색해 실행합니다.

### 3.3 터미널 화면 이해

터미널 프롬프트 예시:

```text
student@ubuntu:~$ ls
```

| 표시 | 의미 |
| --- | --- |
| student | 현재 로그인한 사용자 이름 |
| ubuntu | 컴퓨터 이름(Hostname) |
| ~ | 사용자의 홈 디렉터리 |
| $ | 일반 사용자의 명령 입력 위치 |
| ls | 사용자가 입력한 명령어 |

> 실습 명령어를 복사할 때는 프롬프트(`student@ubuntu:~$`)를 입력하지 않습니다. 코드 블록에 있는 명령어만 입력합니다.

### 3.4 필수 단축키

Ubuntu의 일반적인 GNOME Terminal을 기준으로 합니다.

| 단축키 | 기능 |
| --- | --- |
| Ctrl + Alt + T | 터미널 열기 |
| Ctrl + Shift + C | 선택한 텍스트 복사 |
| Ctrl + Shift + V | 클립보드 내용 붙여넣기 |
| Ctrl + C | 실행 중인 명령어 중단 요청 |
| Tab | 명령어 또는 파일 이름 자동 완성 |
| ↑ / ↓ | 이전 또는 다음 명령어 불러오기 |
| Ctrl + L | 터미널 화면 정리 |

---

## 4. 필수 Linux 명령어 및 실습

### 4.1 디렉터리 이동 및 확인

| 명령어 | 설명 |
| --- | --- |
| `pwd` | 현재 디렉터리 경로 확인 |
| `ls` | 파일 및 폴더 목록 확인 |
| `ls -l` | 파일 상세 정보 확인 |
| `ls -a` | 숨김 파일을 포함하여 확인 |
| `ls -lh` | 읽기 쉬운 단위로 파일 크기 표시 |
| `cd 폴더명` | 해당 폴더로 이동 |
| `cd ..` | 상위 폴더로 이동 |
| `cd ~` | 홈 디렉터리로 이동 |
| `cd -` | 직전에 있었던 디렉터리로 이동 |

Linux에서는 파일 및 디렉터리 이름의 대소문자를 구분합니다. `Robot`과 `robot`은 서로 다른 이름입니다.

**실습 1 — 현재 위치와 파일 확인**

```bash
pwd
ls
ls -l
ls -a
ls -lh
```

홈 디렉터리로 이동한 후 현재 위치를 확인합니다.

```bash
cd ~
pwd
```

예상 결과(사용자 이름에 따라 달라짐):

```text
/home/student
```

경로의 종류:

| 구분 | 예시 | 의미 |
| --- | --- | --- |
| 절대 경로 | `/home/student/robot_test` | 루트(/)부터 시작하는 전체 경로 |
| 상대 경로 | `robot_test` | 현재 디렉터리를 기준으로 한 경로 |
| 홈 경로 | `~/robot_test` | 현재 사용자의 홈 디렉터리를 기준으로 한 경로 |

### 4.2 파일 및 폴더 관리

| 명령어 | 설명 |
| --- | --- |
| `mkdir 폴더명` | 폴더 생성 |
| `mkdir -p 경로` | 필요한 상위 폴더까지 생성 |
| `touch 파일명` | 빈 파일 생성 또는 파일 시간 정보 갱신 |
| `cp 원본 대상` | 파일 복사 |
| `cp -r 원본 대상` | 폴더 및 내부 파일 복사 |
| `mv 원본 대상` | 파일 이동 또는 이름 변경 |
| `rm 파일명` | 파일 삭제 |
| `rmdir 폴더명` | 빈 폴더 삭제 |
| `rm -r 폴더명` | 폴더 및 내부 파일 삭제 |

> [!WARNING]
> 터미널에서 `rm`으로 삭제한 파일은 일반적으로 휴지통으로 이동하지 않습니다. 특히 `rm -r`은 하위 파일까지 삭제할 수 있으므로 경로를 정확히 확인합니다. 실습 폴더 이외의 파일은 삭제하지 않습니다.

**실습 2 — 파일과 폴더 만들기**

```bash
cd ~
mkdir -p robot_test
cd robot_test
touch test.txt
ls
cp -i test.txt copy.txt
mv -i copy.txt robot.txt
ls -l
```

이 실습을 처음 진행한 경우 생성된 파일:

```text
robot_test/
├── robot.txt
└── test.txt
```

`cp -i`, `mv -i`는 대상 파일이 이미 존재하면 덮어쓰기 전에 확인합니다.

**실습 3 — 빈 폴더 생성 및 삭제**

```bash
cd ~/robot_test
mkdir empty_folder
rmdir empty_folder
ls
```

### 4.3 파일 내용 확인 및 편집

| 명령어 | 설명 |
| --- | --- |
| `cat 파일명` | 파일 내용 출력 |
| `less 파일명` | 긴 파일 내용을 페이지 단위로 확인 |
| `head 파일명` | 파일 앞부분 확인 |
| `tail 파일명` | 파일 뒷부분 확인 |
| `nano 파일명` | 터미널 기반 텍스트 편집기 |
| `grep 검색어 파일명` | 특정 문자열 검색 |
| `find 경로 -name 이름` | 파일 및 디렉터리 검색 |

**실습 4 — nano로 파일 편집**

```bash
cd ~/robot_test
nano robot.txt
```

편집기 화면에 다음 내용을 작성합니다.

```text
FuelLogic ROS 2 Education
Hello Robot!
```

nano 저장 및 종료:

| 단축키 | 기능 |
| --- | --- |
| Ctrl + O | 현재 파일 저장 |
| Enter | 파일명 확인 |
| Ctrl + X | 편집기 종료 |

저장한 내용을 확인합니다.

```bash
cat robot.txt
```

출력 예상:

```text
FuelLogic ROS 2 Education
Hello Robot!
```

**실습 5 — 파일 내용과 이름 검색**

```bash
head -n 1 robot.txt
tail -n 1 robot.txt
grep "Robot" robot.txt
find ~/robot_test -name "*.txt"
```

긴 텍스트를 열어 볼 수도 있습니다.

```bash
less robot.txt
```

`q`를 누르면 less를 종료합니다.

---

## 5. 시스템 정보 확인

로봇 개발 프로그램이나 하드웨어 드라이버를 설치하기 전에 운영체제 버전과 CPU 아키텍처, 메모리 및 저장장치 정보를 확인합니다.

| 명령어 | 설명 |
| --- | --- |
| `whoami` | 현재 사용자 확인 |
| `hostname` | 컴퓨터 이름 확인 |
| `lsb_release -a` | Ubuntu 버전 확인 |
| `cat /etc/os-release` | 운영체제 상세 정보 확인 |
| `uname -r` | Linux 커널 버전 확인 |
| `uname -m` | CPU 아키텍처 확인 |
| `lscpu` | CPU 상세 정보 확인 |
| `free -h` | 메모리 사용량 확인 |
| `df -h` | 디스크 사용량 확인 |
| `top` | 실행 중인 프로세스 및 CPU/메모리 확인 |

### 5.1 운영체제 및 아키텍처 확인

```bash
whoami
hostname
lsb_release -a
uname -m
```

CPU 아키텍처 출력 예시:

| 출력 결과 | 일반적인 패키지 아키텍처 이름 | 활용 예시 |
| --- | --- | --- |
| x86_64 | amd64 | Intel/AMD 기반 일반 노트북 및 데스크톱 |
| aarch64 | arm64 | 64비트 Raspberry Pi, NVIDIA Jetson |

동일한 Ubuntu 버전이라도 CPU 아키텍처가 다르면 설치해야 할 바이너리 패키지가 달라질 수 있습니다.

### 5.2 시스템 자원 확인

```bash
cat /etc/os-release
uname -r
lscpu
free -h
df -h
```

실시간으로 CPU 및 메모리 사용량을 확인합니다.

```bash
top
```

`q`를 눌러 종료합니다.

---

## 6. 프로그램 설치 및 패키지 관리

### 6.1 APT란?

APT(Advanced Package Tool)는 Ubuntu에서 프로그램의 설치, 업데이트, 제거 및 의존성 관리를 수행하는 도구입니다.

| 명령어 | 설명 |
| --- | --- |
| `sudo apt update` | 설치 가능한 패키지 목록 갱신 |
| `sudo apt upgrade` | 설치된 패키지 업데이트 |
| `sudo apt install 패키지명` | 프로그램 및 의존성 설치 |
| `sudo apt remove 패키지명` | 설치된 패키지 제거 |
| `apt search 검색어` | 설치 가능한 패키지 검색 |
| `apt list --installed` | 설치된 패키지 확인 |

`sudo`는 권한이 허용된 사용자가 관리자 권한으로 명령어를 실행하도록 합니다. 비밀번호를 입력하는 동안 화면에 문자가 나타나지 않는 것은 정상입니다.

### 6.2 tree 프로그램 설치 실습

tree는 폴더 및 파일 구조를 계층적으로 표시하는 프로그램입니다.

```bash
sudo apt update
sudo apt install tree
```

앞서 만든 폴더를 확인합니다.

```bash
tree ~/robot_test
```

예상 결과:

```text
robot_test
├── robot.txt
└── test.txt
```

### 6.3 apt update와 apt upgrade의 차이

| 명령어 | 실제 동작 |
| --- | --- |
| apt update | 저장소에 있는 최신 패키지 목록을 내려받음 |
| apt upgrade | 설치된 패키지를 실제 최신 버전으로 변경 |

> 로봇 개발 환경에서 이미 검증된 드라이버, 커널 및 라이브러리 버전이 변경될 수 있으므로 전체 업그레이드 전에는 호환성을 확인합니다. 이번 실습에서는 프로그램 설치를 위한 `apt update`만 필요하며, 전체 `apt upgrade`를 수행할 필요는 없습니다.

---

## 7. 환경변수 및 환경 설정

### 7.1 환경변수(Environment Variable)란?

프로그램이 실행될 때 참조할 수 있는 설정값입니다. 사용자 정보, 프로그램 검색 경로 및 ROS 2 통신 설정 등을 환경변수로 관리할 수 있습니다.

```bash
echo "$HOME"
echo "$USER"
echo "$PATH"
```

| 환경변수 | 설명 |
| --- | --- |
| HOME | 사용자 홈 디렉터리 |
| USER | 현재 사용자 이름 |
| PATH | 실행 프로그램을 검색하는 경로 목록 |
| ROS_DISTRO | 활성화된 ROS 배포판 이름 |
| ROS_DOMAIN_ID | ROS 2 통신 도메인 식별자 |
| TURTLEBOT3_MODEL | TurtleBot3 모델 설정 |

> ROS 관련 환경변수는 ROS 설치 또는 설정 이전에는 비어 있을 수 있습니다. 이는 오류가 아닙니다.

### 7.2 export 명령어

`export`는 현재 Shell 및 그 Shell에서 실행하는 자식 프로그램에 환경변수를 전달합니다.

다음은 ROS 2에서 사용할 환경변수의 설정 방법을 미리 실습하는 예시입니다. ROS 2가 설치되어 있지 않아도 실행할 수 있습니다.

```bash
export ROS_DOMAIN_ID=30
export TURTLEBOT3_MODEL=waffle
```

설정된 값을 확인합니다.

```bash
echo "$ROS_DOMAIN_ID"
echo "$TURTLEBOT3_MODEL"
```

출력 결과:

```text
30
waffle
```

새 터미널에서 같은 값을 확인하면 자동 설정되어 있지 않은 경우 이전 터미널의 설정이 적용되지 않을 수 있습니다.

> ROS_DOMAIN_ID는 실제 ROS 2 네트워크 실습에서 통신할 장비들끼리 맞춰야 합니다. TURTLEBOT3_MODEL은 실제 사용하는 로봇 모델에 맞춥니다.

### 7.3 source 명령어

`source`는 스크립트 내부의 명령을 현재 Shell에서 실행하여 환경 설정을 적용합니다.

다음 예시는 ROS를 설치한 뒤 사용할 명령어입니다. **현재 ROS 2가 설치되어 있지 않다면 실행하지 않고 다음 챕터에서 진행합니다.**

```bash
source /opt/ros/humble/setup.bash
echo "$ROS_DISTRO"
```

ROS 2 Humble 설치 및 환경 적용 후 예상 결과:

```text
humble
```

### 7.4 .bashrc란?

`.bashrc`는 일반적인 대화형 Bash 터미널이 시작될 때 자동으로 읽는 사용자 환경 설정 파일입니다.

```bash
nano ~/.bashrc
```

환경변수와 source 명령어를 이 파일에 등록하면 터미널을 열 때마다 수동으로 입력할 필요가 없습니다. 다만 이번 챕터에서는 파일의 역할을 이해하고 ROS 2 전용 설정은 [04_ROS_Install](../04_ROS_Install/README.md)에서 진행합니다.

환경 설정 파일을 수정한 경우 현재 터미널에 적용하는 방법:

```bash
source ~/.bashrc
```

> ROS 2 설치가 완료되었는데 명령어를 찾지 못하는 경우, 터미널에 ROS 2 환경이 적용되었는지 먼저 확인합니다.

---

## 8. 네트워크와 SSH 원격 접속

실제 로봇 내부에는 Raspberry Pi 또는 NVIDIA Jetson과 같은 소형 컴퓨터가 탑재될 수 있습니다. 개발자는 별도의 모니터를 연결하지 않고도 노트북에서 네트워크를 통해 원격으로 프로그램을 실행할 수 있습니다.

### 8.1 Remote PC와 Robot SBC

```mermaid
flowchart LR
    A["Remote PC<br/>Ubuntu Desktop<br/>192.168.0.10"] <--> B["Wi-Fi / Local Network"]
    B <--> C["Robot SBC<br/>Ubuntu Server<br/>192.168.0.20"]
```

| 장치 | 역할 |
| --- | --- |
| Remote PC | 개발, 명령 입력, RViz2 시각화, 알고리즘 실행 |
| Robot SBC | 센서 데이터 수집, 모터 제어, 로봇 프로그램 실행 |
| Wi-Fi / LAN | 두 장치 사이의 데이터 통신 |
| SSH | 원격 컴퓨터의 터미널에 안전하게 접속하는 프로토콜 |

위 IP 주소는 설명용 예시입니다. 각 장비의 실제 주소는 연결된 네트워크에서 확인합니다.

### 8.2 노트북 IP 주소 확인

```bash
ip -br addr
hostname -I
```

네트워크에 연결되어 있으면 해당 인터페이스의 IP 주소가 표시됩니다.

실제 Raspberry Pi Ubuntu 설치, SSH 접속 및 VS Code 원격 제어 실습은 다음 챕터에서 진행합니다.

---

## 9. 하드웨어 연결 상태 확인

로봇에 연결한 모터 통신 보드, LiDAR, 카메라 등 하드웨어가 운영체제에서 정상적으로 인식되는지 먼저 확인해야 합니다.

| 명령어 | 설명 |
| --- | --- |
| `lsusb` | USB 연결 장치 확인 |
| `lspci` | PCI/PCIe 연결 장치 확인 |
| `ls /dev` | 시스템 장치 파일 확인 |
| `ls /dev/ttyUSB*` | USB 시리얼 장치 확인 |
| `ls /dev/ttyACM*` | ACM 방식의 시리얼 장치 확인 |
| `ls /dev/video*` | 비디오 장치 확인 |
| `sudo dmesg -w` | 커널 메시지 및 하드웨어 연결 상태 실시간 확인 |

### 9.1 USB 장치 인식 실습

실습용 USB 통신 장치 또는 USB 카메라를 준비합니다. 구동 중인 로봇의 케이블을 분리하지 말고, 모터 구동이 중지된 안전한 상태에서 진행합니다.

**STEP 1. 연결 전 장치 목록 확인**

```bash
lsusb
```

**STEP 2. USB 장치 연결**

실습용 USB 장치를 노트북에 연결합니다.

**STEP 3. 연결 후 다시 확인**

```bash
lsusb
```

연결 전과 비교하여 새 장치가 나타났는지 확인합니다.

**STEP 4. 장치 파일 확인**

```bash
ls /dev/ttyUSB*
ls /dev/ttyACM*
ls /dev/video*
```

장치가 연결되지 않았거나 해당 방식의 장치가 아닌 경우 `No such file or directory` 메시지가 나타날 수 있습니다. 실제 장치 파일 이름과 번호는 환경에 따라 다릅니다.

예시:

```text
/dev/ttyUSB0
/dev/ttyACM0
/dev/video0
```

### 9.2 커널 메시지 확인

```bash
sudo dmesg -w
```

실습용 USB 장치를 새로 연결할 때 발생하는 로그를 확인한 후 `Ctrl + C`로 종료합니다.

> 모든 USB 장치가 `ttyUSB`, `ttyACM` 또는 `video` 장치 파일을 생성하는 것은 아닙니다. 운영체제 및 장치 드라이버가 사용하는 인터페이스에 따라 달라집니다.

---

## 10. 종합 실습

### 실습 목표: ROS 2 Workspace 기본 구조 만들기

앞에서 학습한 Linux 명령어를 활용하여 이후 ROS 2 개발에 사용할 기본 작업 폴더를 생성하고, Python 프로그램을 작성하여 실행합니다.

> 이번에는 Workspace의 폴더 구조만 준비합니다. ROS 2 패키지 생성과 빌드는 이후 챕터에서 진행합니다.

### STEP 1. 작업 폴더 생성

```bash
cd ~
mkdir -p ros2_ws/src
```

### STEP 2. 작업 폴더 이동 및 확인

```bash
cd ~/ros2_ws
pwd
ls
```

### STEP 3. 실습 파일 생성

```bash
cd ~/ros2_ws/src
mkdir -p linux_practice
cd linux_practice
nano hello.py
```

### STEP 4. Python 코드 작성

nano 편집기 화면에 다음 코드를 입력합니다.

```python
print("Hello FuelLogic!")
print("Welcome to ROS 2 Education.")
```

저장 및 종료:

- `Ctrl + O`: 저장
- `Enter`: 파일명 확인
- `Ctrl + X`: 종료

### STEP 5. 프로그램 실행

Python 버전을 먼저 확인합니다.

```bash
python3 --version
```

프로그램을 실행합니다.

```bash
python3 hello.py
```

예상 출력:

```text
Hello FuelLogic!
Welcome to ROS 2 Education.
```

### STEP 6. 작업환경 확인

```bash
cd ~/ros2_ws
tree
```

예상 폴더 구조(새로 만든 Workspace 기준):

```text
ros2_ws/
└── src/
    └── linux_practice/
        └── hello.py
```

`linux_practice`는 Linux 및 Python 기초 실습용 디렉터리이며 아직 ROS 2 패키지가 아닙니다.

---

## 실습 완료 체크리스트

- [ ] OS, Linux 및 Ubuntu의 관계를 이해했다.
- [ ] Ubuntu Desktop과 Server의 차이를 이해했다.
- [ ] Ubuntu 22.04 LTS와 ROS 2 Humble의 호환성을 이해했다.
- [ ] 터미널을 열고 명령어 복사 및 붙여넣기를 할 수 있다.
- [ ] 파일 생성, 복사, 이름 변경 및 디렉터리 이동을 할 수 있다.
- [ ] nano로 파일을 작성하고 저장할 수 있다.
- [ ] CPU, 메모리, 디스크 및 Ubuntu 버전을 확인할 수 있다.
- [ ] APT를 사용하여 tree를 설치할 수 있다.
- [ ] 환경변수, export, source, .bashrc의 역할을 이해했다.
- [ ] Remote PC와 Robot SBC의 원격 통신 구조를 이해했다.
- [ ] USB 하드웨어 연결 상태를 확인할 수 있다.
- [ ] 기본 Workspace 구조를 만들고 Python 코드를 실행했다.

## 다음 실습

[04_ROS_Install — ROS 2 Humble 설치 및 기초 실습](../04_ROS_Install/README.md)

이번 챕터에서 익힌 Linux 명령어를 바탕으로 ROS 2 설치, 노드 간 통신, Turtlesim 및 rqt 실습을 진행합니다.

## 참고 자료

- [Ubuntu 릴리스 목록](https://ubuntu.com/project/docs/release-team/list-of-releases/)
- [Ubuntu 출시 주기 및 지원 기간](https://ubuntu.com/about/release-cycle)
- [ROS 2 배포판 목록](https://docs.ros.org/en/rolling/Releases.html)
- [ROS 2 공식 플랫폼 지원 정책 — REP-2000](https://www.ros.org/reps/rep-2000.html)
- [ROS 1 공식 지원 종료 안내](https://index.ros.org/r/ros/)
