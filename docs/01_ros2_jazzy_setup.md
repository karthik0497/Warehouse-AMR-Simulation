# ROS 2 Jazzy Documentation

## 1. Installation and Setup
ROS 2 Jazzy Jalisco is the LTS (Long Term Support) release intended for Ubuntu 24.04 (Noble Numbat).

```bash
# Set locale
locale  # check for UTF-8
sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

# Setup Sources
sudo apt install software-properties-common
sudo add-apt-repository universe
sudo apt update && sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

# Install ROS 2 Packages
sudo apt update
sudo apt install ros-jazzy-desktop
sudo apt install ros-dev-tools
```

### Environment Sourcing
Add the ROS 2 setup to your bashrc to access commands automatically:
```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

## 2. Core Concepts
*   **Workspace**: Directory where you build ROS 2 packages using `colcon`.
*   **Packages**: Organizational units for your code (C++ or Python).
*   **Nodes**: Executable processes. A robot system contains many nodes (e.g., sensor node, control node, planner node) running simultaneously.
*   **Topics**: Named buses over which nodes exchange messages. Topics use a Pub/Sub mechanism.
*   **Services**: Synchronous RPC (Remote Procedure Calls) for Request/Response patterns.
*   **Actions**: Asynchronous goals (e.g., "drive to coordinate") with continuous feedback streams.

## 3. How to Use & CLI Commands
### Workspace Creation
```bash
mkdir -p ~/warehouse_amr_ws/src
cd ~/warehouse_amr_ws/src
# Create a package
ros2 pkg create --build-type ament_cmake warehouse_bringup
cd ~/warehouse_amr_ws
colcon build --symlink-install
source install/setup.bash
```

### Essential Commands
*   `ros2 run <package> <node>`: Runs a single node.
*   `ros2 launch <package> <launch_file.py>`: Runs a launch file which starts multiple nodes.
*   `ros2 topic list`: Lists all active topics.
*   `ros2 topic echo /scan`: Prints messages published on a topic to terminal.
*   `ros2 node list`: Lists all active nodes.
*   `ros2 node info /controller_server`: Explains what an active node publishes/subscribes to.

## 4. Role in the AMR Project
ROS 2 acts as the **middleware** binding everything together. Your LiDAR plugin publishes to the `/scan` topic, Nav2 algorithms subscribe to `/scan`, then Nav2 publishes velocity commands `(geometry_msgs/Twist)` to `/cmd_vel`, which the Gazebo robot uses to move its simulated wheels.
