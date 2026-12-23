---
title: Nav2启动流程之localization_launch.py
---
该launch文件主要启动了两个节点：
- `map_server`
- `amcl`

## 1.`nav2_lifecycle_manager`管理节点
```python
def get_lifecycle_nodes(context):
    lifecycle_nodes = []
    if LaunchConfigAsBool('serve_static_map').perform(context) == 'True':
        lifecycle_nodes.append('map_server')
    if LaunchConfigAsBool('use_localization').perform(context) == 'True':
        lifecycle_nodes.append('amcl')
    return tuple(lifecycle_nodes)
```
- `serve_static_map`为真时，才需要管理`map_server`节点；
- `use_localization`为真时，才需要管理`amcl`节点；

## 2.节点启动
这里贴出相关的代码，简单总结如下：
- 分别提供了独立进程运行`load_nodes`和组件容器运行`load_composable_nodes`两种模式的启动入口。
- `serve_static_map`和`use_localization`参数分别决定的是否拉起`map_server`和`amcl`节点。
- `map_server`节点的启动配置中，还加了一个`EqualsSubstitution`实现判断launch启动命令行中是否带`map`配置的逻辑，其目的是为了优先使用用户命令行方式给出的`map`参数。如果用户命令行没有指定`map`参数，就使用Nav2的`nav2_params.yaml`配置文件里指定的参数值。
```python

    load_nodes = GroupAction(
        condition=IfCondition(PythonExpression(['not ', use_composition])),
        actions=[
            PushROSNamespace(namespace),
            SetParameter('use_sim_time', use_sim_time),
            Node(
                condition=IfCondition(
                    AndSubstitution(
                        serve_static_map,
                        EqualsSubstitution(LaunchConfiguration('map'), ''),
                    )
                ),
                package='nav2_map_server',
                executable='map_server',
                name='map_server',
                output='screen',
                respawn=use_respawn,
                respawn_delay=2.0,
                parameters=[configured_params],
                arguments=['--ros-args', '--log-level', log_level],
                remappings=remappings,
            ),
            Node(
                condition=IfCondition(
                    AndSubstitution(
                        serve_static_map,
                        NotEqualsSubstitution(LaunchConfiguration('map'), ''),
                    )
                ),
                package='nav2_map_server',
                executable='map_server',
                name='map_server',
                output='screen',
                respawn=use_respawn,
                respawn_delay=2.0,
                parameters=[configured_params, {'yaml_filename': map_yaml_file}],
                arguments=['--ros-args', '--log-level', log_level],
                remappings=remappings,
            ),
            Node(
                condition=IfCondition(use_localization),
                package='nav2_amcl',
                executable='amcl',
                name='amcl',
                output='screen',
                respawn=use_respawn,
                respawn_delay=2.0,
                parameters=[configured_params],
                arguments=['--ros-args', '--log-level', log_level],
                remappings=remappings,
            ),
        ],
    )
    # LoadComposableNode for map server twice depending if we should use the
    # value of map from a CLI or launch default or user defined value in the
    # yaml configuration file. They are separated since the conditions
    # currently only work on the LoadComposableNodes commands and not on the
    # ComposableNode node function itself
    load_composable_nodes = GroupAction(
        condition=IfCondition(use_composition),
        actions=[
            PushROSNamespace(namespace),
            SetParameter('use_sim_time', use_sim_time),
            LoadComposableNodes(
                target_container=container_name_full,
                condition=IfCondition(
                    AndSubstitution(
                        serve_static_map,
                        EqualsSubstitution(LaunchConfiguration('map'), ''),
                    )
                ),
                composable_node_descriptions=[
                    ComposableNode(
                        package='nav2_map_server',
                        plugin='nav2_map_server::MapServer',
                        name='map_server',
                        parameters=[configured_params],
                        remappings=remappings,
                        extra_arguments=[{'use_intra_process_comms': use_intra_process_comms}],
                    ),
                ],
            ),
            LoadComposableNodes(
                target_container=container_name_full,
                condition=IfCondition(
                    AndSubstitution(
                        serve_static_map,
                        NotEqualsSubstitution(LaunchConfiguration('map'), ''),
                    )
                ),
                composable_node_descriptions=[
                    ComposableNode(
                        package='nav2_map_server',
                        plugin='nav2_map_server::MapServer',
                        name='map_server',
                        parameters=[
                            configured_params,
                            {'yaml_filename': map_yaml_file},
                        ],
                        remappings=remappings,
                        extra_arguments=[{'use_intra_process_comms': use_intra_process_comms}],
                    ),
                ],
            ),
            LoadComposableNodes(
                condition=IfCondition(use_localization),
                target_container=container_name_full,
                composable_node_descriptions=[
                    ComposableNode(
                        package='nav2_amcl',
                        plugin='nav2_amcl::AmclNode',
                        name='amcl',
                        parameters=[configured_params],
                        remappings=remappings,
                        extra_arguments=[{'use_intra_process_comms': use_intra_process_comms}],
                    ),
                ],
            ),
        ],
    )
```
