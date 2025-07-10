# 🔋 PCB - Power

This section describes the power distribution and protection architecture of the robot, highlighting the circuits and components responsible for ensuring a safe, stable, and efficient power supply from the main battery.

It covers how power is:

- **Protected** against overcurrent and short circuits using dedicated **fuses**

- **Converted and regulated** to different voltage levels required by each subsystem through **Step-Down converters**

- **Distributed** to motor drivers, controllers, sensors, and other electronic modules

The objective is to guarantee consistent and reliable electrical power, reducing the risk of damage to critical components and improving the overall safety and performance of the robot. 

---

## 🔌GSA 4-R FUSE

To ensure reliable overcurrent protection, a GSA 4-R fuse is integrated into the power distribution circuit. It is positioned immediately downstream of the battery and upstream of Step-Down 2, which supplies regulated power to the encoders and motor drivers.

### Function:

The fuse acts as a protection device against overcurrent. It interrupts the electrical current when it exceeds a safe threshold, preventing damage to electronic components in cases of short circuits or overloads.

> 🔧 Choosing the correct fuse rating is essential.
A value too low may lead to unnecessary interruptions, while a value too high may fail to properly protect the components.

### Summary

| Item              | Specification                            |
|-------------------|------------------------------------------|
| Type              | GSA 4-R                                  |
| Nominal Current   | 4A                                       |
| Location          | Between the battery and Step-Down 2      |                        
| Function          | Overcurrent and short-circuit protection |

