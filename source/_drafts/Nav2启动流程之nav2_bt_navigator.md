---
title: Nav2启动流程之nav2_bt_navigator
---
```mermaid
classDiagram
    direction TB

    %% 1. 生命周期管理层
    namespace Lifecycle_Management {
        class LifecycleNode {
            <<rclcpp_lifecycle>>
            +on_configure()
            +on_activate()
            +on_deactivate()
            +on_cleanup()
        }

        class LifecycleManager {
            -node_names_ : vector~string~
            -node_map_ : map~string, LifecycleServiceClient~
            -bond_map_ : map~string, Bond~
            +startup()
            +changeStateForAllNodes()
        }

        class LifecycleServiceClient {
            -change_state_client_ : Client~ChangeState~
            -get_state_client_ : Client~GetState~
            +change_state(transition)
            +get_state()
        }
    }

    %% 2. 任务决策与调度层
    namespace Navigation_Engine {
        class BtNavigator {
            -bt_action_server_ : BtActionServer
            +on_configure()
            +on_activate()
        }

        class BehaviorTreeEngine {
            -factory_ : BT::BehaviorTreeFactory
            +createTreeFromText()
            +run(tree, onLoop, cancelRequested)
        }
    }

    %% 3. 核心功能服务器层
    namespace Functional_Servers {
        class PlannerServer {
            -gp_loader_ : ClassLoader~GlobalPlanner~
            -planners_ : map~string, GlobalPlanner::Ptr~
            -costmap_ros_ : Costmap2DROS::Ptr
            +on_configure()
            +computePlan()
        }

        class ControllerServer {
            -lp_loader_ : ClassLoader~Controller~
            -controllers_ : map~string, Controller::Ptr~
            -costmap_ros_ : Costmap2DROS::Ptr
            +on_configure()
            +computeControl()
        }

        class BehaviorServer {
            -plugin_loader_ : ClassLoader~Behavior~
            -behaviors_ : map~string, Behavior::Ptr~
            -costmap_ros_ : Costmap2DROS::Ptr
            +on_configure()
            +executeBehavior()
        }

        class Costmap2DROS {
            -plugin_loader_ : ClassLoader~Layer~
            -layered_costmap_ : LayeredCostmap*
            -plugins_ : vector~Layer::Ptr~
            +on_configure()
            +start()
            +updateMap()
        }
    }

    %% 4. pluginlib 动态加载器层
    namespace Pluginlib_Loader {
        class ClassLoader["pluginlib::ClassLoader<T>"] {
            <<pluginlib>>
            -base_class_ : string
            -package_ : string
            +createSharedInstance(lookup_name) shared_ptr~T~
            +getBaseClassType() string
        }
    }

    %% 5. 核心算法插件接口与具体实现
    namespace Core_Plugins {
        class GlobalPlanner {
            <<interface>>
            +configure(parent, name, tf, costmap_ros)*
            +createPlan(start, goal)* Path
        }
        class NavfnPlanner {
            +createPlan(start, goal) Path
        }

        class Controller {
            <<interface>>
            +configure(parent, name, tf, costmap_ros)*
            +computeVelocityCommands(pose, velocity, goal_checker)* TwistStamped
        }
        class DWBLocalPlanner {
            +computeVelocityCommands(pose, velocity, goal_checker) TwistStamped
        }

        class Behavior {
            <<interface>>
            +configure(parent, name, tf, costmap_ros)*
            +onRun(command)* Status
        }
        class Spin {
            +onRun(command) Status
        }

        class Layer {
            <<interface>>
            +initialize(parent, name, tf, costmap_ros)*
            +updateBounds()*
            +updateCosts()*
        }
        class ObstacleLayer {
            +updateBounds()
            +updateCosts()
        }
    }

    %% 继承关系
    LifecycleNode <|-- LifecycleManager
    LifecycleNode <|-- BtNavigator
    LifecycleNode <|-- PlannerServer
    LifecycleNode <|-- ControllerServer
    LifecycleNode <|-- BehaviorServer
    LifecycleNode <|-- Costmap2DROS

    %% 启动与状态转换驱动
    LifecycleManager *-- LifecycleServiceClient : manages
    LifecycleServiceClient ..> LifecycleNode : calls /change_state

    %% 运行调度关系
    BtNavigator *-- BehaviorTreeEngine : uses
    BehaviorTreeEngine ..> PlannerServer : Action
    BehaviorTreeEngine ..> ControllerServer : Action
    BehaviorTreeEngine ..> BehaviorServer : Action

    %% 持有代价地图
    PlannerServer o-- Costmap2DROS : global_costmap
    ControllerServer o-- Costmap2DROS : local_costmap
    BehaviorServer o-- Costmap2DROS : local_costmap

    %% 【修正】Server 组合 ClassLoader
    PlannerServer *-- ClassLoader : gp_loader_
    ControllerServer *-- ClassLoader : lp_loader_
    BehaviorServer *-- ClassLoader : plugin_loader_
    Costmap2DROS *-- ClassLoader : plugin_loader_

    %% 【修正】ClassLoader 实例化具体插件 (createSharedInstance)
    ClassLoader ..> NavfnPlanner : <<instantiate>>
    ClassLoader ..> DWBLocalPlanner : <<instantiate>>
    ClassLoader ..> Spin : <<instantiate>>
    ClassLoader ..> ObstacleLayer : <<instantiate>>

    %% 插件实现接口
    GlobalPlanner <|.. NavfnPlanner
    Controller <|.. DWBLocalPlanner
    Behavior <|.. Spin
    Layer <|.. ObstacleLayer

    %% Server 最终持有插件基类指针进行多态调用
    PlannerServer o-- GlobalPlanner : holds Ptr
    ControllerServer o-- Controller : holds Ptr
    BehaviorServer o-- Behavior : holds Ptr
    Costmap2DROS o-- Layer : holds Ptr
```