# ROS 2 Humble 기본 실습

**FuelLogic | 퓰로직**

## 1. 실습 목표

- ROS 2 환경을 설정합니다.
- Turtlesim 시뮬레이터를 실행하고 키보드로 제어합니다.
- 노드(Node)와 토픽(Topic)을 확인합니다.

**실습 환경:** Ubuntu 22.04 LTS, ROS 2 Humble 설치 완료

> GitHub에서 각 코드 블록의 복사 아이콘을 눌러 명령어를 복사할 수 있습니다. Ubuntu 터미널에서는 `Ctrl + Shift + V`로 붙여넣습니다.

## 2. ROS 2 환경 설정

터미널을 열고 다음 명령어를 실행합니다.

```bash
source /opt/ros/humble/setup.bash
```

설치된 ROS 2 배포판을 확인합니다.

```bash
echo $ROS_DISTRO
```

정상 결과: `humble`

## 3. Turtlesim 설치

Turtlesim은 ROS 2의 통신 구조를 학습하기 위한 2D 시뮬레이터입니다.

```bash
sudo apt update
sudo apt install ros-humble-turtlesim -y
```

## 4. 시뮬레이터 실행

**터미널 1**에서 실행합니다.

```bash
source /opt/ros/humble/setup.bash
ros2 run turtlesim turtlesim_node
```

파란색 배경에 거북이가 표시되면 정상 실행된 것입니다. 이 터미널은 종료하지 않습니다.

## 5. 키보드 제어

새로운 터미널(**터미널 2**)을 열어 실행합니다.

```bash
source /opt/ros/humble/setup.bash
ros2 run turtlesim turtle_teleop_key
```

터미널 2를 활성화한 상태에서 방향키로 거북이를 움직입니다.

## 6. 노드와 토픽 확인

새로운 터미널(**터미널 3**)에서 실행합니다.

```bash
source /opt/ros/humble/setup.bash
ros2 node list
```

예상 노드: `/turtlesim`, `/teleop_turtle`

토픽 목록을 확인합니다.

```bash
ros2 topic list
```

이동 명령을 확인합니다.

```bash
ros2 topic echo /turtle1/cmd_vel
```

터미널 2에서 방향키를 누르면 `linear`와 `angular` 값이 출력됩니다.

## 7. 실습 종료

각 터미널에서 `Ctrl + C`를 눌러 실행 중인 프로그램을 종료합니다.

## 참고 자료

- [ROS 2 Humble 공식 문서](https://docs.ros.org/en/humble/)
- [Turtlesim 실습](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Introducing-Turtlesim/Introducing-Turtlesim.html)

---

FuelLogic | Robotics Education