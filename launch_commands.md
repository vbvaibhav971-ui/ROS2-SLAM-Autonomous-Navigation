# Launch Commands

## 1. Launch Gazebo

```bash
source /opt/ros/humble/setup.bash

export TURTLEBOT3_MODEL=burger

ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

---

## 2. Teleoperate the Robot

```bash
source /opt/ros/humble/setup.bash

export TURTLEBOT3_MODEL=burger

ros2 run turtlebot3_teleop teleop_keyboard
```

---

## 3. Launch SLAM (Cartographer)

```bash
source /opt/ros/humble/setup.bash

export TURTLEBOT3_MODEL=burger

ros2 launch turtlebot3_cartographer cartographer.launch.py use_sim_time:=True
```

---

## 4. Save the Generated Map

```bash
source /opt/ros/humble/setup.bash

ros2 run nav2_map_server map_saver_cli -f ~/maps/my_world
```

---

## 5. Launch Autonomous Navigation

```bash
source /opt/ros/humble/setup.bash

export TURTLEBOT3_MODEL=burger

ros2 launch turtlebot3_navigation2 navigation2.launch.py \
map:=$HOME/maps/my_world.yaml use_sim_time:=True
```