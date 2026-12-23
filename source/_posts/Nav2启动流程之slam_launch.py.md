---
title: Nav2启动流程之slam_launch.py
---
`slam_launch.py`主要启动了`map_saver_server`节点和`sync_slam_toolbox_node`节点：
- **`map_saver_server`**：用于保存地图到文件。它即支持通过命令行保存地图，也支持通过ROS2服务调用来保存地图。
- **`sync_slam_toolbox_node`**：位于`slam_toolbox` 官方包中的`online_sync_launch.py`，提供的在线同步建图功能，会阻塞并逐帧处理激光雷达扫描数据，保证建图精度。

## 1.`nav2_lifecycle_manager`管理节点
```python
def get_lifecycle_nodes(context):
    return ('map_saver',)
```
可以看到只有`map_saver_server`节点被`nav2_lifecycle_manager`接管，而`sync_slam_toolbox_node`节点是直接通过`online_sync_launch.py`启动的。因此我们要明确有关`sync_slam_toolbox_node`节点的几个要点：
- `sync_slam_toolbox_node`节点不受`nav2_lifecycle_manager`管理，由于其内部默认设置了参数`autostart:=True`，节点启动后会自动完成`configure -> activate`状态切换。`nav2_lifecycle_manager`无法对该节点实施任何的状态控制和监控。
- `sync_slam_toolbox_node`节点不受`use_composition`配置控制，始终作为一个独立的进程运行。
- `sync_slam_toolbox_node`节点需要通过常规的ROS2 DDS和其它节点（或容器模式下的`nav2_container`）进行交互。如：发布/map，map->odom的TF等交互。

## 2.`map_saver_server`节点
`map_saver_server`节点在Nav2的`nav2_map_server`包中定义。这个包还定义了：`map_server`节点、`map_io` 库；

下面的`GroupAction`描述了`map_saver_server`节点的相关启动信息：
```python
    start_map_server = GroupAction(
        actions=[
            PushROSNamespace(namespace),
            SetParameter('use_sim_time', use_sim_time),
            Node(
                package='nav2_map_server',
                executable='map_saver_server',
                output='screen',
                respawn=use_respawn,
                respawn_delay=2.0,
                arguments=['--ros-args', '--log-level', log_level],
                parameters=[configured_params],
            ),
        ]
    )
```
这里出现了一个`PushROSNamespace(...)`方法，这里简单介绍一下：`PushROSNamespace()`是 ROS2 Launch中用来为当前作用域内的所有节点和动作统一压入命名空间前缀的动作。在Nav2的启动文件中，它常配合`GroupAction`使用，实现多机器人隔离或模块化命名空间管理。它对`map_saver_server`的影响就是`map_saver_server`的节点名称会变为`/<namespace>/map_saver_server`，内部的相对话题（如果有的话）也会被加上`/<namespace>`前缀。这样就实现了节点名称隔离、话题隔离的目的。
`PushROSNamespace(...)`方法还支持嵌套叠加，如对一个节点名称为`node`的节点，见压入`namespace1`，再压入`namespace2`，那节点名称最终会变为：`/<namespace1>/<namespace2>/node`。

另外一个注意事项就是`map_saver_server`节点并没有根据`use_composition`配置提供组件容器运行模式，只有独立进程运行的模式。这或许是考虑到地图保存的功能使用频率较低的原因，觉得没有必要放到组件容器中来管理。毕竟组件组合主要是为了降低高频数据流的进程间通信的开销。`map_saver_server`节点平时完全空闲，只有在用户手动调用`/map_saver/save_map`的时候才工作一次，单独进程运行即省事由不影响性能。
## 3.`sync_slam_toolbox_node`节点
同样也用了一个`GroupAction()`启动`slam_toolbox`:
```python
    # If the provided param file doesn't have slam_toolbox params, we must remove the 'params_file'
    # LaunchConfiguration, or it will be passed automatically to slam_toolbox and will not load
    # the default file
    has_slam_toolbox_params = HasNodeParams(
        source_file=params_file, node_name='slam_toolbox'
    )

    start_slam_toolbox_cmd = GroupAction(

        actions=[
            PushROSNamespace(namespace),

            # Remapping required to have a slam session subscribe & publish in optional namespaces
            SetRemap(src='/scan', dst='scan'),
            SetRemap(src='/tf', dst='tf'),
            SetRemap(src='/tf_static', dst='tf_static'),
            SetRemap(src='/map', dst='map'),

            IncludeLaunchDescription(
                PythonLaunchDescriptionSource(slam_launch_file),
                launch_arguments={'use_sim_time': use_sim_time}.items(),
                condition=UnlessCondition(has_slam_toolbox_params),
            ),

            IncludeLaunchDescription(
                PythonLaunchDescriptionSource(slam_launch_file),
                launch_arguments={'use_sim_time': use_sim_time,
                                  'slam_params_file': params_file}.items(),
                condition=IfCondition(has_slam_toolbox_params),
            )
        ]
    )
```
首先使用`launch_ros.actions.SetRemap`方法，配合`PushROSNamespace()`把节点内部写死的全局绝对话题转换为受当前命名空间管理的相对话题，实现话题隔离。
然后就是`Include`对应的launch文件了，其中使用`has_slam_toolbox_params`判断Nav2配置文件中是否包含名称为`slam_toolbox`的配置项。如果有，则使用这份配置；如果没有，则使用`online_sync_launch.py`中定义的默认配置。