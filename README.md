# 🤖 ROS 2 SLAM & Autonomous Navigation using TurtleBot3

## 📌 Project Overview

This project demonstrates Simultaneous Localization and Mapping (SLAM) and Autonomous Navigation using TurtleBot3 in a Gazebo simulation with ROS 2 Humble.

The robot explores an unknown environment, creates a map in real time using Cartographer, saves the generated map, and autonomously navigates to user-defined goals using Navigation2 (Nav2).

---

## 📽️ Demo

A demonstration of SLAM, map generation, localization, and autonomous navigation is available here:

**Google Drive:** https://drive.google.com/file/d/1Lidy6b40JhvO7W3Y4DivppCwDN69rdFV/view?usp=drive_link


## 🚀 Features

- Real-time SLAM using Cartographer
- Autonomous Navigation using Navigation2
- Online localization with AMCL
- Occupancy Grid Map generation
- Map saving (.pgm and .yaml)
- Obstacle avoidance
- Goal-based autonomous navigation
- TurtleBot3 simulation in Gazebo
- RViz visualization

---

## 🛠 Technologies Used

- ROS 2 Humble
- Gazebo
- TurtleBot3 Burger
- Cartographer
- Navigation2 (Nav2)
- AMCL
- RViz2
- Ubuntu 22.04 (WSL2)

---

## 📂 Project Structure

```
ROS2-SLAM-Autonomous-Navigation/
│
├── maps/
│   ├── my_world.pgm
│   └── my_world.yaml
│
├── screenshots/
│
├── docs/
│
├── README.md
├── launch_commands.md
├── LICENSE
└── .gitignore
```

---

## ⚙️ System Workflow

```
Gazebo Simulation
        │
        ▼
TurtleBot3 + LiDAR
        │
        ▼
Cartographer (SLAM)
        │
        ▼
Occupancy Grid Map
        │
        ▼
Save Map (.pgm / .yaml)
        │
        ▼
Navigation2 (Nav2)
        │
        ▼
AMCL Localization
        │
        ▼
Global & Local Path Planning
        │
        ▼
Autonomous Navigation
```

---

## ▶️ How to Run

Refer to `launch_commands.md` for all launch commands.

---

## 📸 Results

- Successfully generated a map of the environment using Cartographer.
- Saved the generated map for future navigation.
- Localized the robot using AMCL.
- Performed autonomous navigation using Navigation2.
- Successfully reached user-defined navigation goals while avoiding obstacles.

---

## 🔮 Future Improvements

- Dynamic obstacle avoidance
- Multi-goal autonomous missions
- Integration with LLM-based mission planning
- Vision-based object detection
- Multi-robot navigation
- Real TurtleBot3 deployment

---

## 👨‍💻 Author

**Vaibhav V B**