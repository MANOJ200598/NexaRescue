
# Edge-AI Powered Rescue Rover – NexaRescue

## Overview

The Rescue Rover is a proposed autonomous inspection and rescue-support subsystem of NexaRescue, developed for Smart India Hackathon 2026.

It is designed to enter hazardous or structurally unstable underground mine areas before human rescuers, collect environmental information and help identify trapped or injured workers.

Development Status: Proposed Design – Hardware Implementation Not Yet Started.

## Key Features

- Autonomous inspection of hazardous mine areas.
- Detection of toxic gases and temperature variations.
- Obstacle detection and avoidance.
- Camera-based environmental inspection.
- Optional thermal imaging for locating trapped workers.
- Live environmental data transmission to the surface station.
- Local data logging for backup.
- Edge-AI-based processing without depending on internet connectivity.

## Proposed Hardware Architecture

 Component              Intended Function 

 ESP32-S3               Main rover processing and control 
 ESP32-CAM              Camera and vision processing 
 CH32V203C6T6           Proposed auxiliary controller 
 Thermal Camera         Heat-based detection of trapped workers 
 Gas Sensors            Toxic gas detection 
 Temperature Sensor     Environmental monitoring 
 Obstacle Sensors       Obstacle detection 
 Motor Drivers          Rover movement control 
 SX1262 LoRa            Long-range communication 
 MicroSD Card           Local data storage 

## Hybrid Edge-AI Engine

The proposed rover uses a hybrid AI architecture.

**1. Local Edge AI**
- TensorFlow Lite Micro.
- Runs locally on the rover.
- Designed to remain operational without network connectivity.
- Supports obstacle avoidance and hazard classification.

**2. Cloud AI**
- Provides additional processing when network connectivity is available.
- Acts as an optional enhancement to local Edge AI.

## Working Principle

1. The rover enters a hazardous underground mine area for inspection.
2. Environmental sensors collect gas and temperature readings.
3. Cameras assist in visual inspection.
4. Obstacle sensors support navigation and obstacle avoidance.
5. Edge AI processes sensor and camera information locally.
6. Telemetry, hazard events and navigation data are stored on a microSD card.
7. SX1262 LoRa supports communication with the surface substation.
8. Inspection information helps rescue teams assess the situation and plan safer rescue operations.

## Communication and Monitoring

The rover is designed to communicate with the surface control station through LoRa.

A Raspberry Pi 3B+ at the surface acts as the main control unit and supports a real-time monitoring dashboard.

The system is intended to report:
- Environmental conditions.
- Gas concentration.
- Temperature readings.
- Navigation information.
- Hazard and inspection events.

## Future Development

- Rover chassis and mechanical assembly.
- Sensor integration.
- ESP32-S3 and ESP32-CAM firmware.
- Edge-AI model integration.
- Autonomous navigation and obstacle avoidance.
- LoRa communication testing.
- Surface dashboard integration.

---

project: NexaRescue  
Team:Nexcavate  
Hackathon: Smart India Hackathon 2026  
Problem Statement ID: SIH26039
