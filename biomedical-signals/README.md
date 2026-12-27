[All fields](../README.md)

# Biomedical signals

A wearable heart sensor can record for more than a day, but movement spoils part of it. This project finds the heartbeats and says which parts of the recording can be trusted.

<img src="folder.webp" width="100%" alt="Open folder, Biomedical signals, 1 public project: a raw wearable ECG trace, 38.6 hours of one recording judged by the model and by experts, the steps that find each heartbeat, and examples of clean, usable and unusable signal">

| Side | What I did | Result | Project |
| --- | --- | --- | --- |
| **Heartbeats** | Two classic detectors written from scratch, scored on 48 MIT-BIH records | F1 **99.86 %** (Elgendi) and 99.58 % (Pan-Tompkins); library detector 99.55 % | [Wearable ECG quality](https://github.com/Adan-Khalid/ecg-quality-beat-detection) |
| **Signal quality** | Clean, usable or unusable, judged for people the model never saw | Macro-F1 **0.771**; rule-based method 0.634 | [Wearable ECG quality](https://github.com/Adan-Khalid/ecg-quality-beat-detection) |
| **Noise** | Leaving out the parts it does not trust, under heavy motion noise | Beat F1 rises from 0.814 to **0.910**, keeping 72 % of beats | [Wearable ECG quality](https://github.com/Adan-Khalid/ecg-quality-beat-detection) |
| **Motion sensor** | Does an accelerometer help on new people? | No consistent benefit, and the README says so | [Wearable ECG quality](https://github.com/Adan-Khalid/ecg-quality-beat-detection) |

## Look closer

<p align="center">
<a href="https://github.com/Adan-Khalid/ecg-quality-beat-detection"><img src="ecg.webp" width="49%" alt="Wearable ECG quality: 0.77 on unseen people, rules 0.63"></a>
</p>

Research and education only, not for diagnosis.

<sub>ECG recordings: BUT QDB (CC BY 4.0) and MIT-BIH Arrhythmia Database, PhysioNet.</sub>
