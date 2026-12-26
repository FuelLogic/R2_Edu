# Raspberry Pi installation guide

# Raspberry Pi 설치 및 환경 구성

본 문서는 TurtleBot3에 사용되는 Raspberry Pi 4의
운영체제 설치, ROS 2 설치 및 로봇 구동 환경 구성
과정을 안내합니다.

## 시스템 구성

| 장치 | 운영체제 | 역할 |
| --- | --- | --- |
| Remote PC | Ubuntu Desktop 22.04 | OS 이미지 기록 및 원격 제어 |
| Raspberry Pi 4 | Ubuntu Server 22.04 | ROS 2 노드 실행 및 로봇 제어 |

## 설치 순서

### 1. Ubuntu Server 설치 (Remote PC)

Remote PC에 microSD 카드를 연결하고 Raspberry Pi
Imager를 사용하여 Ubuntu Server를 기록합니다.

기록이 완료되면 microSD 카드를 Raspberry Pi에
장착하고 전원을 켜서 부팅합니다.

- [Ubuntu Server 설치 가이드](./01_OS_Install/README.md)

### 2. ROS 2 Humble 설치 (Raspberry Pi)

Remote PC에서 SSH를 통해 Raspberry Pi에 접속한 후
ROS 2 Humble 및 필요한 패키지를 설치합니다.

### 3. TurtleBot3 구동 환경 설정 (Raspberry Pi)

TurtleBot3 관련 패키지 설치 및 빌드, OpenCR 설정,
환경 변수 설정과 로봇 구동 테스트를 진행합니다.

> [!IMPORTANT]
> 각 단계에서 명령어를 실행해야 하는 장치가
> Remote PC인지 Raspberry Pi인지 반드시 확인합니다.