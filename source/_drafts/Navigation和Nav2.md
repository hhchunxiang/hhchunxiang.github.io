---
title: Navigation和Nav2
---
ROS1的`navigation`导航栈中，通过核心功能包`move_base`完成了点到点的路径跟踪。`move_base`内部包含了多个功能，并且这些功能的具体实现都能够通过插件机制被`move_base`灵活更换的：
* 全局规划器
* 局部规划器
* 全局/局部代价地图
* 恢复行为
* 有限状态机
![move_base](../images/Navigation和Nav2/move_base.png)

但`move_base`包主要围绕“目标点 -> 代价地图 -> 速度指令”进行设计，其内部是一套写死的优先状态机，很难灵活改动，例如：路径被挡住先清图还是先重算？重试几次算失败？中途插一个更高优先级任务如何实现？针对这些问题，ROS2下的Nav2将`move_base`内部的功能拆分成了几个独立的服务，再由行为树`BT Navigator`编排，实现了把“什么时候作？”和“怎么作？”解耦。
* Planner Server
* Controller Server
* Behavior Server
* Sommother Server
* Router Server
![nav2框架图](../images/Navigation和Nav2/nav2框架图.png)

`BT Navigator`给Nav2带来了比ROS1`navigation`无法实现的灵活。