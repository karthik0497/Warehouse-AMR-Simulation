# Nav2 & SLAM Toolbox Documentation (Jazzy)

## 1. Installation
The Navigation stack and SLAM algorithms are highly optimized. We use pre-built binaries.

```bash
sudo apt install ros-jazzy-navigation2 ros-jazzy-nav2-bringup
sudo apt install ros-jazzy-slam-toolbox
```

## 2. SLAM Toolbox
**Simultaneous Localization And Mapping (SLAM)**
When a robot wakes up, it doesn't know where it is, and it doesn't have a map.
*   **Purpose**: Creates `map.yaml` and `map.pgm` by combining Odometry (`/odom`) and LiDAR (`/scan`).
*   **How to Use**:
    1. Launch Gazebo.
    2. Launch `slam_toolbox` in `async` mode.
    3. Run a teleop keyboard node.
    4. Drive the robot around the simulator manually.
    5. Save the map using the RViz SLAM panel or CLI command: 
       `ros2 run nav2_map_server map_saver_cli -f ~/map`

## 3. Nav2 (Navigation 2)
Nav2 is not a single node; it is an incredibly complex **Action Server** and **State Machine** managed by Behavior Trees.

### Core Components
*   **AMCL (Adaptive Monte Carlo Localization)**: Uses a particle filter. It scatters thousands of "guesses" of where the robot is across the map. As the LiDAR scans walls, it kills incorrect particles until it accurately localizes the robot against the static map.
*   **Global Planner (Smac / NavFn)**: Calculates the shortest, safest route from A to B across the entire map. (Like Google Maps).
*   **Costmap 2D**: 
    *   *Global Costmap*: Avoids known walls.
    *   *Local Costmap*: A scrolling 3x3m window around the robot. Subscribes to live LiDAR. Avoids sudden dynamic obstacles (e.g., humans walking in front of it).
*   **Local Planner (Controller / DWB / RPP)**: Generates raw velocities (`/cmd_vel`) to follow the Global Planner curve while respecting the maximum velocity/acceleration constraints of the robot. (Like the steering wheel).
*   **Recoveries**: If the robot is stuck, it triggers recoveries: `Spin`, `BackUp`, `Wait`.
*   **Behavior Trees (BT.CPP)**: An AI architecture that dictates logic flow (e.g., "Attempt to compute path. If blocked, Backup. If Backup fails, clear costmap. Attempt path again.")

## 4. Role in the AMR Project
This is the "Autonomy" in Autonomous Mobile Robot. You will spend roughly 50% of the project time tuning the Nav2 YAML configuration files. 

### Critical Tuning Factors for AMR:
1. **Robot Footprint**: Must match your URDF geometry so the robot doesn't clip corners.
2. **Inflation Radius**: How far from a wall should the robot start feeling "danger"?
3. **Controller Gains**: Determines how sharply or smoothly the robot attempts to trace the global path.
