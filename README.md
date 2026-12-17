# Anu Kumarakurup

**Robotics & controls engineer · New York**

I build electromechanical systems and test how they behave on the bench. I’m especially interested in the gap between a controller that works in simulation and one that works on hardware.

[Portfolio and video demos](https://anu-kumarakurup-robotics.mortyyy.chatgpt.site/) · [LinkedIn](https://www.linkedin.com/in/anukumararakurup/)

<p align="center">
  <a href="https://github.com/Anudamodaran7798/vision-tracking-gimbal"><img width="31%" src="https://raw.githubusercontent.com/Anudamodaran7798/vision-tracking-gimbal/main/preview.jpg" alt="Testing the Pixy2 gimbal with a yellow target"></a>
  <a href="https://github.com/Anudamodaran7798/humanoid-wind-study"><img width="31%" src="https://raw.githubusercontent.com/Anudamodaran7798/humanoid-wind-study/main/preview.jpg" alt="Wind forces on a simulated Unitree G1"></a>
  <a href="https://github.com/Anudamodaran7798/motionbridge"><img width="36%" src="https://raw.githubusercontent.com/Anudamodaran7798/motionbridge/main/preview.jpg" alt="MotionBridge tracking a reach during a game"></a>
</p>

## From the test bench

**[Vision-Tracking Gimbal](https://github.com/Anudamodaran7798/vision-tracking-gimbal)**  
The camera kept hunting around a stationary target. I traced the oscillation to the correction loop and gave it two thresholds. The mount starts correcting above 12 pixels of predicted error and stops below 5. The original Arduino sketch shows how the servo and stepper respond.

**[Humanoid Walking in Wind](https://github.com/Anudamodaran7798/humanoid-wind-study)**  
How much wind can a walking robot handle? In MuJoCo, the simulated G1 fell at a mean steady headwind of **14.6 m/s** with the pretrained policy and **21.9 m/s** with the wind-trained PPO policy. The Python script compares four directions under steady wind and gusts using our simulation data.

**[MotionBridge](https://github.com/Anudamodaran7798/motionbridge)**  
Our team built four games around arm movement and muscle effort. I integrated wearable sensor data from an ESP32 with the Jetson Orin Nano and game software. Try the offline Python replay to see how a muscle signal triggers an action and how the game handles a second signal during cooldown.

## More projects

| Project | Engineering question | Inside the repository |
| --- | --- | --- |
| [Pneumatic Stewart Platform](https://github.com/Anudamodaran7798/pneumatic-stewart-platform) | How can one of six pneumatic cylinders settle near its target? | [Arduino Uno sketch](https://github.com/Anudamodaran7798/pneumatic-stewart-platform/blob/main/FestoCylinder/FestoCylinder.ino), cylinder drawing and valve logic tests |
| [Ball-and-Beam Balancer](https://github.com/Anudamodaran7798/ball-and-beam-balancer) | How do you slow the ball before it overshoots? | [Arduino Mega sketch](https://github.com/Anudamodaran7798/ball-and-beam-balancer/blob/main/BallAndBeam/BallAndBeam.ino), sensor calibration and gain-scheduled PD tests |
| [RosPug Quadruped](https://github.com/Anudamodaran7798/rospug-quadruped) | Do the joint angles from Isaac Lab match the physical robot? | A worked calibration example using sample poses |
| [GuidePlay Smart Cane](https://github.com/Anudamodaran7798/guideplay-smart-cane) | How can a cane give immediate feedback during practice? | Original team firmware in C for four exercises |
| [OraLyptus](https://github.com/Anudamodaran7798/oralyptus) | How evenly does liquid move through a flexible patch? | Prototype notes and a flow calculation using synthetic water trials |
| [Desktop Robot Arm](https://github.com/Anudamodaran7798/desktop-robot-arm) | Where will the gripper land for a given set of joint angles? | An interactive concept drawing and forward kinematics in Python |

## Background

I’m finishing an MS in Robotics and Mechatronics at NYU Tandon, expected May 2027. I earned my BS in Mechanical Engineering at Hofstra University in 2025. I work in field instrumentation at Mueser Rutledge Consulting Engineers and previously served four years as a U.S. Marine Corps combat engineer and fire team leader.
