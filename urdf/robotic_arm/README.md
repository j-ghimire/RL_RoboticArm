# Robotic Arm (ROS2 URDF Package)

This repository contains a ROS2-compatible URDF model of a 3-DOF robotic arm designed for simulation, visualization, and research applications such as motion planning and reinforcement learning.

The current version includes the full arm structure but does not include a functional gripper.

---

## Features

- 3-DOF robotic arm model
- URDF-based kinematic structure
- Ready for ROS2 visualization (RViz2)
- Compatible with PyBullet simulation
- STL mesh integration for realistic rendering
- Modular link-joint architecture

---

## Robot Description

This robot consists of:
- Base rotation joint
- Shoulder joint
- Elbow joint

⚠️ Note: The gripper is currently not functional and is not part of the active kinematic chain.

---

## Project Structure

```plaintext
robotic_arm/
├── urdf/
│   └── robotic_arm.urdf
├── meshes/
│   ├── base_link.STL
│   ├── rotating_Link.STL
│   ├── upperarm_Link.STL
│   └── forearm_Link.STL
├── launch/
├── rviz/
├── package.xml
├── CMakeLists.txt
└── README.md
```

---

## Requirements

- ROS2 (Humble / Iron recommended)
- rviz2
- robot_state_publisher
- joint_state_publisher_gui

---

## Installation

Clone the repository into your ROS2 workspace:

```bash
cd ~/ros_spaces/gripper_ws/src
git clone <your-repository-url>
```

Build the workspace:

```bash
cd ~/ros_spaces/gripper_ws
colcon build
```

Source the setup file:

```bash
source install/setup.bash
```

---

## Running the Robot in RViz2

### 1. Launch robot state publisher

```bash
ros2 run robot_state_publisher robot_state_publisher \
--ros-args -p robot_description:="$(cat src/robotic_arm/urdf/robotic_arm.urdf)"
```

### 2. Launch joint state publisher GUI

```bash
ros2 run joint_state_publisher_gui joint_state_publisher_gui
```

### 3. Open RViz2
Source the terminal then run:

```bash
rviz2
```

Then:
- Add **RobotModel**
- Add **TF**
- Set fixed frame to `base_link`

---

## PyBullet Simulation (Optional)

This URDF can also be used in PyBullet for:
- Reinforcement learning
- Motion control experiments
- Grasping research (future gripper integration)

Example:

```python
import pybullet as p

p.connect(p.GUI)
robot_id = p.loadURDF("robotic_arm.urdf")
```

---

## Limitations

- No functional gripper (currently under development)
- No ROS2 control plugins integrated
- No Gazebo simulation configuration yet

---

## Future Work

- Add functional 2-finger gripper
- Integrate ROS2 Control
- Add MoveIt motion planning support
- Improve physics simulation in PyBullet
- Add Gazebo simulation support

---

## Author

Arjan Bista

---
