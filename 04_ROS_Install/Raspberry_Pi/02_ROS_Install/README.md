# Raspberry Pi SSH 접속 및 ROS 2 설치 준비

Raspberry Pi 4에 Ubuntu Server를 기록한 microSD 카드를 장착한 후, 노트북(Remote PC)에서 SSH(Secure Shell)를 사용하여 Raspberry Pi의 터미널에 원격으로 접속하는 과정입니다.

Ubuntu 터미널과 VS Code Remote-SSH를 활용하여 Raspberry Pi의 연결 상태를 확인하고, 이후 ROS 2 패키지를 설치할 수 있는 환경을 준비합니다.

## 실습 환경

| 항목 | 내용 |
| --- | --- |
| Remote PC | Ubuntu Desktop 22.04 LTS |
| Raspberry Pi | Raspberry Pi 4, Ubuntu Server 22.04 LTS (arm64) |
| Raspberry Pi 호스트 이름 | `gnet009` (예시) |
| Raspberry Pi 사용자 이름 | `gnetbot009` (예시) |
| SSH 인증 | OS 설치 시 설정한 사용자 비밀번호 |
| 예상 소요 시간 | 약 20분 (초기 부팅 및 네트워크 환경에 따라 달라짐) |

> [!IMPORTANT]
> 명령어를 실행할 장치가 **Remote PC**인지, SSH로 접속한 **Raspberry Pi**인지 반드시 확인합니다. SSH 접속 후에는 Remote PC에 있는 터미널 창을 사용하더라도 입력하는 명령어가 Raspberry Pi에서 실행됩니다.

## 1. Raspberry Pi 부팅 및 네트워크 확인

### 1-1. microSD 카드 장착 및 부팅

1. Ubuntu Server 설치가 완료된 microSD 카드를 Remote PC에서 안전하게 분리합니다.
2. TurtleBot3의 전원이 꺼진 상태에서 Raspberry Pi 4에 microSD 카드를 장착합니다.
3. TurtleBot3의 전원을 켜고 Raspberry Pi가 부팅될 때까지 기다립니다.
4. Raspberry Pi가 OS 설치 시 설정한 Wi-Fi 또는 유선 LAN에 연결될 때까지 기다립니다.

최초 부팅에는 초기 사용자 계정 생성 및 네트워크 설정 등이 필요하므로 약 5~10분 정도 기다린 뒤 접속을 시도합니다. 실제 초기화 시간은 시스템 상태에 따라 달라질 수 있습니다.

OS 설치 과정은 [01_OS_Install](../01_OS_Install/README.md)을 참고합니다.

### 1-2. Remote PC의 네트워크 확인

**[Remote PC]**

Remote PC와 Raspberry Pi는 서로 통신할 수 있는 네트워크에 연결되어야 합니다. 일반적인 실습 환경에서는 두 장치를 같은 공유기의 Wi-Fi에 연결합니다.

> [!NOTE]
> 같은 Wi-Fi에 연결되어 있어도 학교나 공용 네트워크에서는 장치 간 통신이 차단될 수 있습니다. 연결되지 않는다면 실습용 공유기 또는 관리자가 허용한 네트워크를 사용합니다.

Remote PC에서 `Ctrl + Alt + T`를 눌러 Ubuntu 터미널을 실행합니다.

네트워크 인터페이스와 IP 주소를 확인합니다.

```bash
ip -br addr
```

기본 네트워크 경로를 확인합니다.

```bash
ip route
```

## 2. SSH 클라이언트 및 네트워크 도구 설치

**[Remote PC에서 실행]**

### 2-1. 패키지 목록 갱신

```bash
sudo apt update
```

### 2-2. OpenSSH 클라이언트 설치

SSH 명령어로 다른 장치의 터미널에 접속할 수 있도록 OpenSSH 클라이언트를 설치합니다.

```bash
sudo apt install openssh-client -y
```

### 2-3. SSH 설치 확인

```bash
ssh -V
```

OpenSSH 버전 정보가 출력되면 SSH 클라이언트를 사용할 수 있는 상태입니다.

### 2-4. 호스트 이름 검색 도구 설치 (선택)

IP 주소 대신 `gnet009.local`과 같은 호스트 이름으로 접속하기 위해 mDNS(Multicast DNS) 관련 패키지를 설치합니다.

```bash
sudo apt install avahi-daemon avahi-utils libnss-mdns -y
```

Avahi 서비스가 동작하는지 확인합니다.

```bash
systemctl is-active avahi-daemon
```

> [!NOTE]
> `.local` 호스트 이름을 사용하려면 Raspberry Pi에서도 mDNS 이름을 네트워크에 알려야 합니다. Remote PC에 위 패키지를 설치하는 것만으로 항상 검색이 가능해지는 것은 아닙니다. 호스트 이름이 검색되지 않으면 먼저 IP 주소로 SSH 접속하고, 6단계의 해결 방법을 참고합니다.

### 2-5. 네트워크 검색 및 진단 도구 설치 (권장)

```bash
sudo apt install arp-scan net-tools iputils-ping -y
```

| 패키지 | 용도 |
| --- | --- |
| `arp-scan` | 직접 연결된 로컬 네트워크의 IPv4 장치 검색 |
| `net-tools` | `ifconfig` 등 기존 네트워크 관리 도구 |
| `iputils-ping` | `ping`을 통한 네트워크 연결 진단 |

## 3. Raspberry Pi 연결 상태 확인

**[Remote PC에서 실행]**

### 3-1. 호스트 이름 검색

```bash
getent hosts gnet009.local
```

호스트 이름과 주소가 출력되면 이름 해석이 이루어진 것입니다.

> 위 명령어의 `gnet009`는 OS 설치 시 지정한 Raspberry Pi의 호스트 이름으로 변경합니다.

### 3-2. 네트워크 연결 테스트

```bash
ping -c 4 gnet009.local
```

응답이 수신되면 네트워크 통신을 확인한 것입니다. 단, `ping` 응답이 없더라도 ICMP가 차단된 환경에서는 SSH 접속이 가능할 수 있으므로 SSH 접속 자체도 시도합니다.

### 3-3. 호스트 이름이 검색되지 않는 경우

공유기 관리 화면의 연결 장치 목록에서 Raspberry Pi의 IP 주소를 확인합니다. 허가된 실습용 네트워크에서는 다음 명령어를 사용하여 직접 연결된 네트워크의 장치를 검색할 수도 있습니다.

```bash
sudo arp-scan --localnet
```

검색 결과는 IP 주소와 MAC 주소 등을 표시합니다. Raspberry Pi를 확실히 구분할 수 없다면 공유기 목록을 확인하거나 Raspberry Pi에 모니터 및 키보드를 임시로 연결합니다. 직접 로그인 후 다음 명령어로 IP 주소를 확인합니다.

**[Raspberry Pi에 직접 연결한 터미널에서 실행]**

```bash
hostname -I
```

## 4. SSH로 Raspberry Pi 접속

**[Remote PC에서 실행]**

### 4-1. 호스트 이름을 이용한 SSH 접속

SSH 명령어는 `ssh 사용자이름@호스트이름` 형식으로 사용합니다.

```bash
ssh gnetbot009@gnet009.local
```

| 항목 | 설명 |
| --- | --- |
| `ssh` | 원격 터미널 접속 명령어 |
| `gnetbot009` | Raspberry Pi의 사용자 계정 |
| `gnet009.local` | Raspberry Pi의 mDNS 호스트 이름 |

다른 장치를 사용하는 경우 OS 설치 당시 입력한 사용자 이름과 호스트 이름으로 변경합니다.

### 4-2. IP 주소를 이용한 SSH 접속 (대체 방법)

`.local` 주소로 접속되지 않는 경우 Raspberry Pi의 IP 주소를 사용합니다.

```bash
ssh gnetbot009@192.168.0.100
```

> [!NOTE]
> `192.168.0.100`은 설명을 위한 예시입니다. 실제 Raspberry Pi의 IP 주소로 변경한 뒤 실행합니다.

호스트 이름과 IP 주소를 이용한 접속 방법 중 하나만 성공하면 다음 단계로 진행할 수 있습니다.

### 4-3. 최초 접속 시 호스트 키 확인

처음 접속하는 장치에는 서버의 호스트 키를 신뢰할 것인지 확인하는 메시지가 나타날 수 있습니다.

<p align="center">
  <img src="images/01_ssh_host_verification.png" alt="SSH 최초 접속 시 서버 호스트 키 확인" width="750" />
</p>

접속 대상이 올바른 Raspberry Pi인지 확인합니다. 필요한 경우 Raspberry Pi의 직접 연결된 터미널에서 아래 명령어로 ED25519 호스트 키 지문을 확인하고 SSH에 표시된 지문과 비교합니다.

**[Raspberry Pi에 직접 연결한 터미널에서 확인할 때만 실행]**

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

대상이 확인되면 SSH의 확인 메시지에서 `yes`를 입력하고 Enter를 누릅니다.

이후 OS 설치 당시 등록한 Raspberry Pi의 사용자 비밀번호를 입력합니다. 비밀번호 입력 중 화면에 글자나 별표가 나타나지 않는 것은 정상입니다.

> [!CAUTION]
> 이미 접속한 장치에서 호스트 키 변경 경고가 발생하면 무조건 무시하지 않습니다. 장치가 교체되었는지, SD 카드를 다시 기록했는지 확인하고 현재 호스트 키를 검증합니다.

### 4-4. SSH 접속 결과 확인

접속이 성공하면 Raspberry Pi의 시스템 정보와 사용자 프롬프트가 표시됩니다.

<p align="center">
  <img src="images/02_ssh_connected.png" alt="Ubuntu Server SSH 접속 성공 및 Raspberry Pi 터미널 표시" width="750" />
</p>

출력 예시:

```text
gnetbot009@gnet009:~$
```

**이제 현재 터미널에서 입력하는 명령어는 Remote PC가 아닌 Raspberry Pi에서 실행됩니다.**

### 4-5. Raspberry Pi 시스템 및 연결 상태 확인

**[SSH로 연결된 Raspberry Pi 터미널에서 실행]**

사용자 계정을 확인합니다.

```bash
whoami
```

호스트 이름을 확인합니다.

```bash
hostname
```

Raspberry Pi에 할당된 IP 주소를 확인합니다.

```bash
hostname -I
```

네트워크 인터페이스 및 연결 상태를 확인합니다.

```bash
ip -br addr
```

Ubuntu 운영체제 버전을 확인합니다.

```bash
lsb_release -a
```

CPU 아키텍처를 확인합니다.

```bash
dpkg --print-architecture
```

Ubuntu 버전이 22.04 LTS이고 아키텍처가 `arm64`인지 확인합니다.

#### ifconfig 명령어 사용 (선택)

기존 네트워크 관리 명령어인 `ifconfig`를 사용하려면 Raspberry Pi에서도 `net-tools`를 설치합니다.

```bash
sudo apt update
```

```bash
sudo apt install net-tools
```

```bash
ifconfig
```

Wi-Fi 연결은 일반적으로 `wlan0`, 유선 연결은 `eth0` 등의 인터페이스에서 확인합니다. 실제 이름은 시스템 설정에 따라 다를 수 있습니다.

### 4-6. SSH 접속 종료

```bash
exit
```

SSH 접속을 종료하면 현재 터미널은 다시 Remote PC의 로컬 터미널로 돌아옵니다.

## 5. VS Code Remote-SSH 접속 (선택)

Ubuntu의 기본 터미널로 SSH 접속이 정상적으로 이루어진 후, VS Code에서도 Raspberry Pi에 연결할 수 있습니다.

Remote-SSH를 사용하면 Remote PC에서 Raspberry Pi의 폴더를 열고, 코드를 수정하거나 원격 터미널을 사용할 수 있습니다.

### 5-1. Remote - SSH 확장 프로그램 설치

**[Remote PC]**

1. VS Code를 실행합니다.
2. `Ctrl + Shift + X`를 눌러 Extensions 메뉴를 엽니다.
3. `Remote - SSH`를 검색합니다.
4. Microsoft에서 제공하는 확장 프로그램을 설치합니다.

- [Remote - SSH 확장 프로그램](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh)

### 5-2. SSH 연결 명령 실행

`Ctrl + Shift + P`를 입력하여 Command Palette를 실행합니다.

**Remote-SSH: Connect to Host...** 를 선택합니다.

<p align="center">
  <img src="images/03_vscode_connect_to_host.png" alt="VS Code Command Palette에서 Remote-SSH Connect to Host 선택" width="750" />
</p>

### 5-3. 새로운 SSH 호스트 등록

기존에 연결 정보가 등록되어 있지 않은 경우 **Add New SSH Host...** 를 선택합니다.

<p align="center">
  <img src="images/04_vscode_add_new_host.png" alt="VS Code Add New SSH Host 선택" width="750" />
</p>

앞서 Ubuntu 터미널에서 성공한 SSH 명령어를 입력합니다.

```bash
ssh gnetbot009@gnet009.local
```

IP 주소로만 접속이 가능한 경우 실제 IP 주소를 사용한 SSH 명령어를 입력합니다.

<p align="center">
  <img src="images/05_vscode_enter_ssh_command.png" alt="VS Code에서 SSH 접속 명령어 입력" width="750" />
</p>

저장할 SSH 설정 파일을 선택하라는 메시지가 나타나면 일반적으로 Remote PC의 사용자 설정 파일인 `~/.ssh/config`를 선택합니다.

### 5-4. Raspberry Pi에 연결

1. 다시 `Ctrl + Shift + P`를 눌러 **Remote-SSH: Connect to Host...** 를 선택합니다.
2. 등록한 호스트를 선택합니다.
3. 운영체제를 선택하라는 메시지가 나타나면 **Linux**를 선택합니다.
4. 호스트 키 확인이 필요하다면 대상 장치를 검증하고, 비밀번호 인증을 진행합니다.
5. VS Code Server 설치 및 연결이 완료될 때까지 기다립니다.

VS Code 왼쪽 하단에 `SSH: gnet009.local`이 표시되면 원격 접속이 이루어진 것입니다.

<p align="center">
  <img src="images/06_vscode_ssh_connected.png" alt="VS Code 상태 표시줄의 SSH 원격 연결 표시" width="750" />
</p>

### 5-5. Raspberry Pi 원격 폴더 열기

VS Code 상단 메뉴에서 **File → Open Folder...** 를 선택합니다.

예를 들어 Raspberry Pi의 사용자 홈 폴더 경로인 `/home/gnetbot009`를 열 수 있습니다. 사용자 이름이 다른 경우 해당 경로도 수정합니다.

> [!NOTE]
> 원격 SSH 창에서 열린 폴더는 Remote PC의 폴더가 아닌 Raspberry Pi의 파일 시스템입니다.

### 5-6. VS Code 원격 터미널 실행

VS Code 상단 메뉴에서 **Terminal → New Terminal**을 선택하여 터미널을 엽니다.

**[VS Code에서 열린 Raspberry Pi 원격 터미널에서 실행]**

```bash
hostname
```

`gnet009`와 같이 Raspberry Pi에 설정한 호스트 이름이 표시되면 원격 터미널을 올바르게 연 것입니다.

```bash
whoami
```

설정한 Raspberry Pi 사용자 이름이 표시되는지도 확인합니다.

이후 ROS 2 설치 및 패키지 개발은 이 원격 터미널에서 진행할 수 있습니다.

## 6. 접속 문제 해결

| 문제 | 확인 사항 |
| --- | --- |
| `Could not resolve hostname` | 호스트 이름 오타, mDNS 설정 및 네트워크 확인. IP 주소로 재접속 |
| `Connection timed out` | Raspberry Pi 전원, 부팅, Wi-Fi 연결, 주소 및 네트워크 차단 여부 확인 |
| `Connection refused` | SSH 서버 실행 상태 확인 |
| `Permission denied` | Raspberry Pi 사용자 이름, 비밀번호 및 인증 방식 확인 |
| 호스트 키 변경 경고 | SD 카드 재설치 또는 장치 교체 여부 확인 및 실제 호스트 키 검증 |

### 6-1. Raspberry Pi에서 SSH 활성화 상태 확인

Raspberry Pi Imager에서 SSH를 활성화하지 않았거나 SSH가 실행 중인지 확인할 수 없는 경우, Raspberry Pi에 모니터와 키보드를 연결하여 직접 로그인합니다.

**[Raspberry Pi에서 직접 실행]**

```bash
systemctl is-active ssh
```

SSH 서버가 설치되지 않은 경우에만 설치합니다.

```bash
sudo apt update
```

```bash
sudo apt install openssh-server -y
```

SSH 서버가 설치되어 있지만 비활성 상태일 경우 서비스를 활성화합니다.

```bash
sudo systemctl enable --now ssh
```

### 6-2. IP 주소 접속은 되지만 .local 접속이 안 되는 경우

먼저 IP 주소로 SSH 접속한 뒤 Raspberry Pi 측 mDNS 서비스를 설치합니다.

**[Raspberry Pi 터미널에서 실행]**

```bash
sudo apt update
```

```bash
sudo apt install avahi-daemon -y
```

```bash
sudo systemctl enable --now avahi-daemon
```

이후 Remote PC의 새 로컬 터미널에서 호스트 이름 검색 및 SSH 접속을 다시 시도합니다.

일부 네트워크는 mDNS 멀티캐스트를 차단합니다. 이 경우 IP 주소로 접속하여 실습을 계속할 수 있습니다.

## 7. ROS 2 설치 전 초기 시스템 확인

**[SSH로 접속한 Raspberry Pi 터미널에서 실행]**

최초 부팅 초기화 상태를 확인합니다.

```bash
cloud-init status --wait
```

초기화가 정상적으로 완료되었는지 확인합니다. 오류가 표시되면 원인을 먼저 확인합니다.

설치 패키지 목록을 갱신합니다.

```bash
sudo apt update
```

Ubuntu 업데이트가 필요한 경우 실행합니다.

```bash
sudo apt upgrade
```

> [!NOTE]
> 최초 부팅 직후에는 자동 업데이트가 진행되어 APT가 잠길 수 있습니다. 기존 작업이 완료될 때까지 기다린 뒤 다시 실행합니다. 잠금 파일을 강제로 삭제하거나 자동 보안 업데이트를 일상적으로 비활성화하지 않습니다.

### 자동 업데이트 설정 확인 (참고)

원본 실습 문서에서 언급한 자동 업데이트 설정은 SSH 접속에 필요한 단계가 아닙니다. 설정을 확인하는 용도로만 다음 명령어를 사용합니다.

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

일반적인 Ubuntu 기본 설정 예시:

```conf
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

값이 `1`이면 해당 작업을 매일 실행하고, `0`이면 해당 작업을 비활성화하는 설정입니다.

실습 장비의 설정 변경이 반드시 필요한 경우에만 관리자와 협의하여 nano 편집기를 사용합니다.

```bash
sudo nano /etc/apt/apt.conf.d/20auto-upgrades
```

| 단축키 | 기능 |
| --- | --- |
| Ctrl + O | 파일 저장 |
| Enter | 저장 확인 |
| Ctrl + X | 편집기 종료 |

> [!IMPORTANT]
> 자동 업데이트를 비활성화하면 보안 업데이트가 누락될 수 있습니다. 교육 중 APT 충돌을 피하기 위한 목적으로도 기본적으로 자동 보안 업데이트 설정을 유지하는 것을 권장합니다. 불가피하게 임시 변경한 경우 실습 종료 후 관리자가 원래 설정을 복원하고 업데이트 상태를 확인합니다.

## 8. 접속 완료 확인

- [ ] Raspberry Pi에 microSD 카드 장착 및 부팅
- [ ] Remote PC와 Raspberry Pi 간 네트워크 연결
- [ ] Ubuntu 터미널에서 SSH 접속 성공
- [ ] Raspberry Pi 사용자 이름, 호스트 이름 및 IP 주소 확인
- [ ] VS Code Remote-SSH 접속 및 원격 터미널 실행 (선택)
- [ ] Raspberry Pi의 Ubuntu 22.04 LTS 및 arm64 환경 확인

이제 Raspberry Pi에 ROS 2 Humble 및 TurtleBot3 관련 패키지를 설치할 준비가 완료되었습니다.

## 참고 자료

- [Ubuntu Server 공식 OpenSSH 가이드](https://ubuntu.com/server/docs/service-openssh/)
- [Ubuntu Server on Raspberry Pi](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi)
- [VS Code Remote-SSH 공식 가이드](https://code.visualstudio.com/docs/remote/ssh)
- [Ubuntu 자동 업데이트 설정](https://ubuntu.com/server/docs/how-to/software/automatic-updates/)

---

**FuelLogic | 퓰로직**
