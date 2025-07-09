# 📊 PCB - Sensors

This section describes the sensors used in the robot and their integration (or decision not to integrate) with the custom PCB.

The robot uses the following sensors:

- 4 × Wheel encoders (one per wheel)  
- 1 × LIDAR  
- 2 × Cameras (one with integrated IMU)

---

## 🌀 Wheel Encoders

Each wheel has an **integrated encoder** that was purchased as part of the motor assembly. These encoders are essential for **odometry**, allowing the robot to estimate its position by tracking the wheel rotations.

- **Quantity**: 4 (1 per wheel)  
- **Power supply**: 5V  
- **Signal reading**: Handled by ESP32 #2  
- **Connection**: Directly wired to the ESP32, not via the PCB

> 🔧 *Encoders output pulse signals that the ESP32 counts and interprets to determine wheel movement.*

---

## 📡 LIDAR

Originally, the plan was to connect the LIDAR directly to the PCB for both power and communication.  
However, due to **time constraints** and the **complexity of integration**, it was decided to connect the LIDAR **directly to the computer** via USB.

### Reasons for direct PC connection:

- Easier power management via USB  
- Simplified serial communication  
- Avoids overloading the ESP32

> 📍 *The LIDAR is used for environment mapping and navigation.*

---

## 🎥 Cameras

The robot uses **two cameras**, both connected directly to the computer.

### 1. **ZED Camera**
- Used for **navigation and 3D perception**
- Contains a built-in **IMU**
- Supports advanced features like **plane detection** and **depth mapping**
- Provides input for SLAM and localization

### 2. **Manipulator Camera**
- Positioned near the manipulator arm
- Used for **object detection and recognition**
- Helps identify and grasp objects during task execution

> 💡 *Both cameras are handled entirely by the PC, without ESP32 or PCB involvement.*

---

## 📌 Summary

| Sensor         | Connected To   | Interface      | Notes                                 |
|----------------|----------------|----------------|----------------------------------------|
| Wheel Encoders | ESP32 #2       | Digital I/O    | Integrated with motors, 5V powered     |
| LIDAR          | Computer (USB) | Serial (USB)   | Was initially planned for PCB          |
| ZED Camera     | Computer (USB) | USB 3.0        | Used for navigation and 3D perception  |
| Manipulator Cam| Computer (USB) | USB            | Used for object detection              |
| IMU            | ZED Camera     | Internal       | Provides acceleration and orientation  |

---

