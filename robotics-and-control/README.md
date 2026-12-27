[All fields](../README.md)

# Robotics and control

Sensing only matters if the vehicle can act on it. These projects keep a drone on its path when the wind pushes, and let a robot work out where it is.

<img src="folder.webp" width="100%" alt="Open folder, Robotics and control, 2 projects in progress: three controllers flying a simulated drone through one gust, motor thrust against its limit, a wind model, a real robot finding its position from landmarks">

| Side | What I do | Status |
| --- | --- | --- |
| **Drone in wind** | PID, LQR and MPC fly the same figure of eight through the same gust, on a model of the PX4 x500. Simulation only | In progress, code not public yet. |
| **Motor limits** | What each controller does when a motor has no thrust left to give | In progress, code not public yet. |
| **Robot position** | Odometry from speed commands drifts; sightings of known landmarks pull it back. Tested on recordings of real robots | **0.143 m** median error on 10 real runs; odometry alone 3.75 m. [Code](https://github.com/Adan-Khalid/imu-ekf-localization) |
| **Smart cane** | NexaCane, my final-year project in a team of four: warns visually impaired people about obstacles | In progress. |

The electronics for a vehicle like this are in the [Electronics](../electronics) folder.

<sub>Real robot recordings: UTIAS Multi-Robot Cooperative Localization and Mapping dataset (Leung et al., 2011).</sub>
