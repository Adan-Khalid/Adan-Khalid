[All fields](../README.md)

# Robotics and control

Sensing only matters if the vehicle can act on it. These projects keep a drone on its path when the wind pushes, and let a robot work out where it is.

<img src="folder.webp" width="100%" alt="Open folder, Robotics and control, 2 public projects: a PX4 x500 drone model flying a figure of eight through a gust in simulation, its four motors against their thrust limit, a real robot finding its position from landmarks">

| Side | What I did | Result |
| --- | --- | --- |
| **Drone in wind** | PID, LQR and MPC fly the same fast figure of eight through a 9 m/s gust, on a model of the PX4 x500. Simulation only, 30 turbulence seeds | Worst push off the path for one gust, before tuning: MPC **0.135 m**, LQR 0.233 m, PID 0.329 m. With a better motor limiter the LQR reaches 0.133 m, so the MPC only beats plain clipping. [Code](https://github.com/Adan-Khalid/quadrotor-wind-tracking) |
| **Motor limits** | When planning around the thrust limit is worth the extra computing, with the same tuning budget for each controller | Tuned LQR and MPC tie at **0.082 m** for the same gust, PID 0.128 m. The MPC only helps once a motor runs out of thrust. [Code](https://github.com/Adan-Khalid/quadrotor-wind-tracking) |
| **Robot position** | Odometry from speed commands drifts; sightings of known landmarks pull it back. Tested on recordings of real robots | **0.143 m** median error on 10 real runs; odometry alone 3.75 m. [Code](https://github.com/Adan-Khalid/imu-ekf-localization) |
| **Smart cane** | NexaCane, my final-year project in a team of four: warns visually impaired people about obstacles | In progress. |

The electronics for a vehicle like this are in the [Electronics](../electronics) folder.

<sub>Drone model: PX4 x500, Rudis Laboratories, BSD-3-Clause. Photos: sky by Greg Zaal, grass by Rob Tuytel, Poly Haven, CC0. The flights are simulated, not flown there. Real robot recordings: UTIAS Multi-Robot Cooperative Localization and Mapping dataset (Leung et al., 2011).</sub>
