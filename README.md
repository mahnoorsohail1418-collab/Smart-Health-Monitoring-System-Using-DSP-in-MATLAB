# Smart Health Monitoring System Using Digital Signal Processing (DSP) in MATLAB

## Overview

This project implements a Smart Health Monitoring System in MATLAB for analyzing physiological signals including ECG, Respiration, and SpO₂. The system applies Digital Signal Processing (DSP) techniques to filter noisy signals, extract vital health parameters, and automatically assess patient health status.

The project demonstrates how biomedical signals can be processed to estimate Heart Rate, Breathing Rate, and Blood Oxygen Saturation (SpO₂), providing a foundation for modern healthcare monitoring systems.

---

## Features

* ECG signal analysis
* Respiration signal analysis
* SpO₂ signal monitoring
* Noise simulation and removal
* Digital filter design and implementation
* Heart Rate estimation using peak detection
* Breathing Rate estimation using peak detection
* FFT-based frequency analysis
* Automated health status classification
* Smart Health Report generation

---

## Signals Processed

### ECG Signal

Used to estimate Heart Rate (BPM).

### Respiration Signal

Used to calculate Breathing Rate (Breaths Per Minute).

### SpO₂ Signal

Used to monitor blood oxygen saturation levels.

---

## Noise Simulation

To simulate realistic healthcare monitoring conditions, noise is added to the signals.

### ECG Noise

* Random Gaussian noise
* 50 Hz power-line interference

### Respiration Noise

* Random Gaussian noise
* Low-level power-line interference

### SpO₂ Noise

* Random measurement noise

---

## Filter Design

### ECG Bandpass Filter

Removes baseline drift and high-frequency noise.

Specifications:

* Filter Type: Bandpass IIR
* Passband: 0.5 Hz – 40 Hz
* Filter Order: 4

### Respiration Bandpass Filter

Extracts respiration frequency components.

Specifications:

* Filter Type: Bandpass IIR
* Passband: 0.1 Hz – 0.8 Hz
* Filter Order: 4

### SpO₂ Low-Pass Filter

Smooths oxygen saturation measurements.

Specifications:

* Filter Type: Low-Pass IIR
* Cutoff Frequency: 0.5 Hz
* Filter Order: 4

---

## Signal Processing Workflow

1. Generate clean physiological signals
2. Add realistic noise components
3. Design digital filters
4. Filter ECG, Respiration, and SpO₂ signals
5. Extract Heart Rate using ECG peak detection
6. Extract Breathing Rate using respiration peak detection
7. Calculate average SpO₂ level
8. Perform FFT analysis
9. Classify patient condition
10. Generate Smart Health Report

---

## Health Status Classification

The system automatically classifies patient status into:

### NORMAL

* Heart Rate: 60–100 BPM
* Breathing Rate: 12–20 BPM
* SpO₂ ≥ 95%

### WARNING

Patient parameters are slightly outside normal ranges.

### CRITICAL

* Heart Rate < 50 BPM or > 120 BPM
* Breathing Rate < 10 BPM or > 24 BPM
* SpO₂ < 92%

---

## Visualizations

### Graph 1 – Time Domain Analysis

Comparison of noisy and filtered:

* ECG Signals
* Respiration Signals
* SpO₂ Signals

### Graph 2 – FFT Analysis

Frequency-domain comparison before and after filtering.

### Graph 3 – Heart Rate Detection

Peak detection on filtered ECG signal for BPM estimation.

### Graph 4 – Breathing Rate Detection

Peak detection on filtered respiration signal for breathing rate estimation.

### Graph 5 – Smart Health Report

Displays:

* Heart Rate
* Breathing Rate
* SpO₂ Level
* Patient Status

---

## MATLAB Functions Used

* designfilt()
* filtfilt()
* fft()
* findpeaks()
* mean()
* plot()
* subplot()
* fprintf()

---

## Applications

* Remote Patient Monitoring
* Biomedical Signal Processing
* Healthcare Analytics
* Wearable Health Devices
* Telemedicine Systems
* Medical Research and Education

---

## Technologies Used

* MATLAB
* Digital Signal Processing (DSP)
* Biomedical Signal Processing
* FFT Analysis
* Peak Detection Algorithms
* Digital Filter Design

---

## Author

Mahnoor Sohail

Signals and Systems Project
