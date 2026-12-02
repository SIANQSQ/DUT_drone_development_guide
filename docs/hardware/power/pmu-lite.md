# PMU Lite

本项目首页与实机资料写的是 **PMU 2Lite**，而“CAN PMU lite”是 CUAV 的另一款产品。名称接近但输入、输出及接口不同，连接前先核对设备铭牌和版本，不能互换接线。[CUAV 电源模块系列](https://doc.cuav.net/power-module/)

## PMU 2Lite 版本

官方资料列出两种输出：5V 版输出 5.2V/7A，15V 版输出 15V/6A；前者输入范围 12～70V，后者为 20～70V，使用 CAN 通信。官方连接示例中 X25 EVO 对应 15V 版本。[PMU 2Lite 官方说明与引脚图](https://doc.cuav.net/power-module/pmu-2lite/)

## 在本机中检查什么

上电前确认型号、正负极和各支路输出电压；按实际版本的引脚图连接电源与 CAN，不能依据线色或插头外形判断。Jetson 载板、舵机和相机各自的供电要求必须单独满足。

上电后在飞控地面站核对电压、电流和电源告警，并与实测比较。当前 Main 的自定义 UDP 遥测不发送电池数据，任务面板有位置输出不能证明电源监测正常。

整机分支说明见[电源树设计](../power_tree/power-tree-design.md)、[电源树连接](../power_tree/power-tree-connection.md)与[线路连接](../wiring/wiring.md)。

