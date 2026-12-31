[All fields](../README.md)

# Radar

My main field. These four projects follow one radar measurement from the transmitted pulse to a point on the map, on real 77 GHz recordings where they exist and in simulation where the truth has to be known.

<img src="folder.webp" width="100%" alt="Open folder, Radar, 4 public projects: range and speed map of a real recording, waveforms, targets in simulated clutter, two people told apart by direction, point clouds, repaired interference">

| Side | What I did | Result | Project |
| --- | --- | --- | --- |
| **Waveform** | LFM, Frank, P4, Barker and OFDM pulses, received with converters of only a few bits | 3 bits cost **0.17 dB**, 1 bit costs 2.34 dB (64-chip LFM, simulated) | [Waveform design](https://github.com/Adan-Khalid/radar-waveform-design) |
| **Range and speed** | The whole chain from raw samples to 3D points | **79.3 %** of 7,560 labelled positions of moving road users have a radar point within 0.5 m, on two held-out days. Standard chain 75.7 %; nine recordings are too few to be sure of the gain | [FMCW pipeline](https://github.com/Adan-Khalid/fmcw-radar-pipeline) |
| **Interference** | Finds and repairs samples hit by other radars, with simulated bursts added to real frames | Agreement with the clean frame rises from 0.313 to **0.637** (F1, at 40 dB) | [FMCW pipeline](https://github.com/Adan-Khalid/fmcw-radar-pipeline) |
| **Detection** | Classic CFAR detectors against a small neural network in spiky clutter | Worst false-alarm rate **2.54** times the design rate; CA-CFAR 30.4 times (simulated) | [CFAR against a neural network](https://github.com/Adan-Khalid/cfar-vs-learned-detection) |
| **Direction** | Two close objects separated with maximum likelihood, SBL and ESPRIT | SBL and ESPRIT separate **0.49** of measured pairs 10° apart; the usual angle FFT 0.07 | [MIMO direction finding](https://github.com/Adan-Khalid/mimo-radar-doa-calibration) |
| **Calibration** | A bumper in front of the antenna bends the measured angles | Angle error falls from 2.69° to **0.62°** (simulated, bumper tilted 5°) | [MIMO direction finding](https://github.com/Adan-Khalid/mimo-radar-doa-calibration) |

## Look closer

<p align="center">
<a href="https://github.com/Adan-Khalid/fmcw-radar-pipeline"><img src="fmcw.webp" width="49%" alt="FMCW radar pipeline: 79.3 % of labelled positions have a radar point within 0.5 m, standard chain 75.7 %"></a>
<a href="https://github.com/Adan-Khalid/mimo-radar-doa-calibration"><img src="mimo.webp" width="49%" alt="MIMO direction finding: 49 % of measured pairs 10 degrees apart told apart, angle FFT 7 %"></a>
<a href="https://github.com/Adan-Khalid/radar-waveform-design"><img src="waveforms.webp" width="49%" alt="Radar waveforms: 0.17 dB lost with a 3-bit converter on a 64-chip pulse"></a>
<a href="https://github.com/Adan-Khalid/cfar-vs-learned-detection"><img src="cfar.webp" width="49%" alt="CFAR against a neural network: worst false-alarm rate 2.54 times the design rate in simulated clutter, CA-CFAR 30.4 times"></a>
</p>

<sub>Radar and camera recordings: Gao et al., University of Washington, CC BY 4.0. Faces in the two-people scene are blurred.</sub>
