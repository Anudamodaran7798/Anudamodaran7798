### Hi, I'm Anu

I'm a mechanical engineer in New York, finishing an MS in Robotics and Mechatronics at NYU Tandon (May 2027). Before school I spent four years as a combat engineer in the Marine Corps. Right now I install and monitor field instruments for a geotechnical engineering firm. I'm passionate about learning more about robotics, especially physical AI and machine learning. I lean more towards the mechanical design side of things but have been very interested to learn more about the software and controls side of robotics. Currently using AI to accelerate learning by doing projects on top of the projects I am working on for school.

Each project README covers troubleshooting and tuning on real hardware and in simulation. 

[Portfolio with videos](https://anu-kumarakurup-robotics.mortyyy.chatgpt.site/) · [LinkedIn](https://www.linkedin.com/in/anukumararakurup/)

<p>
  <a href="https://github.com/Anudamodaran7798/ball-and-beam-balancer"><img src="https://raw.githubusercontent.com/Anudamodaran7798/ball-and-beam-balancer/main/demo.gif" height="200" alt="Ball-and-beam controller recovering after the ball is pushed"></a>
  <a href="https://github.com/Anudamodaran7798/vision-tracking-gimbal"><img src="https://raw.githubusercontent.com/Anudamodaran7798/vision-tracking-gimbal/main/demo.gif" height="200" alt="Pixy2 gimbal following a yellow target"></a>
</p>

**Start with these**

- [**Ball-and-beam balancer**](https://github.com/Anudamodaran7798/ball-and-beam-balancer): the ball kept overshooting the 70 mm target. Two sets of PD gains, gentler inside 50 mm, fixed most of it. Arduino Mega code included.
- [**Pneumatic Stewart platform**](https://github.com/Anudamodaran7798/pneumatic-stewart-platform): six Festo cylinders from my Hofstra senior design. I got closed-loop position control working on one cylinder using on/off valve commands.
- [**Vision-tracking gimbal**](https://github.com/Anudamodaran7798/vision-tracking-gimbal): the camera kept twitching even when the target sat still. Hysteresis fixed it: start correcting at 12 px off center, stop at 5.
- [**MotionBridge**](https://github.com/Anudamodaran7798/motionbridge): a team rehab project for stroke patients. I wired the ESP32 muscle and motion sensors into the Jetson so the games could react to them.
- [**Humanoid in wind**](https://github.com/Anudamodaran7798/humanoid-wind-study): how much wind can a simulated Unitree G1 take before it falls? About 14.6 m/s with the stock walking policy, 21.9 m/s after PPO training in wind.

The rest, including OraLyptus (honorable mention, 2025 NIH DEBUT Challenge) and a robot arm I'm building, is on the [portfolio](https://anu-kumarakurup-robotics.mortyyy.chatgpt.site/#projects).
