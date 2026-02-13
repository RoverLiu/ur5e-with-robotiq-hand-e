# ur5e-with-robotiq-hand-e

A workspace to run a UR5e manipulator with a Robotiq Hand-E under ROS 2 Humble.
Created on Feb, 2026 by Dechuan.

## Overview

This repository contains ROS 2 packages and launch files to integrate an UR5e robot with a Robotiq Hand-E gripper. The README is organized for ROS 2 Humble users: first build instructions, then launch/run instructions.

## Requirements

- Ubuntu 22.04 LTS
- ROS 2 Humble Hawksbill
- Python 3.10 (system default on Ubuntu 22.04)
- `colcon` build tools
- Hardware: UR5e robot + Robotiq Hand-E

Optional but recommended:

- `rosdep` for installing dependencies
- `git` for source control

## Workspace layout

Place this repository inside a ROS 2 workspace (top-level folder containing `src/`). Example layout:

```
your_ws/
	├─ src/
	│   ├─ ur5e-with-robotiq-hand-e/   <- this repo
	│   └─ other_packages/
	└─ install/ build/ log/
```

## Build (ROS 2 Humble)

1. Install system dependencies (if you haven't already):

```bash
sudo apt update
sudo apt install -y python3-colcon-common-extensions python3-rosdep2 python3-vcstool
```

2. Initialize and update `rosdep` (one-time):

```bash
sudo rosdep init || true
rosdep update
```

3. From the workspace root (where `src/` lives), install ROS package dependencies and build:

```bash
cd /path/to/your_ws
rosdep install --from-paths src --ignore-src -r -y --rosdistro humble
colcon build --symlink-install
```

4. Follow the instruction ([here](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver/)) to install ur5e driver
```bash
sudo apt-get install ros-rolling-ur
```

5. Follow the instruction ([here](https://github.com/AGH-CEAI/robotiq_hande_driver)) to install robotiq hand e driver
```bash
cd /path/to/your_ws
source /opt/ros/humble/setup.bash
git clone git@github.com:AGH-CEAI/robotiq_hande_driver.git src/robotiq_hande_driver
vcs import src < src/robotiq_hande_driver/robotiq_hande_driver/robotiq_hande_driver.repos
colcon build --symlink-install
source ./install/local_setup.sh
```

6. Source the workspace in every new shell before running nodes/launch files:

```bash
source install/setup.bash
```

Notes:

- If you use `zsh` or `fish`, source the corresponding `install/setup.*` file.
- Use `--symlink-install` during development to avoid reinstalling python packages on every build.

## Launch / Run

The following subsections show typical ways to launch the arm and gripper

### Running Arm Control

To run an bringup node directly (for testing/development):

1. Launch the ros2 nodes
```bash
# Replace ur5e with one of ur3, ur3e, ur5, ur5e, ur7e, ur10, ur10e, ur12e, ur16e, ur8long, ur15, ur18, ur20, ur30
# Replace the IP address with the IP address of your actual robot / URSim
ros2 launch ur_robot_driver ur_control.launch.py ur_type:=ur5e robot_ip:=192.168.56.101
```

2. Run urcap on the arm pannel.

3. Move the arm:
```bash
ros2 action send_goal /joint_trajectory_controller/follow_joint_trajectory \
  control_msgs/action/FollowJointTrajectory \
  "{
    trajectory: {
      joint_names: [shoulder_pan_joint, shoulder_lift_joint, elbow_joint, wrist_1_joint, wrist_2_joint, wrist_3_joint],
      points: [
        {
          positions: [0.0, -1.57, 1.57, 0.0, 0.0, 1.57],
          velocities: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
          time_from_start: {sec: 5, nanosec: 0}
        }
      ]
    }
  }"
```

Notes:

- See [document](https://docs.universal-robots.com/Universal_Robots_ROS2_Documentation/doc/ur_robot_driver/ur_robot_driver/doc/usage/toc.html) on how to properly setup the Internet on your laptop and ur5e arm
- It is possible to have issue with ros_control, ros_controllers, and control_toolbox as they all used by ur5e controller package. You might need to install them from source and change to a specific version!

### Running Gripper Control

To run an bringup node directly (for testing/development):

1. Launch the ros2 nodes
```bash
# Replace ur5e with one of ur3, ur3e, ur5, ur5e, ur7e, ur10, ur10e, ur12e, ur16e, ur8long, ur15, ur18, ur20, ur30
# Replace the IP address with the IP address of your actual robot / URSim
ros2 launch robotiq_hande_driver gripper_controller_preview.launch.py use_fake_hardware:=false
```

2. Close the gripper:
```bash
ros2 action send_goal /gripper_action_controller/gripper_cmd control_msgs/action/GripperCommand \
"command:
  position: 0.0
  max_effort: 0.0
"
```

Notes:

- See [document](https://github.com/AGH-CEAI/robotiq_hande_driver?tab=readme-ov-file#modbus-rtu) on how to properly setup the usb port on your laptop. 

### Launch all together
Simulation
```bash
ros2 launch ur5e_robotiq_bringup ur5e_robotiq_bringup.launch.py \
    robot_ip:=192.168.1.102 \
    use_fake_hardware:=True \
    gripper_use_fake_hardware:=True \
    tty_port:=/dev/ttyUSB0 \
    launch_rviz:=false
```

Real hardware
```bash
ros2 launch ur5e_robotiq_bringup ur5e_robotiq_bringup.launch.py \
    robot_ip:=192.168.1.102 \
    use_fake_hardware:=false \
    gripper_use_fake_hardware:=false \
    tty_port:=/dev/ttyUSB0 \
    launch_rviz:=false
```

## Contributing

If you add packages or change launch files:

1. Add/modify files under `src/`.
2. Run `colcon build` from workspace root.
3. Submit pull requests with clear descriptions and testing notes.

## License
Apache-2.0