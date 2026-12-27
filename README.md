# Hi, I'm Agan 👋

**Automation & Robotics Engineer** · B.Tech, GGSIPU Delhi (2025) · Delhi NCR, India

I have worked with industrial robots and PLCs, and I now focus on software for autonomous mobile robots (AMRs): ROS 2, Gazebo and machine learning.

- **Now:** a research paper on camera-based navigation for a mobile robot
- **Before:** KUKA spot-welding robots as an intern at TATA Motors, a PLC and HMI project at Coronet Engineers, and electrical design at Marcos Engineers
- **Open to:** roles in robotics, automation and AI/ML

## Featured research: a robot that slows down when it can't trust its camera

[![The corridor in Gazebo, the robot's camera view in each zone, and the path it drove](https://raw.githubusercontent.com/Agan-123/cavn-ros2-gazebo/main/paper_outputs/fig_world.png)](https://github.com/Agan-123/cavn-ros2-gazebo)

**CAVN: Confidence-Aware Vision-Guided Navigation** · ROS 2 Jazzy, Gazebo Harmonic, TurtleBot3

- **Idea:** the robot scores its own camera view ten times a second, and sets its speed limit from that score and the free distance its lidar sees.
- **Built:** a speed governor, an A* path planner, a DWA local planner and a learned hazard model, running in a corridor with lit, dark and plain-walled zones and a moving obstacle.
- **Tested:** 50 simulated runs, 40 of them comparing four versions of the controller.
- **Found:** slowing down did not reduce contacts. For the three hand-designed controllers, every first contact came from outside the camera's view, so the paper calls for sensing to the sides and predicting how obstacles move.

[**Read the paper**](https://agan-123.github.io/cavn-ros2-gazebo/CAVN_Research_Paper.pdf) · [**Code and run logs**](https://github.com/Agan-123/cavn-ros2-gazebo)

## Also building: a delivery robot that watches out for people

[![A small blue robot in its simulated workplace, with shelves and an office](https://raw.githubusercontent.com/Agan-123/amr-delivery-robot/main/docs/simulation.png)](https://github.com/Agan-123/amr-delivery-robot)

**AMR delivery robot** · ROS 2 Jazzy, Nav2, Gazebo, YOLO, ESP32

- **In simulation:** it drives delivery rounds by itself, and slows down or stops when its camera sees a person.
- **Next:** a low-cost real robot. The ESP32 firmware and wiring are ready, and tested so far only against a pretend robot.

[**Code and guide**](https://github.com/Agan-123/amr-delivery-robot)

## Industrial work

| Project | Where |
|---|---|
| PLC and HMI automation for Delhi Jal Board | Coronet Engineers, 2025 |
| Robotic spot welding on the Body-in-White line (KUKA) | TATA Motors internship, 2025 |
| KUKA pick-and-place robot cell | AKGEC KUKA Training Centre, 2025 |

More on my [portfolio](https://agan-123.github.io).

## Tools

**Robotics:** ROS 2, Nav2, Gazebo, KUKA KRL, Ubuntu<br>
**Automation:** Schneider TM200 and TM221 PLCs, ladder logic, HMI, VFDs<br>
**Software and ML:** Python, OpenCV, NumPy, scikit-learn

## Contact

[Portfolio](https://agan-123.github.io) · [Resume](https://agan-123.github.io/Agan_Kumar_Singh_Resume.pdf) · [Email](mailto:agankumarsingh@gmail.com)
