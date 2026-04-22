# Traffic Light Management System (PIC)

## Overview
Embedded traffic management system using PIC microcontrollers to control vehicle and pedestrian flow in real time.

The system integrates:
- Vehicle detection (PIR / ultrasonic sensors)
- Traffic light control
- Pedestrian crossing logic
- 7-segment display feedback

## Architecture
Sensors → Microcontroller → Control Logic → Traffic Lights

## Features
- Real-time vehicle detection (RC7 / RD7 inputs)
- Dynamic traffic priority handling
- Hardware-level control (PORTC / PORTD)
- Pedestrian crossing with button input
- Physical prototype implementation

## Hardware
- PIC16F877A microcontrollers
- PIR motion sensor
- Ultrasonic sensor (HC-SR04)
- LEDs (traffic lights)
- 7-segment display
- Breadboard prototype

## Notes
The system separates sensing and control across two microcontrollers to improve modularity and responsiveness.