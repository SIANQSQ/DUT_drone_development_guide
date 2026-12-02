# 无人机状态机

源码入口为 `src/px4_controller/src/drone/Drone.h`、`Drone.cpp`，由 `core/main.cpp` 中的全局对象 `Drone drone` 驱动。版本依据见[源码结构](source-map.md)。任务状态与 PX4 的 `OFFBOARD`、`POSCTL`、`AUTO.LAND` 飞行模式是两组独立数据。

## 状态与执行函数

| 数值 | 名称 | `HandleState()` 的行为 |
| --- | --- | --- |
| -1 | `NONE` | 不执行任务；构造后的初始状态 |
| 0 | `WAITING` | `ExecuteWaiting()` 直接返回；SetPoint 节点继续发送上次命令 |
| 1 | `TAKEOFF` | `TakeOff(3)`，锁定初始偏航，设定起飞高度，解锁，观察 3 秒 |
| 2 | `GOAL` | 按目标模式调用 `SetPoint()` 或 `SetVel()` |
| 3 | `RETURN` | `GoHome()` 完成后请求进入 `LAND` |
| 4 | `LAND` | `Land()` 切 `AUTO.LAND` 并等待 10 秒，然后回到 `NONE` |
| 5 | `ZHENCHA` | 执行固定侦察航线 `Detect()` |
| 6 | `MIAOZHUN` | 执行 `Locating()`，包含选桶、下降、瞄准和投放 |

`TakeOff(3)` 的 `3` 是观察等待时间，起飞高度由 `main.h` 的 `InitialHeight=4.5` 米决定。`LAND → NONE` 只是软件状态转移，代码没有在此验证已落地或已上锁。

## 合法转移表

`BuildTransitionTable()` 明确列出允许的目标：

| 当前状态 | 允许进入的其他状态 |
| --- | --- |
| `NONE` | `TAKEOFF`、`MIAOZHUN` |
| `WAITING` | `GOAL`、`MIAOZHUN`、`ZHENCHA`、`RETURN`、`LAND` |
| `TAKEOFF` | `WAITING`、`MIAOZHUN`、`ZHENCHA`、`RETURN`、`LAND` |
| `GOAL` | `WAITING`、`MIAOZHUN`、`ZHENCHA`、`RETURN`、`LAND` |
| `MIAOZHUN` | `WAITING`、`ZHENCHA`、`RETURN`、`LAND` |
| `ZHENCHA` | `WAITING`、`RETURN`、`LAND` |
| `RETURN` | `WAITING`、`LAND` |
| `LAND` | `NONE` |

同状态请求也被允许，会再次执行退出和进入钩子。`RequestTransition()` 的顺序是合法性检查 → `OnExitState()` → 修改状态 → `OnEnterState()`。进入 `GOAL` 时，会先把目标初始化为当前位置，避免沿用旧目标。

## 比赛与练习模式

```mermaid
flowchart LR
    NONE --> TAKEOFF --> MIAOZHUN --> ZHENCHA --> RETURN --> LAND --> NONE
```

该自动任务链由 `InGame=true` 控制。练习模式 `InGame=false` 时，起飞、瞄准、侦察函数返回后进入 `WAITING`，后续任务由上位机发起。`Main` 在没有参数时默认比赛模式；`train1.launch` 默认练习模式，不能只凭 C++ 默认值判断启动后的行为。

## HTTP 请求如何变成动作

`WebServer` 的 `GET /setstat?newstate=N` 调用 `Drone::UpdateState()`，解析数值后调用 `RequestTransition()`。合法转移返回 200，非法转移返回 403，缺参或解析失败返回 400。

有一处接口差异：状态枚举有 `NONE=-1`，但 `UpdateState()` 实际检查 `raw < -0`，所以 HTTP 只接受 **0～6**；界面上的 NONE 按钮会被拒绝。

目标指令 `GET /setgoal` 只在 `GOAL` 状态被接受。位置模式使用 `mode=0&px=...&py=...&pz=...`；速度模式使用 `mode=1&vx=...&vy=...&pz=...`。实际取值边界见[控制台接口](../upper_machine/drone-console.md)。

## 调试时关注的边界

主循环以 40 Hz 调用 `HandleState()`，但 `Locating()`、`Detect()`、`GoHome()` 等是同步长流程，执行期间不会每 25 ms 重新分发状态。Web 线程即使改变 `current_state_`，旧函数也可能继续运行或在返回后再次请求转移。因此不能把 HTTP 200 理解为“原任务已停止”。

`WAITING` 不主动发零速度：从速度模式转入等待时，旧速度可能继续由 SetPoint 节点发布。调试必须同时观察 `/mavros/state`、实际设定值、实际速度与任务日志。

源码：[Drone.cpp](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/src/px4_controller/src/drone/Drone.cpp)、[main.cpp](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/src/px4_controller/src/core/main.cpp)。

