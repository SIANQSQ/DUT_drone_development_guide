# 侦察

任务状态 `ZHENCHA=5` 调用 `core/control.cpp::Detect()` 执行固定航线。视觉检测由 `cvisual` 独立持续运行，检测与跟踪算法见[瞄准与跟踪](aiming-tracking.md)。当前侦察函数没有实现目标地理坐标解算、识别结果汇总或侦察报告上传。

## 当前航线逐步解析

坐标使用起飞偏航确定的任务参考系，X 向右、Y 向前、Z 向上，单位米；转换和原点限制见[PX4 接口](px4-interface.md)。当前 `main.h` 的常量为 `TakeofftoThrow=32.5`、`TakeofftoDetect=57.3`、`DetectHeight=4.5`。

| 顺序 | 实际调用 | 含义 |
| --- | --- | --- |
| 1 | `SetPoint(0,32.5,4.5)`，等待 2 秒 | 设定投放区上方过渡点 |
| 2 | `SetPointSmart(-3,57.3,4.5)` | 以误差速度引导到侦察区域左侧，并处理高度 |
| 3 | `ShowPosition(2)` | 每秒打印位置并处理回调 |
| 4 | `SetVel(0.5,0,4.5)`，`ShowPosition(10)` | 按右向 0.5 m/s 扫描约 10 秒，指令位移约 5 米 |
| 5 | `SetPoint(0,57.3,4.5)`，`ShowPosition(2)` | 重新锁定侦察区域中部位置 |

“约 5 米”是速度乘时间的指令估算，不包含加减速、风和位置控制误差，必须以实际位置变化评估覆盖范围。普通 `SetPoint()` 只写目标，不等待到点；固定休眠也不能证明已到达。

## 状态机如何衔接

比赛模式下 `MIAOZHUN → ZHENCHA → RETURN → LAND`；练习模式下 `Detect()` 返回后进入 `WAITING`。当前 `Locating()` 返回类型为 void，提前返回与成功结束都进入同一状态后处理，因此“进入侦察”不能证明前面的投放成功。

修改侦察场地时需要一起核对航线常量、机头参考方向、相机视场和返航坐标。当前算法不读取地面站航点任务，不做自动避障，也不根据实时检测结果重规划航线。

## 记录什么数据

可以在任务开始前单独启动记录：

```bash
rosbag record -O reconnaissance.bag \
  /mavros/state /mavros/local_position/pose \
  /mavros/local_position/velocity_local /IR /aim_visual_phase
```

`IR` 中最多三个框是检测输出，没有经纬度。需要原始图像时在 Jetson 的训练 launch 中启用 `record_enabled:=true`，保存位置由 `record_dir` 决定；JPEG 与 rosbag 的时间对应关系需要进一步核实，不能仅凭文件顺序假设严格同步。

## 排查顺序

航线没开始时先查任务状态和主程序日志；航线开始但位置不变时查 OFFBOARD、`SendPosition` 和 MAVROS 设定值；画面没有检测框时查模型、相机、`IR` 发布和时间戳。`Detect()` 不会因为视觉节点掉线自动中止这段固定航线。

源码：[control.cpp::Detect](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/src/px4_controller/src/core/control.cpp)、[Drone.cpp::ExecuteZhencha](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/src/px4_controller/src/drone/Drone.cpp)。

