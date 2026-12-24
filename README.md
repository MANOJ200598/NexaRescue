# NexaRescue – Smart Mine Safety & Autonomous Rescue System

## Project Overview

NexaRescue is an Edge-AI-powered smart mine safety and autonomous rescue system proposed for Smart India Hackathon 2026.

The system aims to improve underground mine safety through continuous worker monitoring, hazard detection, IMU-based localization and autonomous rover-assisted inspection.

## System Architecture

The project consists of four major modules:

### 1. Worker Safety Belt
- Monitors methane and CO gas levels.
- Measures temperature and humidity.
- Uses IMU and magnetometer for worker localization.
- Proposed fall detection and emergency SOS functionality.

### 2. Ground Substation
- Receives worker telemetry through LoRa.
- Monitors emergency alerts.
- Coordinates the proposed rescue rover deployment.
- Relays information to the surface control station.

### 3. Rescue Rover
- Proposed autonomous mine inspection rover.
- Environmental and gas monitoring.
- Camera-based inspection.
- Edge-AI-based processing.
- Obstacle detection and navigation.

### 4. Software and Localization
- IMU-based route estimation.
- 2D and 3D route mapping.
- Experimental dataset analysis.
- Proposed monitoring dashboard and simulation.

## Proposed Technologies

- CH32V203C6T6
- ESP32-S3
- ESP32-CAM
- Raspberry Pi 3B+
- SX1262 LoRa
- IMU and Magnetometer
- Gas, Temperature and Humidity Sensors
- TensorFlow Lite Micro
- Python and Embedded C/C++

## Repository Structure

```text
SIH/
├── README.md
├── SUB-station/
├── Worker-Safety-Belt/
├── Rescue-Rover/
└── Software/
    └── IMU-Localization/
```

## Development Status

The project is currently in the proposed design and development stage.

The repository contains project documentation, experimental datasets and simulation outputs. Hardware integration and physical prototype development are planned future activities.

## Team

Team Name: Nexcavate

Project: NexaRescue

Hackathon: Smart India Hackathon 2026

Problem Statement ID: SIH26039
