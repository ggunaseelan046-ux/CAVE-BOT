# CAVE BOT – Autonomous Cave Exploration Rover

## 📌 Project Overview

CAVE BOT is a robotics project designed to explore dark, narrow, and hazardous environments with minimal human intervention. The rover uses sensors to detect obstacles, navigate through confined spaces, and create a live map of its surroundings. It also includes a robotic arm for sample collection, helping reduce the need for humans to enter potentially dangerous areas.

The project won **First Prize at the Project Expo at Sri Ramakrishna Engineering College**.

## 🎯 Objectives

- Develop a rover for cave and tunnel exploration.
- Detect obstacles and navigate using sensor feedback.
- Identify blocked paths and perform basic recovery movements.
- Generate a live map showing the rover's path and detected obstacles.
- Use a robotic arm to collect samples during exploration.

## ⚙️ Hardware Components

- ESP32 NodeMCU
- DC geared motors
- DRV8833 motor driver
- TB6612FNG motor driver
- Ultrasonic distance sensor
- IR obstacle detection sensors
- Servo motors
- Robotic arm and gripper mechanism
- Battery power supply

## 💻 Software and Technologies

- Arduino IDE
- Embedded C/C++
- ESP32
- Wi-Fi communication
- HTML, CSS, and JavaScript
- WebServer for live monitoring and mapping

## 🔍 Key Features

### 1. Obstacle Detection
The ultrasonic sensor measures the distance to objects in front of the rover. IR sensors help detect obstacles around its path.

### 2. Autonomous Navigation
The ESP32 processes sensor readings to control the motors, avoid obstacles, and perform basic navigation and recovery movements.

### 3. Live Mapping
A web-based dashboard displays a grid map of the rover's movement, including the robot's current position, traveled path, and detected obstacles.

### 4. Robotic Arm for Sample Collection
A servo-controlled robotic arm with a gripper is designed to pick up samples during exploration.

### 5. Wireless Monitoring
The ESP32 hosts a local web server that allows the rover's map to be monitored through a web browser over Wi-Fi.

## 🧠 Working Principle

The ESP32 continuously reads the ultrasonic and IR sensor values and uses them to determine the rover's movement. The motor drivers control the four DC motors according to the navigation logic. As the rover moves, its position and detected obstacles are represented on a grid-based map served through the ESP32 web server. When a target sample is reached, the robotic arm can be operated to collect it.

## 🏆 Achievement

**First Prize – Project Expo, Sri Ramakrishna Engineering College**

## 🚀 Future Improvements

- SLAM-based mapping and localization
- Gas and environmental hazard detection
- Camera-based visual exploration
- Automated sample collection and return
- Remote monitoring and data logging
- Improved navigation for complex cave environments

## 👨‍💻 Project Information

**Project Name:** CAVE BOT – Autonomous Cave Exploration Rover  
**Controller:** ESP32 NodeMCU  
**Domain:** Robotics, Embedded Systems, IoT, and Autonomous Navigation

## 📄 License

This project is intended for educational and research purposes. Add a license if you want to specify how others may use, modify, or distribute the project.