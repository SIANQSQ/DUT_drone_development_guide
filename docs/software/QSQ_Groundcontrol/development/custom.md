# 自定义功能扩展

本页结合 [QSQGroundControl 定制仓库](https://github.com/SIANQSQ/QSQGroundControl)与 `Drone_Task_Controller/f3e82ad` 的服务端实现说明扩展方法。已有客户端模块见[源码阅读地图](get-source.md#source-map)；下面的 Qt 代码仍是**说明示例，未在定制工程编译验证**，不作为仓库原代码引用。

## 从已有模块开始扩展

任务界面位于 `src/DroneControl/DroneControlPage.qml`，网络与遥测实现位于 `DroneControllerBackend.cc/.h`。新增任务按钮时，先核对服务端路由与状态限制，再沿用后端异步请求方法，并在 QML 绑定对应操作。

双终端的主页布局、SSH 对话框与六组快捷命令在 `src/MainWindow/MainWindow.qml`，进程及 SSH 自动连接在 `src/DroneControl/EmbeddedTerminal.cc`。增加策略通常只需在界面配置命令；改变终端交互或按钮数量才需要修改源码及相关设置定义。

飞前检查在 `TakeoffChecklistPanel.qml`，NTRIP 快捷面板在 `src/FlyView/NTRIPQuickPanel.qml`。修改检查条件时，应分别验证有效数据、缺失数据、通信中断及不同固件的健康检查支持情况；目前检查面板只控制自身起飞按钮，统一约束起飞入口还需要检查其他状态发送路径。

## 先固定服务端契约

| 功能 | 接口 | 数据与限制 |
| --- | --- | --- |
| 服务可达性 | `GET http://Jetson:8880/` | 欢迎文本；不能替代飞控健康检查 |
| 任务状态 | `/setstat?newstate=N` | N 为 0～6，受转移表限制 |
| 目标位置 | `/setgoal?mode=0&px=...&py=...&pz=...` | 仅 GOAL 状态，米制任务坐标 |
| 水平速度 | `/setgoal?mode=1&vx=...&vy=...&pz=...` | `pz` 是高度 |
| 临时 PID | `/setpid?p=...&i=...&d=...&limit=...&deadzone=...` | 下一阶段初始化可能覆盖 |
| 投放器 | `/throw?id=N` | N 为 1～8，物理动作需独立确认 |
| 任务遥测 | UDP 18881 | `TEL\0` + JSON，当前无机体 ID |
| 视频 | UDP 5600 | H.264/RTP，地面端需视频支持 |

服务端当前使用 GET 执行动作，客户端应按其实际契约调用。不要把请求投递成功或 HTTP 200 显示成“飞机已完成任务”。

## 在 Qt 网络层发异步请求

保留一个有明确 QObject 所有者的 `QNetworkAccessManager`，在所属线程中使用，通过 finished 信号处理结果，避免在 QML 按钮回调中做阻塞等待。以下仅查询欢迎路由，假设 `manager`、`owner` 都在事件循环线程且生命周期覆盖请求：

```cpp
#include <QDebug>
#include <QNetworkAccessManager>
#include <QNetworkReply>
#include <QNetworkRequest>
#include <QTimer>
#include <QUrl>

void probeController(QNetworkAccessManager* manager,
                     QObject* owner, const QString& host)
{
    QUrl url;
    url.setScheme("http");
    url.setHost(host);
    url.setPort(8880);
    url.setPath("/");
    auto* reply = manager->get(QNetworkRequest(url));
    QTimer::singleShot(3000, reply, [reply]() {
        if (reply->isRunning()) reply->abort();
    });
    QObject::connect(reply, &QNetworkReply::finished, owner, [reply]() {
        const int status = reply->attribute(
            QNetworkRequest::HttpStatusCodeAttribute).toInt();
        qInfo() << "HTTP" << status << reply->error() << reply->readAll();
        reply->deleteLater();
    });
}
```

动作接口在此基础上使用 `QUrlQuery` 编码参数。状态转移拒绝应显示服务端 403 与响应文本；输入越界、网络错误、超时分别显示。manager 的父对象销毁时应一并结束请求，不能保留悬空指针。网络 API 依据 [Qt QNetworkAccessManager 文档](https://doc.qt.io/qt-6/qnetworkaccessmanager.html)，所需 Qt 版本要与选定 QGC 分支一致。

## 独立解析自定义 UDP

`TEL\0` 不是 MAVLink 消息，应使用单独的 `QUdpSocket`，在 `readyRead` 回调中循环读空当前数据报队列。绑定失败要显示错误；当前已有接收器占用端口时先退出它，避免依赖平台不同的端口共享行为。Qt 的事件接收流程见 [QUdpSocket 官方文档](https://doc.qt.io/qt-6/qudpsocket.html)。

下面是单包解析示例，解析失败不更新界面：

```cpp
#include <QByteArray>
#include <QJsonDocument>
#include <QJsonObject>
#include <QJsonParseError>
#include <QJsonValue>
#include <QtGlobal>
#include <cmath>

bool decodeTelemetry(const QByteArray& raw, QJsonObject& out)
{
    if (!raw.startsWith(QByteArray("TEL\0", 4))) return false;
    QJsonParseError error;
    const auto doc = QJsonDocument::fromJson(raw.mid(4), &error);
    if (error.error != QJsonParseError::NoError || !doc.isObject())
        return false;
    const auto obj = doc.object();
    if (!obj.value("state").isDouble() ||
        !obj.value("pos_z").isDouble() ||
        !obj.value("state_name").isString()) return false;
    const double state = obj.value("state").toDouble();
    const double z = obj.value("pos_z").toDouble();
    if (!std::isfinite(state) || std::floor(state) != state ||
        state < -1 || state > 6 || !std::isfinite(z)) return false;
    out = obj;
    return true;
}
```

这个示例只验证显示所用的一小组字段，实际面板使用其他字段前应分别检查类型和数值范围。按发送 IP 关联飞机，并使用本地单调时钟记录最后收包时间，超时后把数据标记为过期。不能因发送端 `ts` 继续变化就认定所有传感器正常更新。

## QML 与任务面板

将网络层封装为 QObject，以属性通知更新显示，按钮调用明确的 invokable 方法。页面至少区分当前任务状态、请求状态和飞控模式；危险动作不能因为 UI 文案相似而调用错 `/throw` 编号。机载线程并发和任务不可即时中断的限制要在交互状态中体现。

当前端需要保存 IP、端口和参数时，沿用分支现有的设置机制；主界面终端配置已经使用 `embeddedTerminalSettings`。增加模块时同步检查相关 `CMakeLists.txt` 和 QML 资源注册，通用机制可参考 [QGC Custom Builds](https://docs.qgroundcontrol.com/master/en/qgc-dev-guide/custom_build/custom_build.html)，实际接入以本项目源码为准。

## 验证顺序

先用本地模拟端返回固定 HTTP/JSON，验证解析、超时与界面过期状态；再连接 Jetson 的只读根路由和遥测。动作联调从 SITL 开始，硬件舵机测试采用拆桨空载条件。核对参数名 `p/i/d`、任务坐标单位、每轴限速、非法转移 403 和多机来源，最后再验证完整任务。

当前遥测接收还没有按 HTTP 目标 IP 筛选来源，也没有接收超时自动标记过期；新增多机功能时应优先补齐这两项，不能把说明示例中的建议当作已实现功能。扩展完成后将类名、注册方式、资源路径、构建开关和测试版本补入源码说明；发行时按[打包教程](package.md)保存依赖与可回退产物。
