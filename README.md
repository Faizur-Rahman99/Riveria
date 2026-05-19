# Riveria

## IoT-Based Flood Monitoring & Alerting System

**Riveria** is an IoT-based flood monitoring and early warning system designed to monitor river water levels and alert authorities or registered users when water levels rise beyond safe thresholds.

The system uses sensors and real-time alert mechanisms including **LED indicators, buzzer alarms, SMS notifications, and email alerts** to help reduce flood-related damage and save lives.

---

## Project Objective

The purpose of this project is to continuously monitor river or dam water levels and classify them into different alert stages.

When water rises beyond predefined safety limits, the system automatically alerts users through:

- Visual LED indicators
- Audible buzzer warnings
- SMS notifications
- Email alerts

This helps provide early flood warnings and improve disaster preparedness.

---

## Social Impact

Flooding is one of the most destructive natural disasters, especially in flood-prone regions.

Riveria helps by:

- Providing early flood warnings
- Reducing environmental damage
- Improving public safety
- Supporting disaster management authorities
- Offering a low-cost and scalable monitoring solution

---

## Features

### Real-Time Water Level Monitoring
- Measures water level using **Ultrasonic Sensor (HC-SR04)**
- Displays water level percentage on **16x2 LCD display**

---

### Multi-Level Alert System

#### Green Alert (Safe Zone)
- Water at normal level
- Green LED turns on
- LCD shows normal status

---

#### Orange Alert (Warning Zone)
- Water level exceeds **55%**
- Orange LED turns on
- Buzzer sounds
- SMS and Email alerts sent

---

#### Red Alert (Danger Zone)
- Water level exceeds **80%**
- Red LED turns on
- Buzzer sounds twice
- Emergency SMS alerts sent
- LCD displays danger warning

---

### Notification System
- Automatic SMS alerts to authorities/users
- Email notifications for warning conditions

---

## Hardware Components

- Arduino UNO
- Ultrasonic Sensor (HC-SR04)
- GSM Module (SIM800L)
- 16x2 RGB Backlight LCD
- LEDs (Green, Orange, Red)
- Buzzer
- Breadboard
- Temperature Sensor
- Jumper Wires
- 9V Battery
- USB Cable

---

## Working Procedure

1. Ultrasonic sensor measures river water level.
2. Water level percentage is shown on LCD.
3. System compares water level with threshold values.
4. Appropriate alert level is triggered:
   - Green → Safe
   - Orange → Warning
   - Red → Danger
5. LEDs and buzzer activate.
6. SMS and email notifications are sent automatically.

---

## Technology Stack

### Hardware
- Arduino Uno
- Sensors and alert modules

### Software
- Arduino IDE
- Embedded C/C++

### Communication
- GSM module for SMS alerts
- Email notification integration

---

## Project Challenges

During development, the team initially planned to use a **Bolt IoT Wi-Fi Module**, but due to availability issues, it was replaced.

Challenges faced:
- Bolt device unavailable locally
- ESP8266 integration issues
- Uploading and connectivity errors

Final solution:
- Replaced with **GSM SIM800L module** for reliable SMS alerting

---

The additional cost was due to extra components and materials required during implementation.

---

## Future Improvements

- Cloud-based real-time dashboard
- Mobile app integration
- GPS-based flood location tracking
- Improved sensor accuracy
- Wireless IoT connectivity
- Government emergency response integration

---

## Project Goal

To create an affordable and reliable flood warning system that can help communities and authorities respond quickly to rising water levels and minimize disaster impact.

---

## License

This project is developed for academic and educational purposes.
