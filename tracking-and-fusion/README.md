[All fields](../README.md)

# Tracking and sensor fusion

One measurement is a guess. This folder is about combining many: following each object over time, and joining sensors that each drift in their own way.

<img src="folder.webp" width="100%" alt="Open folder, Tracking and sensor fusion, 1 public project and 2 in progress: a walker and a cyclist tracked on a real radar recording, a simulated robot path corrected by a filter, orientation from motion sensors, radar signatures of a person, a cyclist and a car">

| Side | What I did | Result | Project |
| --- | --- | --- | --- |
| **Detection** | Moving people and vehicles found in raw 77 GHz radar data | **0.889** found with OS-CFAR; CA-CFAR 0.878 | [Radar tracking](https://github.com/Adan-Khalid/radar-perception-tracking) |
| **Tracking** | A Kalman tracker that keeps one identity per object | Identity score (IDF1) **0.480**; nearest neighbour 0.325 | [Radar tracking](https://github.com/Adan-Khalid/radar-perception-tracking) |
| **Recognition** | Person, cyclist or car, from how the echo moves | Macro-F1 **0.821** on 18 tracks; from speed alone 0.749 | [Radar tracking](https://github.com/Adan-Khalid/radar-perception-tracking) |
| **Orientation** | Tilt of a handheld IMU from three filters, each set from noise measured on the still sensor | Tilt error **0.44°** with the tuned EKF; gyroscope alone 0.71° | [IMU and robot localization](https://github.com/Adan-Khalid/imu-ekf-localization) |
| **Position** | A real robot's position from its speed commands and sightings of known landmarks, in an extended Kalman filter | **0.143 m** median error on 10 real runs; odometry alone 3.75 m | [IMU and robot localization](https://github.com/Adan-Khalid/imu-ekf-localization) |
| **Knowing its own error** | Checking that the filter's stated uncertainty matches its real error (NEES) | **4.04** against 4 in simulation; 39.2 against 3 on real robots, so overconfident there | [IMU and robot localization](https://github.com/Adan-Khalid/imu-ekf-localization) |
| **Objects with a size** | Pedestrians, cyclists and cars tracked as areas, not single points | In progress, code not public yet. |  |

## Look closer

<p align="center">
<a href="https://github.com/Adan-Khalid/radar-perception-tracking"><img src="../hero.webp" width="100%" alt="A walker and a cyclist on a real road, drawn as night, with radar echoes glowing at their feet and my tracker giving distance and speed"></a>
</p>

The radar results come from one recording day kept back until the end. It has only five recordings, so the uncertainty is wide; the project README gives the intervals.

<sub>Radar and camera recordings: Gao et al., University of Washington, CC BY 4.0. Orientation: TUM VI dataset, CC BY 4.0. Robot runs: UTIAS MRCLAM (Leung et al., 2011).</sub>
