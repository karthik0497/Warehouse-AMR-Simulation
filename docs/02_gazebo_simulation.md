# Gazebo Harmonic Simulation Documentation

## 1. Installation and Setup
For ROS 2 Jazzy, **Gazebo Harmonic** (formerly Ignition Gazebo) is the recommended simulator. Gazebo Classic operates differently and is deprecated in Jazzy.

```bash
# Install Gazebo Harmonic and its ROS 2 bridge packages
sudo apt update
sudo apt install ros-jazzy-ros-gz
```
*Note: `ros-jazzy-ros-gz` usually pulls in the required Gazebo packages natively.*

## 2. Core Concepts
*   **Physics Engine**: Solves dynamics efficiently (gravity, friction, collisions).
*   **World Files (`.sdf`)**: Defines the environment. Contains lighting, static models (walls, tables), and physics parameters. Note that in modern Gazebo, `.sdf` is strictly used over `.world`.
*   **SDF vs URDF**: ROS 2 uses URDF for the robot description, and `ros_gz_sim` bridge converts and spawns the URDF into the SDF simulation environment.
*   **ROS-GZ Bridge**: In Gazebo Harmonic, topics do not automatically cross into ROS 2. You must run a `parameter_bridge` to link a Gazebo topic to a ROS 2 topic.

## 3. How to Use & Integration
### Spawning a Robot into Gazebo Harmonic
In ROS 2, `ros_gz_sim` provides the spawn functionality.
```python
# Typically inside a launch file
from launch_ros.actions import Node

spawn_entity = Node(
    package='ros_gz_sim',
    executable='create',
    arguments=[
        '-name', 'my_amr',
        '-topic', 'robot_description'
    ],
    output='screen'
)
```

### Essential Simulation Plugins
To build the AMR, modern Gazebo plugins are added inside the URDF `<gazebo>` tags:

1.  **DiffDrive (`gz-sim-diff-drive-system`)**: Subscribes to `/cmd_vel` to push torque into the joint wheels. Computes idealized odometry to `/odom`.
2.  **Sensors (`gz-sim-sensors-system`)**: Handles LiDAR rays and IMU metrics. 

You must bridge these signals in your launch file:
```bash
ros2 run ros_gz_bridge parameter_bridge /cmd_vel@geometry_msgs/msg/Twist]gz.msgs.Twist
ros2 run ros_gz_bridge parameter_bridge /scan@sensor_msgs/msg/LaserScan[gz.msgs.LaserScan
```

## 4. Role in the AMR Project
Gazebo provides the **test-bed**. This allows us to train, tune, and stress-test Nav2 without damaging a physical robot. You'll rely on Gazebo Harmonic to simulate narrow tight clearances and dynamic moving obstacles using its modern rendering pipeline.
