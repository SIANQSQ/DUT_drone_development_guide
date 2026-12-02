# 投放

当前投放链路为 `Locating()/HTTP → ThrowBottle() → ThrowCmd 服务 → servo_control_node.py → PCA9685`。旧 C++ `core/throw.cpp` 未被构建。版本依据见[源码结构](source-map.md)。

## 命令与通道

`srv/throwcmd.srv` 请求只有 `int32 cmd`，响应为 `bool success`。脚本使用 PCA9685 的 **0、1 通道**，分别对应 1、2 号投放器。

| cmd / HTTP id | 动作 |
| --- | --- |
| 1 | 1 号打开，等待 1 秒，关闭 |
| 2 | 2 号打开，等待 1 秒，关闭 |
| 3 / 4 | 1 号打开 / 关闭 |
| 5 / 6 | 2 号打开 / 关闭 |
| 7 / 8 | 两路同时打开 / 关闭 |

源码有效命令是 1～8，错误响应里出现的“0～8”不准确。脚本没有瓶子检测或机构位置反馈。

## 舵机参数的实际来源

当前脚本直接执行：

```python
kit = ServoKit(channels=16)
Angle1_Open = 130
Angle1_Close = 70
Angle2_Open = 130
Angle2_Close = 70
```

launch 中虽然有 `i2c_bus`、`i2c_address`、`frequency_hz`、`min/max_pulse_us`、开关角度和延时，脚本没有读取它们。修改 launch 角度不会改变当前动作；这些值需在脚本接入 `rospy.get_param()` 并完成 ServoKit/I2C 初始化后才会生效。不要依据 launch 中的角度假定实际机构行程。

`ServoKit` 在模块导入时创建，早于 `rospy.init_node()`，I2C 或依赖失败会导致服务根本没有注册。检查 `/ThrowCmd` 是否存在，比只看 launch 已启动更可靠。

## 正常低空释放条件

`PositioningImpl()` 通过新鲜检测框计算桶中心与标定投放像素的距离。允许区域半径为检测框短边的 20%，还要求框的长宽差小于长边的 30%。在几何对准且实际水平速度小于等于 `MaxAlignmentSpeed` 的条件下累计 `AlignmentConfirmFrames` 次。

达到次数后先请求水平零速度，记录停车请求时间，再等待该时间之后、时间戳递增的多个新鲜低速样本。达到确认次数后才调用 `ThrowBottle(BottleLabel)`。服务接受指令和实际停止分开判断；低空超时返回失败，不在 `PositioningImpl()` 内直接释放。

## 失败后的外层任务策略

!!! danger "当前实现包含强制释放"
    `AllowBlindTimeoutThrow=false` 不能保证全流程禁止无目标投放。`Locating()` 的搜索失败和二次低瞄失败分支仍会调用释放服务，以下是当前代码行为，并非推荐的通用飞行策略。

| 条件 | 当前实现 |
| --- | --- |
| 初始搜索为空，升高 1 米再搜索仍为空 | 返回 `InitialHeight` 附近，发零速度，依次释放 1、2 号，然后结束 Locating |
| 第 1 次低瞄返回失败 | 回到中瞄，再进行当前瓶的第 2 次低瞄 |
| 当前瓶第 2 次低瞄失败 | 发零速度，强制释放当前瓶；第 1 瓶失败后继续第 2 瓶，第 2 瓶失败后统一爬升 |
| 中瞄退出检查失败 | 提前返回，不继续该段下降；外层状态机仍按模式处理返回 |

首次低瞄传入 `tim=90000`，重试为 `30000`。它们是循环次数，理想 30 Hz 下分别约 3000 秒和 1000 秒，不是 90 秒和 30 秒；丢目标分支可能提前失败。`main.h` 中的 `MaxThrowDuration` 也不能直接当成所有分支生效的任务上限。

## 禁止投放参数的边界

`Main` 启动时读取全局 `throw_enabled`，为 false 时 `ThrowBottle()` 不调用舵机服务，直接返回 true。当前 launch 将它写死为 true，并未声明同名 arg，不能直接追加 `throw_enabled:=false` 期待覆盖。

纯仿真可以按[任务控制器](../../jetson/task-controller.md)的手动启动方式，在启动 Main 前设置 `/throw_enabled=false`，并不启动真实舵机节点。这个开关只保护经过 `ThrowBottle()` 的调用；直接调用 `/ThrowCmd` 会绕过它。低空禁止投放时可能保持瞄准循环，不能用它代替完整的任务模拟器。

## 返回值与验证

Python 服务在异常时返回 `success=false`，但 C++ `ThrowBottle()` 仅检查 `throw_client.call()` 的传输结果，未检查响应字段；HTTP `Drone::Throw()` 又不依据该返回值判断成功。因此 HTTP 200、日志“Throw Successfully”都不能证明物理释放完成。

只读检查：

```bash
rosservice info /ThrowCmd
rossrv show px4_controller/throwcmd
rosparam get /throw_enabled
```

空载台架测试时要拆桨并移除载荷，再逐路检查开关角度、供电和动作；涉及机构动作的服务调用必须结合现场状态执行。相关硬件见[舵机控制板](../../hardware/flight_controller/servo-controller.md)与[投放器](../../hardware/flight_controller/servo-dispenser.md)。

源码：[servo_control_node.py](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/src/px4_controller/scripts/servo_control_node.py)、[aim.cpp](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/src/px4_controller/src/aim/aim.cpp)、[control.cpp](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/src/px4_controller/src/core/control.cpp)。

