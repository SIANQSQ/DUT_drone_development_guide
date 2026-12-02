# 任务控制器

`Drone_Task_Controller` 本身就是 catkin 工作空间，根目录有 `.catkin_workspace`，功能包在 `src/px4_controller`。本页依据桌面源码副本 `f3e82ad`，运行环境沿用本项目 Ubuntu 20.04、ROS1 Noetic；完整模块说明见[源码结构与阅读路线](../software/px4_controller/source-map.md)。

## 编译前核对

把代码复制到 Ubuntu 后，以下假定工作空间位于 `~/Drone_Task_Controller`：

```bash
cd ~/Drone_Task_Controller
source /opt/ros/noetic/setup.bash
git rev-parse --short HEAD
uname -m
rg -n '^<<<<<<< |^>>>>>>> ' src upper_machine
```

最后一条若找到冲突标记，应先处理对应文件。当前 `launch/start.launch` 在 `MaxAlignmentSpeed` 处有 0.11 与 0.13 两个版本，不能替读者决定实机阈值。`start.sh` 也调用该文件；以下 Jetson 示例选用无该冲突的 `train1.launch`。

## 依赖与构建

基础环境见[环境部署](../quickly_start/environment.md)。代码使用 `roscpp`、`rospy`、MAVROS、自定义 msg/srv、OpenCV、Eigen，以及 Linux socket / pthread。包依赖声明没有完整覆盖源码中的所有直接使用项，因此不能只依靠 `package.xml` 判断环境已齐全。

```bash
cd ~/Drone_Task_Controller
source /opt/ros/noetic/setup.bash
rosdep install --from-paths src --ignore-src -r -y
catkin_make -DCMAKE_BUILD_TYPE=Release
source devel/setup.bash
rospack find px4_controller
rossrv show px4_controller/position
```

工作空间选择 `catkin_make` 后保持一致；不要在同一 build/devel 目录交替使用 `catkin build`。本教程只检查了文档和源码，未在当前 Windows 环境编译或飞行验证 ROS 程序。

| 平台 | CMake 行为 | 额外要求 |
| --- | --- | --- |
| aarch64 / Jetson | 构建 `Main`、`SetPoint`、`cvisual` | CUDA、TensorRT、具备 CUDA 模块与 GStreamer 支持的 OpenCV |
| x86_64 / PC | 构建 `Main`、`SetPoint`，不构建 `cvisual` | 普通 OpenCV；视觉与舵机需独立处理 |

Jetson 的 OpenCV 查找路径固定为 `/usr/local/lib/cmake/opencv4`，CUDA 路径为 `/usr/local/cuda`，链接 TensorRT 库包括 `nvinfer`、`nvinfer_plugin`、`nvparsers`、`nvonnxparser`。只安装 pip 的 `opencv-python` 不会提供 C++ 构建需要的 CUDA OpenCV 配置。

## 模型、相机和标定文件

当前代码包没有提供 `.engine` 文件。`train1.launch` 默认指向功能包根目录的 `best20260801.engine`，实际需要另行准备与设备和 TensorRT 环境匹配的模型。引擎张量布局要求见[瞄准与跟踪](../software/px4_controller/aiming-tracking.md)。

```bash
test -f ~/models/best20260801.engine
test -f ~/Drone_Task_Controller/src/px4_controller/config/calibration_data_1920x1080.txt
v4l2-ctl --list-devices
v4l2-ctl -d /dev/video0 --list-formats-ext
gst-inspect-1.0 jpegdec
gst-inspect-1.0 nvv4l2h264enc
```

相机流水线固定请求 MJPEG 1920×1080@30，设备不支持时要调整 `cvisual.cpp` 并同步更新标定。当前舵机脚本依赖 `adafruit_servokit` 和可访问的 I2C 硬件，配置见[舵机控制板](../hardware/flight_controller/servo-controller.md)。

## Jetson 训练启动

先按[实机章节](../quickly_start/real_machine.md)启动 MAVROS，确认连接后，在新的终端中加载环境并执行：

```bash
cd ~/Drone_Task_Controller
source /opt/ros/noetic/setup.bash
source devel/setup.bash
roslaunch px4_controller train1.launch \
  InGame:=false ThrowBarrelMode:=1 \
  engine_path:=$HOME/models/best20260801.engine \
  video_stream_host:=192.168.0.188 show_debug:=false
```

`video_stream_host` 是接收视频的地面电脑地址；HTTP 客户端填写的则是 Jetson 地址。例子中的 IP 需替换为实际值。该 launch 会启动真实舵机服务，`Main` 会主动请求飞控模式；应在完成现场检查后启动。

## PC 纯仿真，分开启动节点

`train_x86.launch` 和 `game_x86.launch` 虽然不启动视觉，仍然启动真实 I2C 舵机脚本。没有该硬件的 PC 可以在 SITL 与 MAVROS 已启动后，按以下方式分别启动；每个终端都要加载 ROS 与工作空间环境。

终端一维持 ROS 设定值发布：

```bash
rosrun px4_controller SetPoint
```

终端二设置参数并启动任务主程序：

```bash
rosparam set /InGame false
rosparam set /throw_enabled false
rosrun px4_controller Main
```

此方式适合检查连接、状态机和位置指令，不提供完整的相机、雷达和投放仿真。参数在 Main 启动时读取，运行后再设置同名参数不会自动刷新其全局变量。`Main` 启动即会执行 `ConnectPX4()`，仿真也应准备好姿态与本地位置估计。

## 启动文件对照

| 文件 | 用途与区别 |
| --- | --- |
| `train1.launch` / `train2.launch` | Jetson 练习配置，参数与舵机角度配置项不同 |
| `game1.launch` / `game2.launch` | 比赛配置，核对 `InGame` 与投桶选择后使用 |
| `train_x86.launch` / `game_x86.launch` | 不含 `cvisual`，但仍含舵机节点 |
| `start.launch` | 含未解决合并冲突，须处理后使用 |
| `start.sh` / `train1_qgc.sh` | 接收地面电脑 IP、投桶模式、比赛模式三个位置参数 |
| `px4.sh` | MAVROS 串口示例为 `/dev/ttyACM0:57600`，按实际设备和配置调整 |

## 运行检查与日志

```bash
rosnode list
rosservice list
rostopic hz /IR
rostopic echo -n 1 /mavros/state
rosparam get /InGame
rosparam get /ThrowBarrelMode
ss -lnt | rg ':8880'
```

`IR` 没有输出先查模型反序列化与相机；`ThrowCmd` 缺失先查 Python 导入和 I2C；HTTP 能访问但任务不执行，要查合法转移表和长流程阻塞。退出 Main 不保证 SetPoint 自动清除旧命令，完整行为见[位置发布](../software/px4_controller/position-publish.md)。

源码：[CMakeLists.txt](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/src/px4_controller/CMakeLists.txt)、[launch 目录](https://github.com/SIANQSQ/Drone_Task_Controller/tree/f3e82ad/src/px4_controller/launch)。

