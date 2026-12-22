---
title: Nav2生命周期管理节点:nav2_lifecycle_manager
---
# 1.背景介绍
下面是官方给的一个时序图，展示了`nav2_lifecycle_manager`用户通过Nav2在RViz上的相关按钮插件启动节点的过程：
![LifecycleManager_0](../images/Nav2生命周期管理节点:nav2_lifecycle_manager/LifecycleManager_0.png)
从示意图中，我们可以发现：
1. 在配置和激活阶段，节点都是按照固定的顺序执行的；
2. 需要所有节点完成配置操作后，激活操作才开始执行；

官方还给了一个有关于`nav2_lifecycle_manager`的框架示意图：
![LifecycleManager_1](../images/Nav2生命周期管理节点:nav2_lifecycle_manager/LifecycleManager_1.png)
其大概意思就是：
1. `nav2_lifecycle_manager`提供了用于更改生命周期节点状态的统一服务接口（图示最右侧的service）;
2. `nav2_lifecycle_manager`和具体的生命周期节点之间通过Lifecycle的服务端和客户端的标准通信机制实现；

官方的框架示意图对于简单了解`nav2_lifecycle_manager`功能是没有问题，但为了更好理解`nav2_lifecycle_manager`，我绘制了一个较为详细的框架示意图：
![LifecycleManager_2](../images/Nav2生命周期管理节点:nav2_lifecycle_manager/LifecycleManager_2.png)

接下来我们结合上面的示意图来深入分析`nav2_lifecycle_manager`。
## 2.LifecycleManager 服务端
这是一个独立可执行节点，继承自标准的`rclcpp::Node`。它维护`node_names`列表，提供按正序激活、逆序关闭所有导航节点的处理逻辑，并对外提供了针对生命周期节点的统一控制服务和查询服务。结合代码分析，LifecycleManager 服务端完成了下面两个工作：
### 2.1.创建两个核心的ROS2服务
1. **总控指令服务**`~/manage_nodes` ：服务定义了 STARTUP(启动)、PAUSE(暂停)、RESUME(恢复)、RESET(重启)、SHUTDOWN(关闭) 等请求枚举指令，可通过这些指令对`LifecycleManager`所有被管理的节点进行统一、有序的操作。
2. **状态查询服务** `~/is_active`：用于查询当前被管理的所有节点是否已经全部进入 Active 状态 。外部的业务节点在启动后，通常会循环调用`~/is_active`服务，指导收到`success == true`后，才开始正式下发导航任务；当人物异常终端场景，调度系统也可以通过调用`~/is_active`服务确认是“路径规划失败”还是“底层导航节点出现崩溃掉线”。
> 注：除了 ~/is_active 服务外，LifecycleManager 还会同时发布一个同名的 ~/is_active (std_msgs/msg/Bool) 话题，方便习惯用话题订阅的节点实时监听状态变化。
### 2.2.为每个被管理节点单独实例化一个生命周期客户端对象`LifecycleServiceClient`
LifecycleManager 服务端会根据被管理`node_names`列表，为每一个被管理节点单独实例化一个`LifecycleServiceClient`生命周期客户端对象。该对象可以按照ROS2官方标准接口包（即接口`~/ChangeState`和`~/GetState`）实现和对应的生命周期节点进行通信，最终实现LifecycleManager 服务端控制具体被管理节点的目的。
Nav2中的大部分节点都继承了Nav2内部封装的`nav2::LifecycleNode`基类，确保了这些节点按照生命周期管理模式运行时，能够被LifecycleManager的生命周期客户端控制。当然，即便节点是继承的原生的`rclcpp_lifecycle::LifecycleNode`，上述的控制也是可行的。

## 3.LifecycleManager 客户端
一个和LifecycleManager服务端配套的客户端，一般以动态链接库的方式提供给第三方模块。主要核心功能：
1. 全栈状态调度：调用LifecycleManager服务端提供的`~/manage_nodes`服务中的各类枚举指令，实现其业务目的；
2. 全局激活状态查询：调用LifecycleManager服务端提供的`~/is_active`查询服务，以实现其业务目的；

使用场景：外部控制程序，如RViz导航面板、用户的业务调度节点。