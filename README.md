# Microcontroller-Based Automatic Toll Gate Management System

 # Overview
This project presents a microcontroller-based automatic toll gate system using Arduino Uno, ultrasonic sensor (HC-SR04), and a servo motor. The system automates toll gate operations by detecting approaching vehicles and controlling gate movement accordingly.

 # Objective
To reduce manual intervention at toll booths and improve traffic flow using an embedded system solution.

# Components Used
- Arduino Uno (ATmega328P)
- HC-SR04 Ultrasonic Sensor
- Micro Servo Motor
- Breadboard
- Jumper Wires
- 5V Power Supply

# Working Principle
The ultrasonic sensor continuously measures the distance of objects. When a vehicle is detected within a predefined range (less than 50 cm), the Arduino processes the signal and rotates the servo motor to open the gate. After a 3-second delay, the gate automatically closes.

# Circuit Connections

### Ultrasonic Sensor (HC-SR04)
- VCC → Arduino 5V
- GND → Arduino GND
- TRIG → Digital Pin 3
- ECHO → Digital Pin 5

### Servo Motor
- Signal → Digital Pin 9
- VCC → Arduino 5V
- GND → Arduino GND

# 💡 Applications
- Highway Toll Booth Automation
- Parking Management Systems
- Residential Gate Automation
- Industrial Entry Control

# 📈 Outcome
The system successfully automates toll gate operations, improves traffic efficiency, and demonstrates real-time embedded system control.
