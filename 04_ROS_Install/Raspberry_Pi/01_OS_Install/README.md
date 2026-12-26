# Raspberry Pi 4에 Ubuntu Server 22.04 LTS 설치하기

Ubuntu Desktop PC에서 Raspberry Pi Imager를 사용하여 microSD 카드에 Ubuntu Server를 설치하고, TurtleBot3의 Raspberry Pi 4에 연결하여 부팅하는 과정입니다.

모니터와 키보드를 Raspberry Pi에 직접 연결하지 않고 사용할 수 있도록 Wi-Fi와 SSH 접속 환경을 함께 설정합니다.

## 설치 환경 및 준비물

| 구분 | 내용 |
| --- | --- |
| Remote PC | Ubuntu Desktop (64비트 x86, amd64) |
| SBC | Raspberry Pi 4 |
| 실습 로봇 | TurtleBot3 Waffle |
| SBC 운영체제 | Ubuntu Server 22.04.5 LTS (64-bit, arm64) |
| 설치 프로그램 | Raspberry Pi Imager v2.0.12 |
| 저장 장치 | microSD 카드 및 카드 리더기 |
| 네트워크 | Remote PC와 Raspberry Pi가 통신할 수 있는 네트워크 |
| 예상 소요 시간 | 약 40분 (원본 교육자료 기준, 다운로드 및 저장 장치 속도에 따라 달라짐) |

> [!NOTE]
> ROS 2 Humble 및 TurtleBot3 관련 패키지의 설치와 빌드는 이후 실습에서 별도로 진행합니다. 이 문서는 Raspberry Pi의 운영체제 설치 및 초기 접속을 다룹니다.

## 1. Raspberry Pi Imager 다운로드 및 실행

### 1-1. Raspberry Pi Imager 다운로드

아래 공식 웹사이트에 접속합니다.

- [Raspberry Pi Imager 다운로드](https://www.raspberrypi.com/software/)

Linux용 Imager 중 Remote PC의 아키텍처에 맞는 AppImage 파일을 다운로드합니다. 이 실습에서는 Ubuntu Desktop이 설치된 amd64 PC와 `imager_2.0.12_amd64.AppImage` 파일을 사용합니다.

> [!NOTE]
> 다운로드한 버전이 다르다면 이후 명령어의 파일명을 실제 파일명으로 변경합니다. Imager의 버전에 따라 화면과 메뉴 이름이 일부 다를 수 있습니다.

### 1-2. 다운로드 폴더로 이동

Remote PC에서 `Ctrl + Alt + T`를 눌러 터미널을 실행합니다.

```bash
cd ~/Downloads
```

다운로드한 파일이 있는지 확인합니다.

```bash
ls
```

> 다운로드 폴더 이름이나 저장 위치가 다른 경우 실제 AppImage 파일이 저장된 경로로 이동합니다.

### 1-3. 파일 실행 권한 부여

```bash
chmod +x imager_2.0.12_amd64.AppImage
```

### 1-4. Raspberry Pi Imager 실행

```bash
./imager_2.0.12_amd64.AppImage
```

관리자 인증 창이 나타나는 경우 Ubuntu 계정의 관리자 비밀번호를 입력합니다.

<p align="center">
  <img src="images/01_launch_imager.png" alt="Ubuntu 터미널에서 Raspberry Pi Imager 실행" width="750" />
</p>

## 2. Raspberry Pi 장치 및 운영체제 선택

### 2-1. Device – Raspberry Pi 4 선택

`Raspberry Pi 4`를 선택한 뒤 **NEXT**를 누릅니다.

<p align="center">
  <img src="images/02_select_device.png" alt="Raspberry Pi 4 장치 선택" width="750" />
</p>

### 2-2. OS – Other general-purpose OS 선택

운영체제 목록에서 **Other general-purpose OS**를 선택합니다.

<p align="center">
  <img src="images/03_other_general_purpose_os.png" alt="Other general-purpose OS 메뉴 선택" width="750" />
</p>

### 2-3. Ubuntu 선택

운영체제 목록에서 **Ubuntu**를 선택합니다.

<p align="center">
  <img src="images/04_select_ubuntu.png" alt="Ubuntu 운영체제 메뉴 선택" width="750" />
</p>

### 2-4. Ubuntu Server 22.04.5 LTS (64-bit) 선택

스크롤하여 **Ubuntu Server 22.04.5 LTS (64-bit)**를 선택한 뒤 **NEXT**를 누릅니다.

<p align="center">
  <img src="images/05_select_ubuntu_server.png" alt="Ubuntu Server 22.04.5 LTS 64-bit 선택" width="750" />
</p>

> [!IMPORTANT]
> ROS 2 Humble과의 호환성을 위해 Ubuntu 22.04 LTS(Jammy)를 사용합니다. **Ubuntu Core**, Ubuntu Desktop 또는 다른 Ubuntu 릴리스를 잘못 선택하지 않도록 주의합니다. 목록에 22.04 LTS 이미지가 보이지 않는다면 [Ubuntu 공식 Raspberry Pi 이미지](https://ubuntu.com/download/raspberry-pi)에서 해당 64비트 Server 이미지를 확인한 후 Imager의 **Use Custom**으로 설치할 수 있습니다. 사용자 맞춤 설정 화면의 제공 여부는 선택한 이미지 및 Imager 버전에 따라 달라질 수 있습니다.

## 3. 저장 장치(Storage) 선택

microSD 카드를 카드 리더기에 삽입하고 Remote PC에 연결합니다.

설치 대상 microSD 카드를 용량과 장치 이름으로 확인한 뒤 선택하고 **NEXT**를 누릅니다.

아래 화면의 `Generic Mass-Storage (system-boot, writable)`는 선택 가능한 저장 장치의 예시입니다. 실제 장치 이름과 용량은 사용하는 microSD 카드에 따라 다릅니다.

<p align="center">
  <img src="images/06_select_storage.png" alt="microSD 카드 저장 장치 선택" width="750" />
</p>

> [!CAUTION]
> 선택한 저장 장치의 기존 데이터는 운영체제를 기록하는 과정에서 모두 삭제됩니다. 중요한 파일은 먼저 백업하고, PC의 시스템 디스크나 다른 외장 저장 장치를 선택하지 않도록 주의합니다. **Exclude system drives** 옵션은 체크된 상태로 유지하는 것을 권장합니다.

## 4. 초기 환경 설정(Customisation)

별도의 모니터 없이 Raspberry Pi에 SSH로 접속할 수 있도록 장치 이름, 사용자 계정, Wi-Fi 및 SSH를 설정합니다.

### 4-1. Hostname 설정

네트워크에서 Raspberry Pi를 구분할 수 있도록 장치 이름을 설정합니다.

예시: `gnet009`

설정 후 **NEXT**를 누릅니다.

<p align="center">
  <img src="images/07_set_hostname.png" alt="Raspberry Pi 호스트 이름 설정" width="750" />
</p>

> 여러 대의 로봇을 사용하는 경우 장치별로 서로 다른 호스트 이름을 지정합니다. 예: `gnet001`, `gnet002`.

### 4-2. Localisation 설정

한국에서 실습하는 경우 다음과 같이 설정합니다.

| 항목 | 설정값 |
| --- | --- |
| National capital | Seoul (South Korea) |
| Time zone | Asia/Seoul |
| Keyboard layout | kr |

설정 후 **NEXT**를 누릅니다.

<p align="center">
  <img src="images/08_localisation.png" alt="한국 지역 시간대 및 키보드 설정" width="750" />
</p>

### 4-3. Username 및 Password 설정

Raspberry Pi에 로그인할 때 사용할 사용자 계정을 생성합니다.

| 항목 | 설정값 |
| --- | --- |
| Username | `gnetbot009` (예시) |
| Password | 실습용으로 직접 설정한 안전한 비밀번호 |
| Confirm password | 동일한 비밀번호 다시 입력 |

입력 내용을 확인한 뒤 **NEXT**를 누릅니다.

<p align="center">
  <img src="images/09_user_account.png" alt="사용자 이름 및 비밀번호 설정 (비밀번호 가림)" width="750" />
</p>

> [!IMPORTANT]
> 사용자 이름은 SSH 접속 시 사용합니다. 쉽게 추측할 수 있는 비밀번호를 사용하지 말고, 실제 비밀번호가 포함된 화면을 공개 저장소에 업로드하지 않습니다.

### 4-4. Wi-Fi 설정

사용할 무선 네트워크를 설정합니다.

| 항목 | 설정값 |
| --- | --- |
| Network type | Secure network (비밀번호가 필요한 일반적인 Wi-Fi) |
| SSID | 실습 장소의 Wi-Fi 이름 |
| Password | 해당 Wi-Fi의 비밀번호 |
| Confirm password | 동일한 비밀번호 다시 입력 |

네트워크 이름과 비밀번호를 정확히 입력한 뒤 **NEXT**를 누릅니다.

<p align="center">
  <img src="images/10_wifi.png" alt="Wi-Fi 네트워크 설정 (네트워크 이름 및 비밀번호 가림)" width="750" />
</p>

> [!NOTE]
> Remote PC와 Raspberry Pi는 서로 통신 가능한 네트워크에 연결되어 있어야 합니다. 같은 Wi-Fi에 연결되어 있어도 학교 또는 공용 Wi-Fi에서 장치 간 통신이 차단될 수 있습니다. 이 경우 실습용 공유기 또는 허용된 네트워크를 사용합니다. 유선 LAN을 사용할 경우 Wi-Fi 설정은 생략할 수 있습니다.

### 4-5. SSH 활성화

**Enable SSH**를 활성화하고, 교육용 초기 접속을 위해 **Use password authentication**을 선택합니다.

설정을 확인한 뒤 **NEXT**를 누릅니다.

<p align="center">
  <img src="images/11_enable_ssh.png" alt="SSH 활성화 및 비밀번호 인증 방식 선택" width="750" />
</p>

이 설정을 통해 Raspberry Pi 부팅 후 Remote PC에서 SSH로 터미널에 접속할 수 있습니다. 장기간 운영하는 장치에는 공개키 인증 방식을 권장합니다.

## 5. Ubuntu Server 이미지 기록

### 5-1. 최종 설정 확인

장치, 운영체제, 저장 장치 및 초기 설정이 올바른지 확인합니다.

- Device: Raspberry Pi 4
- Operating system: Ubuntu Server 22.04.5 LTS (64-bit)
- Storage: 설치 대상 microSD 카드
- Customisations: Hostname, Localisation, User account, Wi-Fi(사용 시), SSH

확인이 완료되면 **WRITE**를 누릅니다.

<p align="center">
  <img src="images/12_review_and_write.png" alt="Ubuntu Server 설치 설정 최종 확인" width="750" />
</p>

### 5-2. 데이터 삭제 경고 확인

<p align="center">
  <img src="images/13_erase_warning.png" alt="저장 장치의 기존 데이터 삭제 경고" width="750" />
</p>

> [!CAUTION]
> 이 과정은 선택한 저장 장치의 모든 데이터를 삭제합니다. 장치가 올바른지 반드시 다시 확인한 뒤 **I UNDERSTAND, ERASE AND WRITE**를 누릅니다.

### 5-3. 이미지 기록 진행

운영체제 이미지의 다운로드, 기록 및 검증 작업이 완료될 때까지 기다립니다.

<p align="center">
  <img src="images/14_writing.png" alt="Ubuntu Server 이미지 기록 진행 중" width="750" />
</p>

기록 또는 검증 중에는 microSD 카드나 카드 리더기를 분리하지 않습니다.

### 5-4. 이미지 기록 완료

**Write complete!** 화면이 나타나면 이미지 기록이 완료된 것입니다.

<p align="center">
  <img src="images/15_write_complete.png" alt="Ubuntu Server 이미지 기록 완료" width="750" />
</p>

**FINISH**를 누르고 저장 장치가 안전하게 제거된 상태인지 확인한 후 microSD 카드를 분리합니다.

## 6. Raspberry Pi에 microSD 카드 장착 및 부팅

1. TurtleBot3의 전원이 꺼져 있는지 확인합니다.
2. 카드 리더기에서 운영체제를 기록한 microSD 카드를 분리합니다.
3. Raspberry Pi 4의 microSD 카드 슬롯에 카드를 장착합니다.
4. TurtleBot3 Waffle의 전원을 켭니다.
5. Raspberry Pi의 초기 부팅과 네트워크 설정이 완료될 때까지 기다립니다.

첫 부팅 시 사용자 계정 생성, 네트워크 설정 등 초기 작업으로 인해 평소보다 시간이 더 걸릴 수 있습니다.

## 7. SSH 접속 및 운영체제 확인

### 7-1. Raspberry Pi IP 주소 확인

공유기 관리 화면의 연결 장치 목록에서 설정한 호스트 이름(예: `gnet009`)을 검색하여 Raspberry Pi의 IP 주소를 확인합니다.

공유기 관리 화면을 사용할 수 없다면 Raspberry Pi에 모니터와 키보드를 임시로 연결한 뒤 로그인하여 다음 명령어를 실행합니다.

```bash
hostname -I
```

### 7-2. Remote PC에서 SSH 접속

Remote PC에서 새 터미널을 실행합니다.

다음 명령어의 사용자 이름과 IP 주소를 실제 설정한 값으로 변경한 후 실행합니다. 아래 IP 주소는 예시이므로 그대로 복사하면 실제 접속되지 않을 수 있습니다.

```bash
ssh gnetbot009@192.168.0.100
```

처음 접속할 때 호스트 키 확인 메시지가 나타나면 접속 대상이 올바른 장치인지 확인한 뒤 진행합니다. 초기 환경 설정에서 등록한 사용자 비밀번호를 입력합니다.

> [!NOTE]
> `gnet009.local`과 같은 호스트 이름을 통한 접속은 네트워크 및 mDNS 설정에 따라 동작하지 않을 수 있습니다. 접속에 실패하면 확인한 IP 주소로 직접 접속합니다.

### 7-3. 초기 설정 완료 및 Ubuntu 버전 확인

**Raspberry Pi에 SSH로 접속한 터미널**에서 초기 설정 상태를 확인합니다.

```bash
cloud-init status --wait
```

초기 설정이 정상적으로 완료되었는지 확인합니다. 오류가 표시된다면 다음 실습을 진행하기 전에 원인을 확인합니다.

Ubuntu 버전을 확인합니다.

```bash
lsb_release -a
```

Ubuntu 22.04 LTS 및 `jammy`인지 확인합니다.

CPU 아키텍처를 확인합니다.

```bash
dpkg --print-architecture
```

출력 결과가 `arm64`인지 확인합니다.

호스트 이름을 확인합니다.

```bash
hostname
```

설정한 호스트 이름과 일치하는지 확인합니다.

## 8. 설치 완료 확인

다음 항목이 정상적으로 확인되면 Raspberry Pi에 Ubuntu Server를 설치하고 초기 접속 환경을 구성한 것입니다.

- [ ] microSD 카드에 Ubuntu Server 22.04 LTS 기록 완료
- [ ] Raspberry Pi 4 정상 부팅
- [ ] Wi-Fi 또는 유선 LAN 연결 완료
- [ ] Remote PC에서 SSH 접속 성공
- [ ] Ubuntu 버전 `22.04 LTS` 및 아키텍처 `arm64` 확인

이후 Raspberry Pi에서 ROS 2 Humble 및 TurtleBot3용 패키지 설치 실습으로 진행합니다.

> [!NOTE]
> Raspberry Pi에서의 ROS 2 및 TurtleBot3 패키지 설치·빌드 시간은 운영체제 설치 소요 시간과 별개이며, 시스템 성능과 네트워크 환경에 따라 달라집니다.

## 참고 자료

- [Raspberry Pi Imager 다운로드](https://www.raspberrypi.com/software/)
- [Raspberry Pi 공식 설치 가이드](https://www.raspberrypi.com/documentation/computers/getting-started.html)
- [Ubuntu Server on Raspberry Pi 공식 튜토리얼](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi)
- [ROS 2 Humble 공식 Ubuntu 설치 문서](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)

---

**FuelLogic | 퓰로직**
