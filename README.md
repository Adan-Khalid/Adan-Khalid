# Adan Khalid

Electrical Engineering student at NUST CEME, Pakistan. I work on signal processing and machine learning: taking noisy real-world signals such as ECG, audio, radar and sensor data, and building systems that know when those signals can be trusted.

I like projects that can be checked: real data, a baseline to beat, honest limitations, and code that reproduces every result.

## Projects

### Radar

| Project | What it does | Result |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Adan-Khalid/fmcw-radar-pipeline/main/assets/social-preview.png" width="160" alt="MATLAB range-Doppler map and point cloud of a recorded radar frame, with the labelled pedestrian, cyclist and car"><br>[FMCW radar pipeline from raw ADC samples to a 3D point cloud](https://github.com/Adan-Khalid/fmcw-radar-pipeline) | Turns the raw samples of a 77 GHz TI radar chip into a point cloud of range, angle and speed, written in MATLAB and in Python and checked against each other, and repairs bursts of interference from other radars before detection | In MATLAB R2026b all 22 tests pass and a recorded frame gives 88 points, matched by Python on all 88; on two held-out days 96.0 % of moving road users get a radar point within 1 m (30.7 % by chance) |
| <img src="https://raw.githubusercontent.com/Adan-Khalid/radar-waveform-design/main/assets/social-preview.png" width="160" alt="Chart of detection loss against ADC bits for three code lengths, beside the project title"><br>[Radar Waveform Design and Matched Filtering: LFM, Phase-Coded and OFDM Pulses with Low-Bit ADC Analysis](https://github.com/Adan-Khalid/radar-waveform-design) | Compares five radar pulses at equal bandwidth and duration (sidelobes, Doppler tolerance, sidelobe filters and their SNR cost) and measures what a 1 to 4-bit ADC costs in detection, by Monte Carlo checked against theory | 3 bits cost 0.17 dB and 1 bit 2.34 dB of detection SNR (theory 0.17 and 1.96 dB); with a 13-chip code, 1 bit costs 5.4 dB |
| <img src="https://raw.githubusercontent.com/Adan-Khalid/cfar-vs-learned-detection/main/assets/social-preview.png" width="160" alt="Simulated radar map drawn as a 3D surface, with its eight true targets circled among the clutter spikes, beside the worst false-alarm rates of CA-CFAR and a small neural network"><br>[CFAR versus learned detection in radar clutter](https://github.com/Adan-Khalid/cfar-vs-learned-detection) | Compares six classic radar detectors (CFAR, constant false-alarm rate) with a small neural network in 14 kinds of simulated noise and clutter, written in MATLAB, with every threshold set on the same calibration maps | In simulation, the network's worst false-alarm rate was 2.54 times the design rate, against 30.4 times for the usual cell-averaging CFAR; in the spikiest clutter, at equal false-alarm rates, the network needed about 3 dB more signal |
| <img src="https://raw.githubusercontent.com/Adan-Khalid/mimo-radar-doa-calibration/main/assets/social-preview.png" width="160" alt="Chart of the probability of separating two targets against their separation for the angle FFT, ESPRIT and SBL, beside the project title"><br>[MIMO radar direction finding and calibration](https://github.com/Adan-Khalid/mimo-radar-doa-calibration) | Finds the direction of targets with an 8-antenna, 77 GHz car radar: six methods written in MATLAB, compared with the best accuracy theory allows, with corrections for moving targets, channel errors and a bumper | In simulation, maximum likelihood separates 79 % of target pairs 8° apart, against 3 % for the usual angle FFT; on recorded road scenes, SBL and ESPRIT separate 49 % of measured pairs 10° apart, against 7 %; for a single object no method was clearly better |
| <img src="https://raw.githubusercontent.com/Adan-Khalid/radar-perception-tracking/main/assets/social-preview.png" width="160" alt="Radar bird's-eye view with two tracks following a pedestrian and a cyclist at their labelled boxes"><br>[Pedestrians, cyclists and cars from one radar chip](https://github.com/Adan-Khalid/radar-perception-tracking) | Turns raw 77 GHz samples from a TI radar chip into tracked, classified road users: range, Doppler and angle FFTs, CFAR detection, a Kalman tracker that uses radial speed, and a per-track classifier | On a recording day held out until the end: identity kept over time (IDF1) 0.48 vs 0.33 for a nearest-neighbour baseline; right class for 15 of 18 tracks |

### Biomedical signals

| Project | What it does | Result |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Adan-Khalid/ecg-quality-beat-detection/main/assets/thumb.png" width="160" alt="25 hours of wearable ECG coloured by predicted quality"><br>[ECG signal quality and beat detection](https://github.com/Adan-Khalid/ecg-quality-beat-detection) | Labels each 10 s of wearable ECG as clean, QRS-only or unusable on people the model never saw, with a Pan-Tompkins detector written from the 1985 paper | Quality macro-F1 0.77 vs 0.63 for a rule-based baseline (leave-one-subject-out); Pan-Tompkins Se 99.68 %, +P 99.47 % on MIT-BIH |

## Tools

Python · MATLAB · NumPy · SciPy · Matplotlib · scikit-learn · PyTorch · Stone Soup · Rerun · WFDB · Streamlit · pytest · Git and GitHub Actions
