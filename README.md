📦 Object Detection System (Arduino Based)
📌 Project Overview
The Object Detection System is an Arduino-based embedded system designed to detect the presence of objects using a distance sensor. The system identifies nearby objects and provides real-time alerts using LEDs and Serial Monitor output.
This project demonstrates practical implementation of sensor interfacing, distance measurement, and embedded system programming.
🎯 Objective
To design a simple and cost-effective object detection system that:
Detects objects within a defined distance range
Provides visual alerts
Displays real-time distance data on Serial Monitor
Demonstrates basic automation concepts
🛠️ Components Used
Arduino Uno
Ultrasonic Sensor (HC-SR04)
LED
220Ω Resistor
Breadboard
Jumper Wires
USB Cable
Flame sensor
⚙️ Working Principle
The ultrasonic sensor sends ultrasonic waves.
The waves reflect back after hitting an object.
Arduino calculates the time difference.
Distance is calculated using:
If object distance is below a threshold:
LED turns ON
Alert message appears on Serial Monitor
If no object nearby:
LED remains OFF

![Hardware Setup](![hardware](https://github.com/user-attachments/assets/44d85d2f-2a69-401b-ad88-2bc3ecde450b)
.jpg)
![Wiring](![circuit](https://github.com/user-attachments/assets/aa9487b6-992b-4e6b-b1a7-9f3b7b0384b4)
.jpg)
![Output](![serial monitor](https://github.com/user-attachments/assets/c9878785-4dcb-485a-b7e7-e5cb1b6a0714)
.jpg)
![Output](![processing output](https://github.com/user-attachments/assets/825af991-514f-414f-b1d7-8bf657226216)
.jpg)
