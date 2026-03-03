# Warehouse AMR Simulation

Welcome to the Warehouse Autonomous Mobile Robot (AMR) Simulation project! This repository contains a complete simulation stack for a warehouse robot built using **ROS 2 Jazzy Jalisco** and **Gazebo Harmonic**.

## Overview

This project provides a robust test-bed for developing, training, and testing navigation algorithms in a simulated warehouse environment. The simulation uses modern rendering techniques and physics engines to simulate realistic sensor data and robot kinematics.

### Key Features
*   **ROS 2 Jazzy Base**: Fully utilizes ROS 2 middleware and its component-oriented architecture.
*   **Gazebo Harmonic Simulation**: Modern SDF-based simulation environment representing a warehouse with narrow clearances and dynamic obstacles.
*   **Sensor Integration**: LiDAR and IMU simulation (`gz-sim-sensors-system`) via ROS-GZ Bridge.
*   **Differential Drive**: Kinematics handled via Gazebo's DiffDrive system (`gz-sim-diff-drive-system`).
*   **Nav2 Navigation & SLAM**: Implementation of mapping and autonomous navigation routines.
*   **RViz Visualization**: Real-time visualization of sensor data, maps, and robot state.
*   **Auto-Docking**: Algorithms and logic for autonomous robot docking behaviors.

## Documentation

Detailed documentation outlining the setup, core concepts, and subsystem implementations can be found in the `docs/` directory:

1.  [ROS 2 Jazzy Setup](docs/01_ros2_jazzy_setup.md): Installation, workspace setup, and core ROS 2 concepts.
2.  [Gazebo Simulation](docs/02_gazebo_simulation.md): Simulation setup, bridging topics, and Gazebo Harmonic features.
3.  [RViz Visualization](docs/03_rviz_visualization.md): Details on configuring and using RViz.
4.  [Nav2 and SLAM](docs/04_nav2_and_slam.md): Navigation stack and Simultaneous Localization and Mapping setups.
5.  [Auto Docking Explained](docs/05_auto_docking_explained.md): Implementation details of the auto-docking sequence.

## Prerequisites

*   **Operating System**: Ubuntu 24.04 (Noble Numbat)
*   **ROS Distribution**: ROS 2 Jazzy Jalisco
*   **Simulator**: Gazebo Harmonic (`ros-jazzy-ros-gz`)

Refer to the individual markdown files in `docs/` for specific installation steps and instructions on launching the nodes.
