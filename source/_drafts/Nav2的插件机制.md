---
title: Nav2的插件机制
---
Nav2使用了插件机制，通过抽象算法接口与运行时动态加载，将底层的运动规划、控制等核心算法与上层的ROS2通信（Action/Server/Topic）及生命周期管理解耦。
Nav2的插件机制完全基于ROS2的核心库`pluginlib`实现。
这里以Nav2的`Controller`控制器服务器为例，对Nav2的插件机制做简单介绍。
```mermaid
classDiagram
    class rclcpp_lifecycle__LifecycleNode["rclcpp_lifecycle::LifecycleNode"] {
        +on_activate(state) CallbackReturn
        +on_deactivate(state) CallbackReturn
    }

    class nav2__LifecycleNode["nav2::LifecycleNode"]

    class pluginlib__ClassLoader["pluginlib::ClassLoader&lt;nav2_core::Controller&gt;"] {
        +createSharedInstance(lookup_name) nav2_core::Controller::Ptr
    }

    class nav2_core__Controller["nav2_core::Controller"] {
        <<abstract>>
        +configure(parent, name, tf, costmap_ros)* void
        +cleanup()* void
        +activate()* void
        +deactivate()* void
        +setPlan(path)* void
        +computeVelocityCommands(pose, velocity, goal_checker)* TwistStamped
        +newPathReceived(raw_global_path)* void
        +setSpeedLimit(speed_limit, percentage)* void
    }

    class nav2_controller__ControllerServer["nav2_controller::ControllerServer"] {
        #lp_loader_ : pluginlib::ClassLoader~nav2_core::Controller~
        #controllers_ : unordered_map~string, Controller::Ptr~
        #current_controller_ : string
        #costmap_ros_ : shared_ptr~Costmap2DROS~
        #action_server_ : unique_ptr~ActionServer~
        #vel_publisher_ : LifecyclePublisher~TwistStamped~
        #on_configure(state) CallbackReturn
        #on_activate(state) CallbackReturn
        #computeControl() void
        #computeAndPublishVelocity() void
    }

    class DWBLocalPlanner {
        +configure(...) void
        +setPlan(path) void
        +computeVelocityCommands(...) TwistStamped
    }

    class RegulatedPurePursuitController {
        +configure(...) void
        +setPlan(path) void
        +computeVelocityCommands(...) TwistStamped
    }

    class MPPIController {
        +configure(...) void
        +setPlan(path) void
        +computeVelocityCommands(...) TwistStamped
    }

    rclcpp_lifecycle__LifecycleNode <|-- nav2__LifecycleNode : 继承
    nav2__LifecycleNode <|-- nav2_controller__ControllerServer : 继承
    nav2_controller__ControllerServer *-- pluginlib__ClassLoader : 组合
    nav2_controller__ControllerServer o-- "1..*" nav2_core__Controller : 聚合
    pluginlib__ClassLoader ..> nav2_core__Controller : 依赖
    nav2_core__Controller <|-- DWBLocalPlanner : 继承
    nav2_core__Controller <|-- RegulatedPurePursuitController : 继承
    nav2_core__Controller <|-- MPPIController : 继承
```


## 1.`nav2_core::Controller`抽象基类和它的派生类

在机器人导航领域，通常有多种适用于局部规划的算法，例如：
* Regulated Pure Pursuit
* DWBLocalPlanner
* MPPIController
* TEB Controller
* Rotation Shim Controller
* Graceful Controller
* Vector Pursuit Controller

Nav2在`nav2_core`包中定义了局部规划器服务的标准接口，所有局部规划器算法都必须实现这些接口，如：
* configure()
* activate()
* computeVelocityCommands()
  



