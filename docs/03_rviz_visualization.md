# RViz2 Visualization Documentation (ROS 2 Jazzy)

## 1. Installation and Setup
RViz2 is typically installed automatically with `ros-jazzy-desktop`.

```bash
# If missing, install it manually:
sudo apt install ros-jazzy-rviz2
```

## 2. Core Concepts
> [!IMPORTANT]
> **Gazebo is a SIMULATOR. RViz2 is a VISUALIZER.**
> Gazebo shows you physical reality (simulated). RViz2 shows you **what the robot's brain thinks is happening**.

*   **Fixed Frame**: The foundational coordinate frame for visualization. Usually `map` (if localizing) or `odom` (if driving blindly).
*   **TF Trees (Transforms)**: Trees of coordinate frames. The robot knows where the LiDAR is because `base_link` transforms into `laser_link`.
*   **Displays**: Plugins in RViz2 that subscribe to ROS 2 topics and render them graphically (e.g., rendering LiDAR dots, or Robot models).

## 3. How to Use & CLI Commands
Launch RViz2:
```bash
rviz2
```
To save the UI configuration so you don't have to rebuild it every time, go to `File -> Save Config As` and save it to `warehouse_bringup/rviz/nav2_default.rviz`. You can then launch it consistently:
```bash
rviz2 -d src/warehouse_bringup/rviz/nav2_default.rviz
```

### Critical RViz2 Displays for the AMR
When building the project, add these displays via the `Add` button (bottom left):

1.  **RobotModel**: Subscribes to `/robot_description`. Renders your URDF visually.
2.  **TF**: Uncheck "Show Names" to declutter. Ensures all joint frames are cleanly connected to `base_link`.
3.  **LaserScan**: Topic: `/scan`. Size: `0.05`. Shows red dots where obstacles are detected.
4.  **Map**: Topic: `/map`. Shows the 2D occupancy grid where White=Empty, Black=Wall, Grey=Unknown.
5.  **Map (Costmap Local & Global)**: Renders the inflated obstacle zones so you know why the robot is refusing to maneuver.
6.  **Path**: Displays the Global Planner route and Local Trajectory.

## 4. Role in the AMR Project
RViz2 is your primary **debugging tool**. 
If the robot crashes into a wall in Gazebo, you check RViz2.
*   Does RViz2 see a laser dot on the wall? (If no -> Sensor/Bridge configured incorrectly)
*   Does RViz2 see an inflated costmap around the wall? (If no -> Costmap configuration is broken)
*   Is the robot flying off the map in RViz2? (If yes -> Odometry or AMCL TF is broken).
