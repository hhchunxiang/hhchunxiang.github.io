---
title: Nav2的服务创建
---

## 1. nav2::SimpleActionServer<ActionT>
`nav2::SimpleActionServer<ActionT>`本质上是对`rclcpp_action::Server`的一层工程封装，它将ROS2原生Action偏低层的Goal生命周期、抢占队列、取消信号和线程执行模型，收敛成Nav2各Server（Planner/Controller/Behavior等）可直接服用的执行器。
内部工作原理：
* 构造时向 `rclcpp_action::create_server` 注册 `handle_goal`,`handle_cancel`,`handle_accepted`:
    * `handle_goal`：在 Server 处于激活（`active`）状态时接收新目标（未激活则拒绝）。
    * `handle_cancel`：接收取消请求并交由业务侧检查/响应。
    * `handle_accepted`：把新接受的`Goal`放入待处理/抢占队列（`pending/preempted` 机制），而不是为每个 Goal 无限制开新线程乱跑。
* 单活跃 Goal + 抢占缓冲（Preemption）
  它围绕“当前正在执行的 current_handle_”和“排队等待切换的 pending_handle_”运转：外部查询 is_preempt_requested() 判断是否有新目标来抢占，业务侧通过 accept_pending_goal() 显式完成切换（避免在控制循环中间被悄悄换掉目标导致跳变）。

```mermaid
classDiagram
    class nav2__SimpleActionServer["nav2::SimpleActionServer"] {
        +on_activate(state) CallbackReturn
        +on_deactivate(state) CallbackReturn
    }
```