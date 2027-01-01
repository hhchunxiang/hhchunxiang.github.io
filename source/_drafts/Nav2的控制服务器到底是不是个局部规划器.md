---
title: Nav2的控制服务器到底是不是个局部规划器?
---
最经看Nav2官方文档的时候，看到对控制服务器的一段介绍：
[Nav2 navigation_servers](https://docs.nav2.org/rolling/getting_started/navigation_concepts/navigation_servers/#controllers)
![move_base](../images/Nav2的控制服务器到底是不是个局部规划器/控制器服务介绍.png)
也就是说，Nav2为了让机器人适用于通用的研究和工业任务，把“控制器”定义成为了一个通用的局部闭环执行层，把状态、局部环境与目标映射为控制指令。
同时定义了下面四种典型的控制场景：
1. Follow a path（路径跟踪）
2. Dock with a charging station using detectors in the odometric frame（在里程计坐标系下结合检测器对接充电桩）
3. Board an elevator（进电梯）
4. Interface with a tool（与工具交互）

而当我打开代码看，Nav2的`Controller Server`实际上只支持了`FollowPath`。所谓的充电、进电梯、和工具交互，这些控制都没有考虑到，所以它依旧是个局部规划器。这也许就是文档未随代码更新的小问题吧，或者Nav2官方将其最终设计目标写在了文档中，作为他们的指引。但至少目前的代码实现来看，Nav2的`Controller Server`依旧只是一个局部规划器。