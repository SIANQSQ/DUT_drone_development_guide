# 快速开始

首次接触项目按以下顺序操作：

1. 阅读[环境部署](quickly_start/environment.md)，区分仿真电脑、Jetson 和地面电脑的职责。
2. 依照[任务控制器](jetson/task-controller.md)编译并核对模型、标定和启动文件。
3. 在[Gazebo 仿真](quickly_start/simulation.md)中验证飞控连接与设定值发布。
4. 对照[源码结构与阅读路线](software/px4_controller/source-map.md)理解任务链、坐标系和投放策略。
5. 完成[实机飞行](quickly_start/real_machine.md)中的结构、供电、遥控和定位检查，再开始现场调试。

本教程代码解析对应 `Drone_Task_Controller` 提交 `f3e82ad`。当前 `start.launch` 有合并冲突，PC 的 x86 launch 仍包含真实舵机脚本，具体处理方法在任务控制器章节中说明。Windows 文档工作目录用于编辑教程，ROS 命令需要在配套 Linux 环境执行。

