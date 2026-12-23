# IoT-Based Smart Medicine Transportation and Temperature Monitoring System

## Project Overview

This project focuses on developing an IoT-based smart transportation box for monitoring temperature-sensitive medicines and medical samples during transportation.

The system uses an ESP32 microcontroller, temperature sensor, Peltier cooling module, relay module and LoRa communication to support temperature monitoring and automated cooling.

## Objectives

- Monitor the internal temperature of the transportation box.
- Support automatic cooling based on temperature conditions.
- Transmit monitoring information using LoRa communication.
- Display temperature information through an IoT dashboard.
- Develop an affordable smart transportation solution.

## Technologies Used

| Component | Purpose |
|---|---|
| ESP32 | Main microcontroller |
| Peltier Module | Cooling |
| Temperature Sensor | Temperature measurement |
| Relay Module | Cooling control |
| LoRa | Wireless communication |
| IoT Dashboard | Data visualization |

## Key Features

- Real-time temperature monitoring
- Automated cooling control
- Wireless data transmission
- Remote monitoring dashboard

## System Workflow

1. The temperature sensor monitors the box's internal temperature.
2. The ESP32 reads the temperature information.
3. The cooling system is controlled through the relay module according to the configured conditions.
4. LoRa communication transmits monitoring data.
5. The IoT dashboard displays the available monitoring information.

## Repository Structure

- `ESP32/` – Microcontroller source code
- `Dashboard/` – Dashboard source files
- `Circuit-Diagram/` – Circuit diagrams
- `Images/` – Project prototype photographs
- `Documentation/` – Project report and supporting documents

## Hardware and Software Requirements

Add the exact hardware models, software versions and libraries used in the project here.

## Circuit Diagram

Add the actual circuit diagram inside the `Circuit-Diagram` folder.

## Project Images

Add photographs of the actual prototype and setup inside the `Images` folder.

## Future Improvements

- Data logging and historical temperature analysis
- Alerts when temperature moves outside configured limits
- Improved monitoring and reporting
- Further testing of communication reliability

## Important Note

This project is an engineering prototype. Its suitability for transporting actual medicines or medical samples requires appropriate validation, calibration and compliance testing.

## Contributors

Add the names of the actual project contributors here.

## Project Domain

Internet of Things (IoT) | Embedded Systems | Smart Healthcare | Wireless Communication
