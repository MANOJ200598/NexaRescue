# Worker Safety Belt – NexaRescue

## Overview

The Worker Safety Belt is a proposed subsystem of NexaRescue, an Edge-AI Powered Smart Mine Safety and Autonomous Rescue System developed for Smart India Hackathon 2026.

The proposed system aims to improve underground miner safety through continuous environmental monitoring, worker movement analysis and emergency alert generation.

Development Status: Proposed Design – Hardware Implementation Not Yet Started.

## Proposed Features

- Monitoring methane (CH₄) and carbon monoxide (CO) concentrations.
- Temperature and humidity monitoring.
- Worker fall and inactivity detection.
- IMU and magnetometer-based localization.
- Wireless communication with the ground substation using LoRa.
- Emergency alert generation.

## Proposed Hardware Architecture

| Component | Intended Function |
|---|---|
| CH32V203C6T6 | Sensor data acquisition and processing |
| SX1262 LoRa | Wireless communication |
| IMU | Motion and fall detection |
| Magnetometer | Direction estimation |
| Gas sensors | Hazardous gas monitoring |
| Temperature and humidity sensors | Environmental monitoring |

## Proposed Working Principle

1. Sensors collect environmental and motion-related data.
2. The microcontroller processes the collected information.
3. Worker movement and estimated location are analysed.
4. LoRa communication is planned to transmit data to the ground substation.
5. Abnormal conditions will trigger emergency alerts.

## Future Development

The hardware prototype, firmware development, sensor integration and communication testing are planned as future development activities.

---

Project:NexaRescue  
Team:Nexcavate  
Hackathon: Smart India Hackathon 2026  
Problem Statement ID: SIH26039
