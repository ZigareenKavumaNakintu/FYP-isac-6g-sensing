
# ISAC Sensing for 6G: Using a Cell Tower as a Radar

## Overview

Investigating how future 6G networks can do more than connect devices. Through **Integrated Sensing and Communication (ISAC)**, wireless networks can sense and understand their surroundings by detecting movement, monitoring traffic and identifying environmental changes.

This project explores how **Artificial Intelligence (AI) and Machine Learning (ML)** can transform sensing data into actionable insights, helping future networks become more autonomous and adaptive.

The main objective is to investigate how cell tower sensing data can be used to detect object movement, estimate position and direction, and generate real-time insights.

**Areas of Interest:** Artificial Intelligence, Machine Learning, 5G/6G Networks, Wireless Sensing, Digital Twins and Simulation.

## Project Tasks

1. **Develop sensing algorithms:** Build algorithms and data models that transform sensing data into actionable indicators, including distance, direction, position, speed and detection reliability.
2. **Machine Learning:** Investigate ML models for object detection, distance estimation and beam prediction using radar and other sensing features.
3. **Proof of Concept (PoC):** Generate simulated ISAC data, model different environments and evaluate how sensing algorithms perform under different conditions.
4. **Generate insights:** Use sensing results to understand object movement and demonstrate how future 6G networks could make intelligent decisions.

## Dataset

This project uses the [DeepSense 6G Dataset – Scenario 9](https://www.deepsense6g.net/scenarios/Scenarios%201-9/scenario-9), which provides real-world multi-modal sensing and communication measurements.

The dataset contains:

- 5,964 synchronised frames across 136 vehicle passes.
- **Tower (Unit 1):** FMCW radar, 64-beam mmWave measurements, camera and 2D LiDAR.
- **Moving vehicle (Unit 2):** GPS measurements used as ground truth.
- **Camera annotations:** Bounding boxes identifying the tracked vehicle and additional objects.

The radar is a separate sensor used as a proxy for the sensing capabilities of a future 6G base station. Therefore, this dataset does not represent a complete ISAC system.

The original dataset is not included in this repository. It must be downloaded separately.

## Repository Structure

```text
.
├── README.md
├── requirements.txt
├── notebooks/
│   └── Data_Analysis.ipynb
├── data/
│   ├── scenario9_clean.csv
│   └── radar_features_v2.csv
└── results/
    └── figures/
```

- `notebooks/`: Data analysis, visualisation and experiments.
- `data/`: Cleaned datasets and extracted radar features.
- `results/`: Generated figures and experimental results.
- `requirements.txt`: Required Python libraries.

## Setup

Install the required dependencies:

```bash
pip install -r requirements.txt
```

The main libraries used include:

- NumPy
- Pandas
- SciPy
- Matplotlib
- Scikit-learn
- tqdm

Open the Jupyter notebooks in VS Code or Jupyter Notebook.

**Dataset configuration:**

Set the dataset location in the notebook:

```python
root = "path/to/Scenario9"
```

## Progress So Far

The initial dataset analysis and radar processing have been completed.

Key findings include:

- **Data preparation:** 5,964 frames checked and cleaned.
- **GPS ground truth:** Calibrated GPS measurements provide reliable vehicle position and direction references.
- **Beam analysis:** Vehicle angle strongly relates to the optimal mmWave beam (correlation of approximately -0.99).
- **Radar analysis:** Radar measurements provide useful information about vehicle distance and direction.
- **Radar reliability:** Approximately 87% of frames follow the expected radar phase-versus-direction relationship.
- **Radar processing:** Range-Doppler processing, clutter removal and target tracking have been investigated.
- **Baseline evaluation:** Initial radar-based distance, angle and position estimates have been compared against reference measurements.

## Limitations

- Only one road and one vehicle type are included.
- Vehicle speeds are relatively low.
- Only one main vehicle is tracked.
- Radar measurements contain occasional detection errors.
- The dataset uses a separate radar sensor rather than a true integrated sensing and communication system.

## Next Steps

- [ ] Complete radar feature extraction for all frames.
- [ ] Investigate radar-based distance, direction and speed estimation.
- [ ] Develop and evaluate machine learning models for distance estimation and beam prediction.
- [ ] Evaluate radar detection reliability and identify challenging scenarios.
- [ ] Compare machine learning results against existing baseline methods.
- [ ] Develop a simulation environment (digital twin) to generate ISAC sensing data.
- [ ] Simulate different traffic conditions, vehicle speeds and pedestrian movement.
- [ ] Evaluate how sensing algorithms perform in different environments.

## Acknowledgements

Data provided by the [DeepSense 6G project](https://www.deepsense6g.net/). Please follow the dataset's citation requirements.
