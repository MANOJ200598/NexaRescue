
# Worker Safety Belt – NexaRescue

## Overview

The Worker Safety Belt is an intelligent wearable safety monitoring system developed as part of NexaRescue – Edge-AI Powered Smart Mine Safety and Autonomous Rescue System for Smart India Hackathon 2026.

It continuously monitors underground miners' environmental conditions, movement and location to identify potential hazards and provide early emergency alerts to the ground substation.

## Key Features

- **Gas Monitoring:** Detects hazardous methane (CH₄) and carbon monoxide (CO) concentrations.
- **Temperature Monitoring:** Monitors surrounding temperature and humidity.
- **Fall Detection:** Identifies sudden falls and abnormal movement.
- **Inactivity Detection:** Detects prolonged immobility of workers.
- **Worker Localization:** Uses IMU and magnetometer sensors for location estimation in GPS-denied underground environments.
- **Wireless Communication:** Transmits sensor readings, location and emergency alerts using LoRa.
- **Emergency SOS:** Sends alerts to the ground substation when dangerous conditions are detected.

## Hardware Components

| Component | Purpose |
|---|---|
| CH32V203C6T6 | Sensor data acquisition and processing |
| SX1262 LoRa | Long-range wireless communication |
| IMU Sensor | Motion and fall detection |
| Magnetometer | Direction and localization assistance |
| CH₄ Gas Sensor | Methane detection |
| CO Gas Sensor | Carbon monoxide detection |
| Temperature Sensor | Temperature monitoring |
| Humidity Sensor | Humidity monitoring |

## System Architecture

The worker safety belt follows this data flow:

1. Environmental and motion sensors continuously collect data.
2. The CH32V203C6T6 microcontroller processes sensor readings.
3. IMU and magnetometer data assist in estimating worker movement and location.
4. The SX1262 LoRa module transmits the collected information to the ground substation.
5. Emergency conditions trigger an alert for the monitoring system.
6. The substation can initiate the autonomous rescue rover for further inspection.

## Working Principle

The belt continuously monitors the worker's surroundings and physical movement.

When abnormal conditions such as dangerous gas concentrations, excessive temperature, sudden falls or prolonged inactivity are detected, the system generates an emergency alert.

The worker's estimated location and sensor information are transmitted to the ground substation through LoRa communication.

This enables the surface monitoring station to identify potential emergencies and coordinate rescue operations.

## Underground Localization

Since GPS signals are unavailable inside underground mines, the system uses:

- Inertial Measurement Unit (IMU)
- Magnetometer
- Sensor-based dead reckoning

These sensors help estimate worker movement, direction and position over time.

## Communication

The SX1262 LoRa transceiver provides long-range, low-power wireless communication between the worker safety belt and the ground substation.

The communication system is designed to transmit:

- Worker sensor readings
- Estimated location
- Emergency alerts
- Worker movement information

## Project Objective

To improve underground mining safety through continuous environmental monitoring, worker movement tracking and early emergency detection, enabling faster and more informed rescue operations.



Project: NexaRescue  
Hackathon: Smart India Hackathon 2026  
Problem Statement ID:SIH26039  
Team: Nexcavate
