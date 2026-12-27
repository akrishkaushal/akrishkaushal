# Krish Kaushal

**Robotics & AI undergraduate · Thapar Institute of Engineering and Technology, Patiala**

I work on feedback control for mobile robots. My current research interest is how a rehabilitation robot can tell when someone needs help completing a movement.

## Selected work

### Assist-as-needed elbow robot · Capstone proposal

Can a robot do less mechanical work while still helping a simulated forearm reach its target on time?

I plan to compare fixed and adaptive assistance in simulation, then on a bench rig. I’ll track completion rate, position error and the work supplied by the robot.

One test will deliberately interrupt the muscle signal (sEMG). The controller should fall back to angle and torque feedback without increasing assistance just because the signal disappeared.

### [Differential-drive AGV](https://github.com/akrishkaushal/AGV-CODE) · Arduino and C++

I’ve worked on wheel-speed control and odometry for a two-wheel robot. The Arduino converts linear and angular velocity commands into separate wheel targets. Each wheel has its own PID loop, and encoder readings feed a position and heading estimate.

<details>
<summary>How a turn becomes two wheel-speed targets</summary>

As an example, take a robot moving at 0.40 m/s and turning left at 1 rad/s. With a wheel spacing of 0.30 m, the speed adjustment on each side is 1 × 0.30 / 2 = 0.15 m/s.

| Left wheel | Right wheel |
| --- | --- |
| 0.40 − 0.15 = **0.25 m/s** | 0.40 + 0.15 = **0.55 m/s** |

To check the result, average the wheel speeds to recover 0.40 m/s. Divide their difference by the wheel spacing to recover 1 rad/s.

</details>

## Tools

- **Control and simulation** — Python, MATLAB, Simulink
- **Robotics and embedded systems** — ROS 2 Jazzy, RViz, Arduino, C++
- **Mechanical design** — SolidWorks

I’m looking for a **summer 2027 research internship** in robot control, assistive robotics or mobile robotics.
