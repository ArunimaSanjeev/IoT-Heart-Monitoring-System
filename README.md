# IoT-Based Real-Time Heart Monitoring System

## Overview

This project implements a multi-layer health monitoring ecosystem that continuously measures ECG, heart rate, SpO₂, and motion data using embedded sensors and edge intelligence. The system is designed for remote cardiac health assessment and early anomaly detection through cloud-connected analytics and clinician dashboards.

## System Architecture

The architecture comprises the following layers:

1. **Body Sensors Layer** – Integrates ECG (ADS1292R), SpO₂ (MAX30102), and IMU (MPU6050) sensors.
2. **Primary Edge Module** – ESP32-S3 microcontroller performing real-time signal conditioning, QRS detection, and embedded ML inference.
3. **Local Actions and HMI Module** – OLED display, buzzer, and LED indicators for patient feedback and alerts.
4. **Networking and Gateway Module** – Secure Wi-Fi, BLE, and LTE communication using MQTT over TLS and HTTPS.
5. **Cloud and Backend Infrastructure** – TLS-enabled MQTT broker, time-series database, REST APIs, and federated learning server.
6. **Clinician Dashboard** – Real-time visualization of ECG waveforms, SpO₂ trends, and event-based alerts.
7. **Hospital and Research Node** – Enables local model fine-tuning, EMR integration, and compliance with data protection laws.

## Methodology

* Analog Front-End (AFE) Design
* Pan–Tompkins Algorithm
* Signal Conditioning and ML Inference
* Cloud Data Flow and Security Framework

## Features

* Real-time ECG and SpO₂ monitoring
* Embedded QRS detection and HRV analysis
* Secure IoT data transmission (TLS, AES-256)
* Cloud-based analytics and clinician dashboard
* Federated learning for privacy-preserving model updates
* OTA firmware updates and time synchronization

## Tech Stack

**Hardware:** ESP32-S3, ADS1292R, MAX30102, MPU6050
**Cloud:** EMQX MQTT Broker, InfluxDB, Flask/FastAPI, AWS S3
**Software:** C/C++, Python, TensorFlow Lite Micro, Android Studio
**Security:** TLS, AES-256, JWT, mTLS

## Setup

1. **Flash Firmware:**
   Upload code from `/firmware` to ESP32 using Arduino IDE or PlatformIO.
2. **Run Cloud Backend:**

   ```bash
   cd cloud/backend_api
   docker build -t health-backend .
   docker run -p 8080:8080 health-backend
   ```
3. **Connect Device:**
   Configure Wi-Fi, MQTT broker address, and API endpoints in `config.h`.
4. **View Dashboard:**
   Access clinician dashboard via browser or local web server.

## Demonstration

Include screenshots or photos:

* ECG waveform display
* Cloud dashboard view
* Device setup with sensors and display

## Future Enhancements

* Integration with hospital EMR systems
* Edge-based arrhythmia detection
* AI-driven adaptive alert thresholds
* Multi-patient cloud management
