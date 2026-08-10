# UAV-Based Ammonia Gas Sensing Platform

![Status](https://img.shields.io/badge/Status-Completed-success)
![University](https://img.shields.io/badge/George%20Mason-University-green)
![Sponsor](https://img.shields.io/badge/Sponsored%20by-Micron%20Technology-blue)
![Embedded](https://img.shields.io/badge/Embedded-ESP32-orange)
![LoRa](https://img.shields.io/badge/Wireless-LoRa-red)

Senior Capstone Project developed at **George Mason University** in collaboration with **Micron Technology**.

The project delivers a modular UAV-mounted ammonia sensing platform capable of remotely detecting hazardous gas leaks in semiconductor manufacturing environments while transmitting real-time telemetry to a ground station.

---

# Project Overview

Semiconductor manufacturing facilities rely on hazardous process gases such as ammonia (NH₃). Traditional monitoring methods often require personnel to enter potentially dangerous areas or rely on expensive fixed monitoring systems.

This project developed a lightweight UAV payload capable of:

- detecting ammonia leaks
- transmitting live sensor data
- alerting operators in real time
- reducing worker exposure to hazardous environments

The final system is modular and can be mounted on multiple UAV platforms.

---

# My Contributions

As a member of the AeroSense Systems senior design team, I contributed to:

- Electrical system integration
- Embedded hardware implementation
- Sensor integration
- Data processing
- Prototype fabrication
- Hardware assembly
- System validation and testing

---

# System Architecture

The payload consists of:

- ESP32-S3 Heltec LoRa V3
- Amphenol SGX PS1-NH3-100-MOD ammonia sensor
- BD-05T02 micro vacuum pump
- LiPo battery
- Adafruit PowerBoost 1000C
- LoRa wireless communication
- Custom PETG 3D-printed enclosure

The payload continuously samples air through an active pumping system, improving measurement accuracy while reducing rotor downwash interference.

---

# Software

The embedded software provides:

- Sensor acquisition
- UART communication
- LoRa telemetry
- Threshold detection
- OLED status display
- Real-time monitoring

Ground station software includes:

- Python
- Flask
- Serial communication
- Interactive dashboard
- Live ammonia concentration graph
- RSSI monitoring

---

# Engineering Challenges

The project required solving several real-world engineering problems including:

- Rotor downwash mitigation
- Active airflow sampling
- Embedded power management
- Lightweight enclosure design
- LoRa wireless communication
- Sensor calibration
- Modular UAV integration

---

# Technologies

- Embedded C++
- Arduino
- ESP32
- Python
- Flask
- LoRa
- UART
- IoT
- CAD
- 3D Printing
- PETG
- Electronics Integration

---

# Results

✅ Functional UAV payload

✅ Real-time ammonia monitoring

✅ Wireless telemetry

✅ Ground station dashboard

✅ Laboratory validation

✅ UAV integration

✅ Senior Design demonstration

---

# Future Improvements

- Multi-gas detection
- Autonomous inspection missions
- AI-based anomaly detection
- Cloud telemetry
- Expanded industrial deployment

---

# Skills Demonstrated

- Embedded Systems
- Electrical Engineering
- Systems Integration
- UAV Systems
- IoT
- Sensor Integration
- Wireless Communication
- Mechanical Design
- Rapid Prototyping
- Engineering Testing
- Technical Documentation

---

# Sponsor

Micron Technology

Senior Capstone Project

George Mason University
