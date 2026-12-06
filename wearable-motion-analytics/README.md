# Wearable Motion Analytics

**IMU-based step detection, sensor placement comparison and cross-participant validation**

An exploratory human-motion analysis project investigating how accelerometer placement and signal preprocessing influence step detection. The pipeline uses real synchronized wearable IMU recordings, interpretable peak detection, sensor-specific parameter selection and a held-out participant test.

## Key results

With parameters selected on Participant 0 and kept fixed for Participant 1, interval-based step detection achieved **96.60% F1 for the pocket sensor** and **94.52% F1 for the handheld sensor** on the held-out recording.

## Dataset

[SIMUL: Synchronized IMU Dataset of Walking People at Six Body Locations](https://simpleloc.github.io/SIMUL-dataset/) ([source repository](https://github.com/simpleLoc/SIMUL-dataset)). The dataset contains six synchronized IMUs sampled at 80 Hz. This project uses the left front pocket (IMU 3) and handheld (IMU 5) accelerometers from two recordings:

| Split | Participant directory | Recording | Samples | Reference steps |
|---|---|---|---:|---:|
| Calibration | 0 | `awindaRecording_20230425111726.csv` | 32,843 | 285 |
| Held-out test | 1 | `awindaRecording_20230418143812.csv` | 35,878 | 455 |

Reference intervals are derived from shoe-mounted IMU signals and manually corrected by the dataset authors. The original dataset is distributed under [CC BY-SA 4.0](https://github.com/simpleLoc/SIMUL-dataset/blob/master/LICENSE); raw recordings are not bundled here.

## Methodology

1. Inspect recording structure, missing values, duplicate rows and sampling intervals.
2. Compute the Euclidean norm of three-axis acceleration (including gravity).
3. Compare raw signals with centered moving-average smoothing.
4. Detect candidate steps using `scipy.signal.find_peaks`, constrained by peak prominence and minimum separation.
5. Match detections one-to-one to annotated step intervals, prioritizing the earliest-ending unmatched interval containing each peak. Convert source sample indices from one-based to zero-based indexing.
6. Evaluate event-level precision, recall and F1, alongside total-count error. Reference activity labels are not inputs to the step detector.
7. Select parameters by maximum F1 on Participant 0 (90 combinations per sensor), then apply them unchanged to Participant 1.

## Results

### Calibration recording: baseline vs. optimized detection

| Sensor | Configuration | TP | FP | FN | F1 |
|---|---|---:|---:|---:|---:|
| Pocket | Raw | 279 | 20 | 6 | 95.55% |
| Pocket | 5-sample average | 277 | 12 | 8 | 96.52% |
| Pocket | Optimized | 278 | 7 | 7 | 97.54% |
| Handheld | Raw | 281 | 120 | 4 | 81.92% |
| Handheld | 5-sample average | 279 | 92 | 6 | 85.06% |
| Handheld | Optimized | 267 | 19 | 18 | 93.52% |

The baseline uses prominence 1.5 m/s² and minimum separation 0.3 s. Optimization reduced handheld false positives from 92 to 19 relative to the smoothed baseline, at the cost of more missed steps.

### Selected parameters

| Sensor | Moving-average window (samples) | Prominence (m/s²) | Minimum separation (s) |
|---|---:|---:|---:|
| Pocket | 15 | 1.0 | 0.4 |
| Handheld | 21 | 1.5 | 0.4 |

### Held-out participant

| Sensor | TP | FP | FN | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|
| Pocket | 441 | 17 | 14 | 96.29% | 96.92% | 96.60% |
| Handheld | 414 | 7 | 41 | 98.34% | 90.99% | 94.52% |

The pocket detector achieved a stronger precision–recall balance in both recordings. The handheld detector maintained high F1 on the held-out recording, but its errors shifted toward missed steps rather than extra detections.

### Exploratory gait features

On a 45-second continuous walking segment (65–110 s, Participant 0), the optimized pocket detector yielded:

| Feature | Estimate |
|---|---:|
| Detected peaks | 74 |
| Mean inter-peak interval | 0.608 s |
| Inter-peak interval SD | 0.106 s |
| Cadence | 98.65 steps/min |
| Interval coefficient of variation | 17.35% |

These are detector-derived estimates, not independently validated gait timing measurements.

## Reproduce the analysis

Install dependencies in a Python environment:

```bash
python -m pip install -r requirements.txt
```

Open `exploration.ipynb` in VS Code with the Jupyter extension or launch Jupyter Notebook:

```bash
jupyter notebook exploration.ipynb
```

Select the Python environment with the installed dependencies and run all cells from top to bottom. Internet access is required to retrieve the source recordings and annotations from GitHub.

## Limitations and future work

- Only two recordings from two participants were analyzed; results cannot establish population-level performance.
- The interval-matching criterion measures event coverage, not exact foot-contact timing or temporal gait accuracy.
- The reference labels are themselves sensor-derived, rather than a force-platform gold standard.
- Optimized calibration scores are in-sample; only the second recording is a held-out test.
- The centered filter uses future samples, making the present implementation an offline analysis rather than a causal real-time detector.
- Minimum separation of 0.4 s limits the nominal detectable step rate to 150 steps/min; faster gait and running require further evaluation.
- Further work: multi-participant validation, activity-specific error analysis, event timing evaluation and adaptive parameters.

## AI Assistance and Author Contribution

ChatGPT was used throughout the project as a technical assistant for dataset selection, algorithm implementation support, code debugging, automated data retrieval via the GitHub REST API, and documentation.

My contribution included Python implementation, experimental design, exploratory data analysis, signal interpretation, hypothesis formulation, and evaluation of algorithm performance.

All reported numerical results were obtained by executing the notebook on real experimental data.

## Tools

Python · NumPy · pandas · SciPy · Matplotlib · Jupyter Notebook
