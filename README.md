# Autonomous Warehouse Mobile Manipulator (ROS 2)
 
Mission software for a simulated mobile manipulator that autonomously picks up a box and delivers it across a warehouse. It was developed by **Nichita Tabacaru** and **Edouard Ruiz** for **KTH DD2410 (Introduction to Robotics)**, Assignment 5, in autumn 2026.
 
> **Source code:** the code is a course assignment solution, so it is kept in a private repository. Access is available on request: write to [nikita.tabacaru02@gmail.com](mailto:nikita.tabacaru02@gmail.com) with your GitHub username.
 
**Stack:** ROS 2 Jazzy · Nav2 · AMCL · py_trees · Gazebo Harmonic · Python
 
## The task
 
In a simulated warehouse, a TurtleBot 4 carrying a UFACTORY Lite6 arm has to:
 
1. undock from its charging dock,
2. navigate to a source shelf,
3. pick a box with a vacuum gripper,
4. carry it to a target shelf and place it,
5. return to the dock and dock again.
All three difficulty levels of the assignment were completed:
 
- **E:** the target shelf is close to the start, and the robot knows its exact pose.
- **C:** the target shelf is across the warehouse, which also contains a walking person.
- **A:** no ground-truth pose is available. The robot is placed anywhere on the map and must localize itself before starting the mission.
## Approach
 
**Behaviour tree.** The mission is a backward-chained behaviour tree built with `py_trees`. Every action is a postcondition / precondition / action unit: if the postcondition already holds, the action is skipped. Conditions are re-checked on every tick, so after a failure (for example an aborted navigation) the robot resumes from the actual state of the world instead of restarting. Conditions are answered only from what the robot senses or remembers doing (dock status, localization covariance, TF, gripper state), never from the simulator's ground truth.
 
**Navigation (Nav2).**
- Replaced the default MPPI controller with Regulated Pure Pursuit. On the lab machines MPPI would not drive forward along valid paths, while RPP is deterministic, never reverses and is light on CPU.
- Tightened the goal tolerance to 0.10 m, because the arm reaches the box with fixed joint angles relative to the robot.
- Handled the walking person with a larger local costmap, wider inflation, cost-regulated speed scaling and a collision-monitor slowdown zone.
**Global localization (grade A).** The robot spreads AMCL's particles over the whole map, then rotates in place until the pose covariance falls below a threshold. It then clears the costmaps, since obstacles marked while lost would be in the wrong place. AMCL is tuned with more particles, random-particle injection to recover from wrong convergence, and more frequent updates.
 
**Manipulation.** Arm poses are joint-space configurations obtained by inverse kinematics. Every navigation goal parks the robot at the same pose relative to its box, so the same joint angles work for every box. Gripper attach and detach are confirmed from the simulator instead of being assumed.
 
**Robust bring-up.** The simulation ran at 10–55 % of real time on the lab PCs, so the start-up was made independent of fixed delays:
- each stage of the launch sequence starts only when the previous one is observed ready;
- lifecycle nodes (map server, AMCL) are driven through their transitions by launch events;
- a watchdog in the mission node detects a stalled Nav2 start-up and finishes the lifecycle transitions itself.
## What was written
 
The course provided the simulation, the robot models and a skeleton package. Our solution consists of three files:
 
- **`mission_node.py`:** the behaviour tree and all mission logic (navigation, localization, docking, arm and gripper control).
- **`mission.launch.py`:** the bring-up of simulation, Nav2, AMCL, the map server and the arm controller.
- **`nav2_params.yaml`:** the Nav2 configuration, derived from the TurtleBot 4 defaults.
## Credits
 
Course skeleton and simulation setup by the DD2410 teaching staff ([IROB_Mobile_Robot_Project](https://github.com/Ikemura-kei/IROB_Mobile_Robot_Project)). The TurtleBot 4, Create 3 and UFACTORY Lite6 packages come from their upstream projects.
 
