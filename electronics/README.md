[All fields](../README.md)

# Electronics

The circuit board of a drone flight controller, designed from a blank page: every part chosen, the power supply worked out from datasheets, every connection routed.

<img src="folder.webp" width="100%" alt="Open folder, Electronics, 1 public project: a turning 3D view of a drone flight controller board, its power supply schematic, its four routed copper layers, and the sensor side">

| Side | What I did | Result | Project |
| --- | --- | --- | --- |
| **Schematic** | 113 parts in KiCad, compared pin by pin with a written circuit description | **0** electrical rule violations, 0 mismatches over 81 nets | [Drone flight controller](https://github.com/Adan-Khalid/drone-flight-controller) |
| **Board** | 36 x 36 mm, 4 layers, parts on both sides, every connection routed | **0** design rule violations, 0 unconnected items | [Drone flight controller](https://github.com/Adan-Khalid/drone-flight-controller) |
| **Power** | Designed for a nearly empty 2-cell up to a full 6-cell battery | **6.0 to 25.2 V** | [Drone flight controller](https://github.com/Adan-Khalid/drone-flight-controller) |
| **Simulation** | Battery sensing, sensor supply filter and motor signal, against the hand calculations | **10 of 10** checks agree | [Drone flight controller](https://github.com/Adan-Khalid/drone-flight-controller) |
| **Firmware** | ArduPilot Copter compiled for this board | **Builds**, using 86 % of the space for it | [Drone flight controller](https://github.com/Adan-Khalid/drone-flight-controller) |
| **Cost** | Priced part by part, assembly not included | **$51.78** per board, 94 parts of 45 types | [Drone flight controller](https://github.com/Adan-Khalid/drone-flight-controller) |

## Look closer

<p align="center">
<a href="https://github.com/Adan-Khalid/drone-flight-controller"><img src="board.webp" width="100%" alt="Drone flight controller: 113 parts on 4 copper layers, fully routed, 0 rule violations, designed, not built"></a>
</p>

The design is finished, but no board has been built or measured. The moving pictures are KiCad's 3D view and the board's own copper layers, not photos. The factory files are in [release v1.0.0](https://github.com/Adan-Khalid/drone-flight-controller/releases/tag/v1.0.0).
