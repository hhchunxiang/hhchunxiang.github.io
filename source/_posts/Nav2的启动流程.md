---
title: Nav2的启动流程
---
本文主要通过解读Nav2启动的入口文件`bringup_launch.py`梳理Nav2的启动流程。
# 1.各模块之间的关系
Nav2启动的总入口为`nav2_bringup`包中的`bringup_launch.py`文件，该文件会再将用到的各子模块拉起来。一张图简单总结了launch文件、ROS2节点之间的关系:
![nav2_launch](../images/Nav2的启动流程/nav2_launch.png)

首先，入口文件`bringup_launch.py`启动了两个基础ROS2节点：
1. **`component_container`组件组合容器节点**：作为基础设施，实现了将多个Nav2依赖的节点统一加载到一个进程中运行的模式。用户可以选择是否启用该模式。
2. **`nav2_lifecycle_manager`生命周期管理节点**：负责导航栈状态统一调度，实现了按严格顺序统一控制导航栈的生命周期状态转换并实时监控它们的状态。

然后，`bringup_launch.py`通过调用相关launch文件，启动Nav2导航栈节点。这些文件是：
1. **感知定位相关模块：`slam_launch.py`、`localization_launch.py`**。
2. **代价地图过滤模块：`keepout_zone_launch.py`、`speed_zone_launch.py`**。
3. **核心规划控制模块：`navigation_launch.py`**。

这些launch文件中的节点具有如下特点：
- 大部分节点会根据`use_composition`配置，决定是否使用组件容器模式启动，如图中红色虚线内部节点；少部分不参考`use_composition`，默认使用独立进程启动，如：`map_saver_server`和`sync_slam_toolbox_node`。
- 大部分节点都提供了`nav2_lifecycle_manager`来作为生命周期管理的接口，如图中蓝色虚线内部节点；少部分不依赖`nav2_lifecycle_manager`的托管，如：`sync_slam_toolbox_node`。

# 2.`bringup_launch.py`解读

## 2.1. launch文件支持的参数说明
首先我们整理一下该launch文件支持的参数，用户可以在调用launch文件时根据实际场景需要调整参数。整理如下：
| 名称  | 类型  | 默认值  | 含义  |
| ------------ | ------------ | ------------ | ------------ |
|  namespace | string  | empty | Top-level namespace <br>顶层命名空间  |
|  slam | bool  |  false |  Whether run a SLAM <br>是否运行SLAM |
|  map |  string |  empty |  Full path to map yaml file to load <br>地图yaml文件的绝对路径 |
| keepout_mask  | string  |  empty |  Full path to keepout mask yaml file to load <br>禁止通行区域yaml文件的绝对路径 |
|  speed_mask |  string | empty  |  Full path to speed mask yaml file to load <br>速度限制区域yaml文件的绝对路径 |
|  graph |  string | empty  | Path to the graph file to load <br>拓扑路网（导航图）的绝对路径 |
|  use_sim_time | bool  |  false |  Use simulation (Gazebo) clock if true<br>是否启用仿真（Gazebo）时钟 |
|  params_file |  string  | nav2_params.yaml  |  Full path to the ROS2 parameters file to use for all launched nodes <br>包含所有运行节点的ROS2参数配置文件的绝对路径 |
|  autostart |  bool | true  | Automatically startup the nav2 stack<br>是否自动启动nav2导航栈  |
|  use_composition |  bool |  true | Whether to use composed bringup <br>是否启用组件容器模式 |
|   use_intra_process_comms|  bool |  true | Whether to use intra process communications <br> |
|   container_name|  string  |  nav2_container |  the name of container that nodes will load in if use composition<br>组件容器名称 |
|  use_respawn | bool   |  false | Whether to respawn if a node crashes. Applied when composition is disabled<br>当服务节点意外崩溃推出时，是否由ROS2 Launch系统自动将其重新拉起来。与use_composition互斥，仅在非组合模式下有效。 |
|   log_level| string  |  info |  log level <br>日志等级|
|  use_localization | bool  | true  |  Whether to enable localization or not <br>是否启用定位|
|  serve_static_map | bool  | same as use_localization |  Whether to serve the static map <br> 是否启动map_server节点发布静态栅格地图，默认跟随use_localization的值 |
|  use_keepout_zones |  bool |  true |   Whether to enable keepout zones or not<br>是否加载禁行区域掩码图，在代价地图中生成虚拟墙或高代价区域，禁止或限制机器人驶入特定区域 |
|  use_speed_zones |  bool  |  true |  Whether to enable speed zones or not <br>是否加载限速区域，当机器人驶入指定区域时，自动通过/speed_limit话题下发最高速度限制 |

再来梳理几个隐性参数，这部分参数由代码自动产生，并添加到已有的参数清单中：
| 名称  | 类型  | 默认值  | 含义  |
| ------------ | ------------ | ------------ | ------------ |
|   node_names | list[string]  |  info |  需要管理的生命周期节点名称列表。排列顺序即为系统启动和激活的先后顺序|

## 2.2.子模块的启动流程
### 2.2.1.组件容器节点：`component_container`
Nav2支持两种运行模式：
- **组建化运行模式 Composition** ：基于ROS2的Composition机制，允许在运行时将多个独立的节点（组件）动态加载到同一个操作系统进程中执行，以此降低系统资源开销并实现高效的进程内通信；
- **独立进程运行模式 Standalone**：每个节点拥有独立的进程、DDS 参与者（Participant）和线程池，内存占用高；

`component_container`就是组件容器节点，本质就是一个宿主进程，承担进程入口、资源调度和通信底座的职责。为了支持**组件化运行**和**独立进程运行**两种模式，Nav2的子模块都提供了**动态库(插件)** 和 **可执行程序**两种版本的接口。使用哪一种模式运行由用户配置`use_composition`决定，默认为开启状态，默认节点名称为`nav2_container`。
### 2.1.2.生命周期管理节点：`nav2_lifecycle_manager`
Nav2依赖多个节点（导航栈节点）的协同工作的，而`nav2_lifecycle_manager`就是Nav2用于统一管理这些节点的，负责按严格顺序统一控制所有导航和服务器的生命周期状态转换并实时监控它们的状态。
关于Nav2生命周期管理节点的介绍可以参考另一篇文章：[Nav2生命周期管理节点: nav2_lifecycle_manager](https://www.cnblogs.com/nasupo/p/24039440 "Nav2生命周期管理节点: nav2_lifecycle_manager")

相关的代码主要在下面的函数中实现：
```python
def launch_lifecycle_manager(context) {...}
```
其工作内容是：
1. 函数首先根据launch参数确定了被管理的生命周期节点清单`node_names`，并将该清单作为字符串数组的形式添加到了已有的Nav2参数配置文件`nav2_params.yaml`中（同时还添加了`autostart`和`use_sim_time`参数）。
2. 然后，根据use_composition配置确定`nav2_lifecycle_manager`节点是组建化运行模式（  Composition）还是独立进程运行模式（Standalone），并返回创建`nav2_lifecycle_manager`节点的方法（注意不是启动）。

其中`node_names`包含了Nav2的所有核心导航栈功能模块，也就是后面要介绍的**感知定位相关模块、代价地图过滤模块以及核心规划控制模块**。
### 2.1.3.感知定位相关模块：`slam_launch.py`、`localization_launch.py`
感知定位模块提供了两种互斥的工作模式：
* 在线 SLAM 模式（slam_launch.py）
* 已知地图定位模式（localization_launch.py）

launch参数的`use_localization`、`slam`、`serve_static_map`的配置确定了最终使用那种工作模式，将三个参数的组合结果整理成真值表如下：
| use_localization | slam | serve_static_map | 涉及launch文件 | 涉及节点 | 工作模式 |
|---|---|---|---|---|---|
| false | 任意 | 任意 | localization_launch.py | 无 | 纯盲走、局部避障、或完全由外部系统接管 |
| true | false | false | localization_launch.py | - amcl| 地图由外部节点动态发布，Nav2 仅负责运行 AMCL 定位 |
| true | false | true | localization_launch.py | - amcl<br>- map_sever| 【最常用】加载已有静态地图进行已知环境导航 |
| true | true | 任意 | slam_launch.py | - slam_toolbox| 边建图边导航（Online SLAM） |

表格中的“涉及节点”，是指参与实现该“工作模式”的相关节点，其介绍如下：
* amcl: 基于粒子滤波的自适应蒙特卡洛定位
* map_server: 加载、保存及发布静态栅格地图
* slam_toolbox: 同步定位与建图（SLAM）及终身地图维护

### 2.1.4.代价地图过滤模块：`keepout_zone_launch.py`、`speed_zone_launch.py`
该模块为可选功能，分为两大功能：
- **禁行区（keepout_zone_launch.py）**：当 use_keepout_zones == True 时启动，加载禁行区掩码地图（keepout_mask），防止机器人进入特定区域。
- **限速区（speed_zone_launch.py）**：当 use_speed_zones == True 时启动，加载限速掩码地图（speed_mask），使机器人在特定区域自动降速。
### 2.1.5.核心规划控制模块：`navigation_launch.py`
该模块是整个导航栈的大脑，无条件启动。包括了加载规划器（Planner）、控制器（Controller）、行为树导航器（BT Navigator）、恢复行为（Behaviors）、平滑器（Smoother）等核心服务器。
