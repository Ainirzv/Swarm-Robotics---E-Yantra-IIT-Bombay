# Swarm Robotics Hackathon - E yantra IIT Bombay


This README summarizes all tasks completed during the Swarm Robotics Hackathon, covering setup, perception, homography, crate detection, pose estimation, robot control, and multi‑agent coordination.

---

## 🧩 **Task 1A – Workspace Setup & Simulation Launch**

You began by setting up the ROS2 workspace and launching the e-Yantra holonomic robot simulation.

### **Steps Completed:**

* Created and worked inside `hb_ws/src/`.
* Cloned the official holo-battalion repository:

  ```bash
  git clone https://github.com/eYantra-Robotics-Competition/eyrc-25-26-holo-battalion.git
  ```
* Built the workspace using `colcon build`.
* Sourced environment setup and launched the simulation:

  ```bash
  ros2 launch eyantrasim sim.launch.py
  ```

---

## 🧩 **Task 2A – Camera System, ArUco Detection & World Coordinate Mapping**

This task involved perception and environment understanding through computer vision.

### **Work Done:**

#### ✔ Initialised ROS2 camera node

* Subscribed to the camera topic.
* Integrated OpenCV's ArUco detector with correct marker parameters.

#### ✔ Detected Arena Corner Markers

* Identified corner markers with IDs: **1, 3, 7, 5**.

#### ✔ Created Pixel & World Matrices

* Extracted pixel coordinates & defined corresponding real‑world coordinates.

#### ✔ Computed Homography

* Used:

  ```python
  H, _ = cv2.findHomography(pixel_pts, world_pts)
  ```
* Enabled conversion from pixel → world coordinates.

#### ✔ Estimated Bot & Crate Positions

* For every marker: computed **(x, y, yaw)**.

#### ✔ Published Pose Data

Published detected poses on ROS topics:

* `/bot_pose`
* `/crate_pose`

Using custom message:

```python
poses_msg = Poses2D()
```

#### ✔ Installed all required dependencies

A full set of ROS2 control and Gazebo bridge packages were installed.

---

## 🧩 **Task 2A (Part 2) – Crate Detection, Approach & Gripping**

This task focused on robot actuation and manipulation.

### **Work Done:**

#### ✔ Subscribed to `/crate_pose` to get real‑time crate positions.

#### ✔ Controlled robot movement using `/bot_cmd`.

Each robot wheel (m1, m2, m3) was controlled individually.

#### ✔ Controlled robot arm (base + elbow) via the same command.

Example command:

```bash
ros2 topic pub /bot_cmd hb_interfaces/msg/BotCmdArray "{cmds: [{id: 0, m1: 0.5, m2: 0.5, m3: 0.5, base: 90.0, elbow: 90.0}]}"
```

#### ✔ Used link attacher service for picking/dropping crates:

Attach crate:

```bash
ros2 service call /attach_link linkattacher_msgs/srv/AttachLink '{...}'
```

Detach crate:

```bash
ros2 service call /detach_link linkattacher_msgs/srv/DetachLink '{...}'
```

---

## 🧩 **Task 2B – Multi‑Robot Coordination & Delivery System**

This was the multi‑agent swarm robotics task.

### **Objective:**

Three robots had to detect crates, classify them, pick 4 crates, and deliver them to the correct drop zones.

### **Crate Color Logic:**

```python
if i % 3 == 0 → Red
if i % 3 == 1 → Green
if i % 3 == 2 → Blue
```

### **Drop Zones:**

* **Red (D1)**: `x: 1020–1410, y: 1075–1355`
* **Green (D2)**: `x: 675–965, y: 1920–2115`
* **Blue (D3)**: `x: 1470–1762, y: 1920–2115`

### **Completed Functionalities:**

* Robots shared crate positions through `/crate_pose`.
* Divided crates among themselves.
* Navigated holonomically to distinct crates.
* Picked crates using link attach service.
* Delivered crates to their respective zones.
* Avoided conflict by coordinating via pose topics.

---

## 🧠 **Summary of Skills Demonstrated**

* ROS2 communication (topics, services, custom messages)
* Camera processing & ArUco marker detection
* Homography computation & world-frame mapping
* Holonomic robot motion planning
* Arm manipulation & gripping
* Swarm coordination logic
* Multi-agent task allocation & execution

---

