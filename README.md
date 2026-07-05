# Smart Parking Lot Monitoring System

## Overview
This repository contains the source code for a Smart Parking Lot Monitoring System developed using STM32 microcontroller and the STM32 HAL library.

The system monitors vehicle entry and exit, automatically counts the number of vehicles inside the parking lot, controls the barrier gate using a servo motor, displays information on an I2C LCD, and activates warning devices when the parking capacity is reached.

> Note: This repository contains the source code only and does not include the complete STM32CubeIDE project files or hardware design files.

---

## Features

- Vehicle entry/exit detection using infrared sensors
- Automatic vehicle counting
- Real-time display on 16x2 I2C LCD
- Servo motor control for automatic barrier gate
- Parking full warning using LED and buzzer
- Adjustable maximum parking capacity through push buttons
- Menu interface for changing parking capacity
- Debounce handling for buttons and sensors
- State-machine based vehicle detection algorithm

---

## Hardware Used

- STM32 Microcontroller
- Infrared Sensors (Entry & Exit)
- SG90 Servo Motor
- I2C LCD 16x2
- Active Buzzer
- LEDs
- Push Buttons

---

## Software Environment

- STM32CubeIDE
- STM32 HAL Library
- C Programming Language

---

## Main Functional Modules

- Vehicle counting
- Parking capacity management
- LCD display
- Servo barrier control
- Buzzer and LED warning
- Button menu interface

---

## Repository Structure

```
Giamsatbaigiuxe/
│
├── Giamsatbaigiuxe.txt      # Source code
└── README.md
```

---

## Notes

This repository is intended for educational and reference purposes.

Only the application source code is provided. Project configuration files, CubeMX configuration (*.ioc), external libraries, and hardware design files are not included.

---

## Author

Kha Bui
