# Day 10 — ROS 2 Parameter, TurtleBot3 및 매니퓰레이션 실습

- **실습일:** 2026.12.15 (화)
- **환경:** Ubuntu 24.04 / ROS 2 Jazzy / Python / Raspberry Pi / TurtleBot3 Waffle Pi + Manipulator
- **목표:** ROS 2 노드의 동작을 Parameter와 Service로 제어하고, 실물 로봇의 이동·센서 시각화·로봇팔 제어 및 카메라·무선 조종기 연결을 실습한다.

## 1. 실습 결과 요약

| 실습 항목 | 상태 |
|---|---|
| `param_circle` 노드 작성, entry point 등록 및 실행 | ✅ 완료 |
| Parameter 변경 및 `/pause` Service 실습 | ✅ 완료 |
| 속도 제한 및 NaN 방어 로직 | 🟡 심화 실습, 최종 검증 미확인 |
| 실물 TurtleBot3 SSH 및 Bringup | ✅ 완료 |
| 토픽 조회, RViz2, LiDAR, 키보드 조종 | ✅ 완료 |
| `/cmd_vel`의 `TwistStamped` 형식 확인 | ✅ 완료 |
| 터미널 직접 원형 주행 명령 | 🟡 명령 실습, 최종 동작 미확인 |
| 매니퓰레이션 Bringup 및 컨트롤러 활성화 | ✅ 완료 |
| 로봇팔 Action 및 기준 자세 이동 | ✅ 완료 |
| 그리퍼 열기/닫기 및 Action 자동 취소 | ✅ 오전·오후 실습 기록상 완료 |
| `camera_ros` 설치 및 `libcamera` 빌드 절차 | ✅ 사용자 완료 보고, 세부 로그 미확인 |
| 카메라 영상 수신 | ⬜ 미완료 |
| RC-100 계열 무선 조종기 연결 | ⬜ 연결 상태 확인 중 |
| MoveIt, SLAM 지도 생성 및 Nav2 | ⬜ 성공 여부 미확인 / 후속 실습 |

## 2. Parameter와 Service를 활용한 원형 주행

### 2.1 Parameter 개념

Parameter는 노드가 실행되는 동안 동작 설정값을 조회하거나 변경할 수 있도록 하는 기능이다. 이번 실습에서는 원형 주행 속도를 조절하는 데 사용하였다.

| 항목 | 의미 |
|---|---|
| `speed` | 전진 속도 |
| `turn` | 회전 속도 |
| `max_speed` | 실물 로봇에서 허용할 전진 속도의 상한 |
| `/pause` | 노드의 주행을 일시 정지하거나 재개하기 위한 Service |

### 2.2 Python 실행 파일 등록 및 빌드

`~/l1_ws/src/l1_basics/l1_basics/param_circle.py`에 원형 주행 노드를 작성하고, `l1_basics/setup.py`의 기존 `console_scripts` 목록에 다음 entry point를 추가하였다.

```python
'param_circle = l1_basics.param_circle:main',
```

```bash
cd ~/l1_ws
colcon build --packages-select l1_basics --symlink-install
source install/setup.bash
ros2 run l1_basics param_circle --ros-args -p speed:=2.0
```

### 2.3 실행 중 Parameter 조회 및 수정

노드를 실행한 상태에서 별도 터미널을 사용한다. 아래는 실습 명령 형식이며, 노드명이 다르면 `ros2 node list` 결과에 맞춘다.

```bash
ros2 node list
ros2 param list
ros2 param get /param_circle speed
ros2 param set /param_circle speed 1.0
ros2 service list -t
ros2 service type /pause
```

`/pause`가 `std_srvs/srv/SetBool`로 확인되는 경우:

```bash
ros2 service call /pause std_srvs/srv/SetBool "{data: true}"
ros2 service call /pause std_srvs/srv/SetBool "{data: false}"
```

**결과:** Parameter 변경과 Service를 통한 일시 정지·재출발을 실습하였다. 속도 제한 및 비정상 입력(NaN) 차단도 심화 과제로 다루었으나 최종 검증 결과는 별도로 기록하지 못했다.

## 3. 실물 로봇 연결 및 IP 주소 확인

### 3.1 로봇 정보

| 항목 | 값 |
|---|---|
| 로봇 이름 | `tb3-54` |
| SSH 계정 | `tb3-54` |
| 이전 IP | `10.2.160.164` |
| 실습 당일 확인 IP | `10.2.161.56` |
| 노트북 IP | `10.2.161.44` |
| ROS 배포판 | `jazzy` |

IP는 교육장 네트워크에서 할당된 값으로 바뀔 수 있으므로 재접속 시 확인한다. 공개 저장소에서는 필요에 따라 로컬 IP와 장비명을 일반적인 예시 값으로 바꿀 수 있다.

### 3.2 SSH 접속 오류 해결

기존 IP로 접속했을 때 `Connection refused` 오류가 발생하였다. 기존 IP로 `ping`은 성공했지만, 그것만으로 해당 장치가 내 로봇임을 확인할 수는 없었다.

처음 IP 검색 스크립트도 `tb3-setup` 경로를 사용하여 파일을 찾지 못했다. `find`로 실제 경로가 `tb3_setup`임을 확인하였다.

```bash
find ~ -name "find_robot.sh" 2>/dev/null
bash ~/l1_materials/tb3_setup/find_robot.sh tb3-54
```

검색 결과 로봇 IP가 `10.2.161.56`으로 변경된 것을 확인하였다.

```bash
ssh tb3-54@10.2.161.56
hostname
```

**결과:** SSH 접속 성공. 프롬프트가 `tb3-54@tb3-54`로 변경되었다.

### 3.3 노트북 터미널 환경 설정

```bash
export ROBOT=tb3-54@10.2.161.56
export ROS_STATIC_PEERS=10.2.161.56
source ~/l1_ws/install/setup.bash
```

노트북과 로봇의 ROS 환경이 일치해야 한다. 실습에서 사용 중인 Domain ID를 유지하고, 통신이 안 될 때 양쪽에서 아래 항목을 확인한다.

```bash
printenv | grep -E 'ROS_DOMAIN_ID|RMW_IMPLEMENTATION|ROS_STATIC_PEERS|TURTLEBOT3_MODEL|LDS_MODEL'
```

## 4. 기본 TurtleBot3 Bringup 및 ROS 2 통신

### 4.1 Bringup 실행 (터미널 1 — 라즈베리파이)

```bash
ros2 launch turtlebot3_bringup robot.launch.py
```

실행 로그에서 다음을 확인하였다.

- OpenCR 시리얼 포트(`/dev/ttyACM0`) 열기 성공
- LiDAR 활성화(`/dev/tb3_lidar`)
- 자이로 보정 완료
- 배터리, IMU, 센서 및 관절 상태 Publisher 생성
- `turtlebot3_node: Run!`
- `diff_drive_controller: Run!`

`Run!` 이후 출력이 멈춘 것처럼 보였지만, 이는 노드가 실행된 채 명령을 기다리는 정상 상태였다. Bringup 터미널은 실행 상태로 유지한다.

### 4.2 토픽 조회 (터미널 2 — 노트북)

```bash
export ROS_STATIC_PEERS=10.2.161.56
source ~/l1_ws/install/setup.bash
ros2 topic list
```

실제 확인한 주요 토픽:

| 토픽 | 역할 |
|---|---|
| `/cmd_vel` | 이동 명령 |
| `/odom` | 로봇 이동량 및 위치 추정 |
| `/scan` | LiDAR 거리 데이터 |
| `/imu` | 관성 센서 데이터 |
| `/battery_state` | 배터리 상태 |
| `/joint_states` | 관절 상태 |
| `/magnetic_field` | 자기장 측정값 |
| `/sensor_state` | 센서 상태 |
| `/robot_description` | 로봇 모델 정보 |
| `/tf`, `/tf_static` | 좌표계 변환 |

## 5. RViz2 및 키보드 조종

### 5.1 RViz2 실행 (터미널 3 — 노트북)

```bash
export ROS_STATIC_PEERS=10.2.161.56
source ~/l1_ws/install/setup.bash
ros2 launch turtlebot3_bringup rviz2.launch.py
```

RViz2에서 `Fixed Frame = odom`, `Global Status: Ok`, `LaserScan: Status Ok`를 확인하였다. LiDAR의 주변 장애물 데이터가 화면에 표시되었고, Odometry 및 TF 정보도 확인하였다.

화면이 복잡하면 `TF`와 `Odometry` 표시를 끄고 `Grid`, `LaserScan`, `RobotModel`을 유지할 수 있다.

### 5.2 키보드 조종 (터미널 2 — 노트북)

```bash
ros2 run turtlebot3_teleop teleop_keyboard
```

| 키 | 기능 |
|---|---|
| `w` | 전진 방향 속도 증가 |
| `x` | 전진 방향 속도 감소 / 후진 방향 |
| `a` | 좌회전 방향 각속도 증가 |
| `d` | 우회전 방향 각속도 증가 |
| `s` / Space | 즉시 정지 |
| `Ctrl+C` | 프로그램 종료 |

실습 중 Waffle Pi의 전진 속도 명령이 최대 `0.26 m/s`에서 제한되는 것을 확인하였다. 실물 로봇 테스트는 낮은 속도와 안전한 공간에서 진행한다.

## 6. Twist와 TwistStamped의 차이

ROS 2 Jazzy 환경의 기본 TurtleBot3 Bringup에서는 `/cmd_vel`의 메시지 형식이 `geometry_msgs/msg/TwistStamped`로 확인되었다.

```bash
ros2 topic info /cmd_vel -v
```

실제 출력 요약:

```text
Type: geometry_msgs/msg/TwistStamped
Publisher count: 0
Subscription count: 1
Node name: turtlebot3_node
Endpoint type: SUBSCRIPTION
```

키보드 조종 노드를 종료한 뒤 조회했으므로 Publisher count가 0인 것은 정상이다.

| 구분 | Twist | TwistStamped |
|---|---|---|
| 속도 정보 | linear, angular | twist.linear, twist.angular |
| Header | 없음 | 있음 |
| Timestamp | 없음 | 있음 |

### 6.1 Python 메시지 구성 예시

```python
from geometry_msgs.msg import TwistStamped

pub = self.create_publisher(TwistStamped, '/cmd_vel', 10)
msg = TwistStamped()
msg.header.stamp = self.get_clock().now().to_msg()
msg.twist.linear.x = 0.05
msg.twist.angular.z = 0.3
pub.publish(msg)
```

### 6.2 터미널에서 원형 주행 명령 실습

아래는 기본 Bringup에서 확인한 토픽을 대상으로 안내받은 명령이다. 원형 주행의 실제 동작은 최종 확인 기록이 없다. 매니퓰레이션 Bringup으로 전환한 뒤에는 이동 토픽과 타입을 다시 확인해야 한다.

```bash
ros2 topic pub -r 10 /cmd_vel geometry_msgs/msg/TwistStamped \
  "{header: 'auto', twist: {linear: {x: 0.05}, angular: {z: 0.3}}}"
```

전진 0.05 m/s, 좌회전 0.3 rad/s를 초당 10회 전송하는 예시이다. 안전하게 몇 초만 시험한 뒤 `Ctrl+C`로 종료하고 정지 명령을 전송한다.

```bash
ros2 topic pub --once /cmd_vel geometry_msgs/msg/TwistStamped \
  "{header: 'auto', twist: {linear: {x: 0.0}, angular: {z: 0.0}}}"
```

실물 원형 주행용 `param_circle_tb3`에서는 저속 주행(`speed:=0.05`, `turn:=0.3`) 및 `max_speed:=0.1` 제한을 다루었다. 제한 범위를 넘는 Parameter 변경의 최종 거절 결과는 별도 확인이 필요하다.

## 7. 매니퓰레이션 Bringup 및 로봇팔 제어

### 7.1 기본 Bringup과 매니퓰레이션 Bringup 구분

기본 Bringup을 실행했을 때 로봇팔은 접힌 상태를 유지하였다. 기본 Waffle Pi Bringup과 로봇팔을 포함하는 매니퓰레이션 Bringup은 실행 목적이 다르다. 또한 매니퓰레이션 컨트롤러가 활성화되어도 팔이 자동으로 기준 자세로 이동한다고 단정할 수 없다.

기존 기본 Bringup을 `Ctrl+C`로 종료한 뒤, 라즈베리파이 터미널에서 실행하였다.

```bash
ros2 launch turtlebot3_manipulation_bringup hardware.launch.py
```

### 7.2 Controller 상태 확인 (노트북)

```bash
ros2 control list_controllers
```

컨트롤러가 `active` 상태인 것을 확인하였다. 주요 확인 대상은 다음과 같다. 세부 컨트롤러 전체 목록은 별도 캡처가 없어 정확한 구성은 재조회가 필요하다.

- `diff_drive_controller`
- `arm_controller`
- `gripper_controller`
- `joint_state_broadcaster`
- IMU 관련 broadcaster (구성에 따라 이름 확인)

### 7.3 Action을 이용한 기준 자세 이동

팔 주변에 장애물이 없고 로봇이 안정적으로 놓여 있는 상태에서, 노트북 터미널에서 다음 명령을 실행하였다.

```bash
ros2 action send_goal /arm_controller/follow_joint_trajectory \
  control_msgs/action/FollowJointTrajectory \
  "{trajectory: {joint_names: [joint1, joint2, joint3, joint4], points: [{positions: [0.0, -1.0, 0.7, 0.3], time_from_start: {sec: 6}}]}}"
```

| 관절 | 목표 위치 (rad) |
|---|---:|
| joint1 | 0.0 |
| joint2 | -1.0 |
| joint3 | 0.7 |
| joint4 | 0.3 |
| 이동 시간 | 6초 |

실제 실행 결과:

```text
Goal finished with status: SUCCEEDED
```

**결과:** 로봇팔 기준 자세 이동 성공. 이 자세는 당일 실습 장비에서 확인한 값이며, 다른 장비에 적용할 때는 관절 제한·충돌 가능성을 먼저 검토해야 한다.

그리퍼 열기/닫기 및 Python Action의 자동 취소도 실습하였다. 상세 소스와 정확한 명령은 별도 기록에서 확인하여 추가할 예정이다.

### 7.4 Topic / Service / Action 정리

| 방식 | 특징 | 오늘의 활용 |
|---|---|---|
| Topic | 비동기 메시지 전달 | `/cmd_vel`, `/scan`, `/odom` |
| Service | 요청과 응답 | `/pause` |
| Action | 장시간 목표 실행, 피드백 및 결과·취소 지원 | 로봇팔 궤적 제어 |
| Parameter | 노드 설정값 조회·변경 | 주행 속도 변경 및 제한 |

## 8. 카메라 설치 및 영상 연결 실습

### 8.1 라즈베리파이에서 패키지 확인

```bash
ros2 pkg list | grep camera_ros
ls /dev/video*
```

`camera_ros`가 처음에는 조회되지 않았고, `/dev/video0` 및 여러 영상 장치 노드는 확인되었다. `/dev/video*`의 존재만으로 실제 카메라 센서 인식 또는 영상 수신 성공을 판단할 수는 없다.

### 8.2 의존성 및 camera_ros 설치 (라즈베리파이)

```bash
sudo apt install -y python3-pip git python3-jinja2 libboost-dev libgnutls28-dev openssl libtiff-dev pybind11-dev \
  qtbase5-dev libqt5core5a libqt5widgets5 meson cmake python3-yaml python3-ply \
  libglib2.0-dev libgstreamer-plugins-base1.0-dev
sudo apt install -y ros-jazzy-camera-ros
```

### 8.3 libcamera 소스 다운로드 및 빌드

교안의 v0.5.2 기준 절차이다. 사용자 완료 보고는 있었지만 빌드 로그 및 라이브러리 호환성은 확인하지 못하였다. 이미 설치한 경우 중복으로 실행할 필요는 없다.

```bash
cd ~
git clone -b v0.5.2 https://github.com/raspberrypi/libcamera.git
cd libcamera
meson setup build --buildtype=release \
  -Dpipelines=rpi/vc4,rpi/pisp -Dipas=rpi/vc4,rpi/pisp \
  -Dv4l2=true -Dgstreamer=enabled -Dtest=false \
  -Dlc-compliance=disabled -Dcam=disabled -Dqcam=disabled \
  -Ddocumentation=disabled -Dpycamera=enabled
ninja -C build -j 1 && sudo ninja -C build install -j 1 && sudo ldconfig
```

교안에서 안내한 라이브러리 검색 경로 설정:

```bash
export LD_LIBRARY_PATH=/usr/local/lib/aarch64-linux-gnu:$LD_LIBRARY_PATH
```

### 8.4 카메라 실행 및 영상 확인 시도

라즈베리파이:

```bash
ros2 launch turtlebot3_bringup camera.launch.py
```

노트북:

```bash
ros2 topic list | grep camera
ros2 run rqt_image_view rqt_image_view
```

**발생한 문제:** 카메라 토픽 검색 결과가 없었으며, `rqt_image_view` 명령도 찾을 수 없다는 오류가 발생하였다.

노트북 영상 도구 설치를 위한 안내 명령:

```bash
sudo apt install -y ros-jazzy-rqt-image-view ros-jazzy-compressed-image-transport
```

이후 라즈베리파이 카메라 launch 로그를 확인하고 `/camera/image_raw/compressed` 등의 실제 영상 토픽을 선택해야 한다. 설치 완료 및 실시간 영상 수신 결과는 아직 확인되지 않았다.

## 9. 무선 조종기 연결 및 문제 분석

### 9.1 일반 USB 게임패드 방식으로 인식 확인

노트북에서 다음을 실행하였다.

```bash
sudo apt install -y ros-jazzy-joy ros-jazzy-teleop-twist-joy
lsusb
ros2 run joy joy_enumerate_devices
ls /dev/input/js*
```

결과: Joy 장치 목록이 비어 있었으며 `/dev/input/js*`도 존재하지 않았다.

라즈베리파이에서 `lsusb`를 실행한 결과, OpenCR(STMicroelectronics Virtual COM Port), USB-시리얼 장치(CP210x) 등이 표시되었으나 일반 USB 조종기 수신기는 확인되지 않았다.

### 9.2 전용 무선 조종기 방식 가능성 확인

실물 조종기 사진에서 `Master`라고 표시된 무선 통신 모듈을 확인하였다. 외형상 ROBOTIS RC-100 계열 조종기로 추정된다. 일반 USB 게임패드가 아니라 로봇 쪽 무선 수신 모듈과 연결되는 방식일 수 있다.

현재 정확한 무선 모듈 모델과 페어링 성공 여부, 매니퓰레이션 펌웨어의 지원 여부는 확인되지 않았다. 따라서 Joy 노드 미인식을 조종기 고장으로 단정할 수 없다.

후속 확인 항목:

- 조종기 전원과 Master 모듈 LED 상태
- 로봇 측 OpenCR에 연결된 수신 모듈의 유무 및 모델
- 정상 작동하는 교육생 장비와 연결 방식 비교
- 현재 펌웨어에서 전용 조종기 입력을 지원하는지 확인
- 저속·안전한 환경에서 실제 조종 시험

## 10. 오류 해결 기록 (Troubleshooting)

| 증상 | 원인 또는 확인 결과 | 해결 / 후속 조치 |
|---|---|---|
| SSH `Connection refused` | 기존 IP가 현재 로봇 IP와 달랐음 | `find_robot.sh`로 새 IP 검색 후 SSH 접속 성공 |
| `find_robot.sh: 그런 파일이나 디렉터리가 없습니다` | `tb3-setup`과 `tb3_setup` 경로 혼동 | `find ~ -name "find_robot.sh"`로 경로 확인 |
| `KeyError: 'LDS_MODEL'` | SSH 실패 후 로봇용 launch를 로컬에서 실행, 환경변수 누락 | 라즈베리파이에 정상 접속한 뒤 Bringup 실행 |
| Bringup이 `Run!` 이후 멈춘 것처럼 보임 | 노드가 실행된 채 대기 중 | 별도 터미널에서 토픽 조회로 확인 |
| `/cmd_vel` Publisher count 0 | 키보드 조종 종료 상태 | 정상 동작 상태임을 확인 |
| 기본 Bringup 후 로봇팔 미동작 | 기본 Waffle Pi Bringup 실행 | 매니퓰레이션 Bringup 및 Action 전송으로 해결 |
| `rqt_image_view: 명령을 찾을 수 없습니다` | 노트북 영상 도구 미설치 또는 실행 경로 문제 | ROS 패키지 설치 및 `ros2 run` 방식 안내, 최종 검증 미완료 |
| 카메라 토픽 없음 | 카메라 노드 실행·통신 상태 미확인 | 라즈베리파이 launch 로그와 토픽 재확인 필요 |
| Joy 장치 미인식 | 전용 무선 조종기일 가능성 | Master/수신 모듈과 펌웨어 확인 필요 |

## 11. 다음 실습 계획

- [ ] 실물 원형 주행 노드 속도 제한과 NaN 차단 검증
- [ ] 매니퓰레이션 Bringup에서 이동 명령 토픽 및 메시지 형식 재확인
- [ ] RC-100 계열 조종기 페어링 및 바퀴 조종 시험
- [ ] 카메라 launch 오류 해결 및 영상 수신 확인
- [ ] MoveIt 실물 연결 및 경로 계획·실행
- [ ] Cartographer SLAM 지도 생성 및 저장
- [ ] Nav2 목표 지점 자율주행

## 12. 실습 회고

오늘 실습을 통해 ROS 2의 Parameter, Service, Topic, Action이 서로 다른 목적을 가진다는 것을 실제 로봇 제어 과정에서 확인하였다. 특히 로봇 IP 변경으로 SSH 연결이 실패했을 때 네트워크 통신 상태와 실제 장비 식별을 분리해서 확인하는 것이 중요했다.

또한 Bringup은 단순히 명령을 실행하는 것이 아니라 센서와 제어 노드를 활성화하는 과정이며, 로봇팔의 기준 자세 이동에는 별도의 Action 명령이 필요하다는 점을 확인하였다. RViz2, LiDAR 및 로봇팔 Action 실행 결과를 통해 노트북과 실물 로봇 사이의 통신 및 제어 구조를 이해할 수 있었다.

앞으로는 카메라와 무선 조종기 연결을 완료하고, 바퀴·로봇팔·센서를 통합하여 MoveIt 및 자율주행 기반의 모바일 매니퓰레이터 실습으로 확장할 계획이다.

---

**참고 자료:** 교육 교안 `부록_TB3_와플파이_세팅_Jazzy` 40~49쪽, `Day10_1215_화` 및 당일 ROS 2 실습 기록. 명령 예시와 실제 확인 결과를 구분하여 작성하였으며, 미확인 실습은 완료 처리하지 않았다.
