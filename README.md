# Smart Waste Collection Scheduling Based on Bin Fill Level Prediction

## Project Overview

This Final Year Project explores a smart waste-management approach that combines Internet of Things (IoT) monitoring with machine-learning-based fill-level prediction. The system is designed to monitor waste-bin conditions and provide predictive information that can support more informed collection planning.

This repository contains a **public, offline dashboard demonstration**. It uses illustrative sample records and does not connect to the original Firebase project, ESP32 device, or production services.

## Demonstration Features

- Dashboard overview of six sample waste bins.
- Fill-level classification: Normal (0–69%), Nearly Full (70–89%), and Full (90–100%).
- Sample six-hour prediction cards and collection priorities.
- Waste-bin monitoring table with search and status filters.
- Illustrative collection schedule and collection history.
- Sample alerts and feedback/report screens.
- Model evaluation summary and actual-versus-predicted visualisation.

> **Demo limitation:** Sample values are for interface demonstration only. Actions that would write to a database, upload photos, authenticate an administrator, or control a physical device are disabled.

## System Concept and Technologies

| Component | Technology | Role |
|---|---|---|
| Microcontroller | ESP32 | Reads sensor measurements for the physical prototype |
| Distance sensor | HC-SR04 ultrasonic sensor | Measures the distance from the sensor to the waste surface |
| Alert hardware | Passive buzzer | Provides audible alerts based on bin status |
| Machine learning | Random Forest Regression (Python / scikit-learn) | Estimates future bin fill level over a six-hour horizon |
| Data processing | Python, Pandas | Prepares and processes historical/synthetic training data |
| Cloud services in the original implementation | Firebase Authentication and Realtime Database; Firebase Storage for feedback images | Authentication, data synchronisation and image storage |
| Web interface | HTML, CSS, JavaScript | Presents monitoring, prediction and collection information |

The original system concept uses an ESP32 and ultrasonic sensor to obtain distance readings, derives a bin fill percentage, and makes readings and prediction records available to the web interface through Firebase. The Random Forest model is developed in Python and produces six-hour fill-level predictions. The public repository intentionally omits the live Firebase configuration and all device/backend source code.

## Machine Learning Evaluation

The dashboard displays the following recorded holdout evaluation results for the synthetic dataset used in model development:

| Metric | Result |
|---|---:|
| MAE | 1.3898 |
| MSE | 3.0092 |
| RMSE | 1.7347 |
| R² | 0.9943 |

The reported evaluation used 6,215 training records and 1,593 testing records. These results describe performance on the generated dataset and should not be interpreted as validated real-world performance.

## Run the Dashboard Locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Explore the navigation, sample bin readings, prediction cards, schedule, history, alerts and reports.

No Firebase account, database, Python environment, or ESP32 hardware is required to view this public demonstration.

## Repository Contents

```text
smart-waste-collection-system/
├── index.html
├── README.md
├── .gitignore
└── assets/
    └── actual_vs_predicted.png
```

## Privacy and Security

This repository excludes Firebase project identifiers and configuration, credentials, Wi-Fi details, database exports, private datasets, ESP32 firmware, Python training scripts, and any personal or operational records. The dashboard is disconnected from live cloud services and uses sample data only.

## Academic Project

**Project:** Smart Waste Collection Scheduling Based on Bin Fill Level Prediction  
**Project type:** Final Year Project (FYP)  
**Focus areas:** Internet of Things, Machine Learning, Predictive Analytics, and Web Development
