## 6.1 Introduction 

Virtual Implementation

The virtual implementation phase focuses on developing a hardware representation of the Scribble Bot to understand its structure, functionality, and overall operation before physical fabrication. The robot's mechanical components, electronic components, sensors, motors, and control system are modelled and integrated in a virtual environment.

This phase helps evaluate the arrangement of components, movement of the robot, wheel operation, sensor placement, and pen mechanism. It also allows the team to identify potential design issues, study subsystem interactions, and make necessary modifications before building the physical prototype.

The primary objective is to verify the proposed design, improve its functionality, and ensure that the Scribble Bot can accurately perform drawing and writing operations with minimal design errors.


## 6.2 2D Sketches 

<img width="424" height="352" alt="image" src="https://github.com/user-attachments/assets/2efbdd19-77b3-4c29-aa66-89b3bbb23369" />

<img width="426" height="135" alt="image" src="https://github.com/user-attachments/assets/a2a3bd44-b9d2-4896-85da-b5a2489a8f38" />

<img width="368" height="105" alt="image" src="https://github.com/user-attachments/assets/45ac2605-869e-4d9b-9acd-6c93f96ead2f" />

<img width="378" height="99" alt="image" src="https://github.com/user-attachments/assets/36c1ac8a-9ef6-4105-a958-d9c1d241f6de" />

<img width="494" height="398" alt="image" src="https://github.com/user-attachments/assets/a5a4b63d-f737-49fb-aee6-e07416ee37f4" />

<img width="299" height="337" alt="image" src="https://github.com/user-attachments/assets/65ec08ce-0f36-4623-bb0c-8fe811758973" />

<img width="840" height="1094" alt="image" src="https://github.com/user-attachments/assets/9cb26f8d-21de-4875-932a-4cb8c57bb2b0" />




## 6.3 3D IMPLEMENTATION 

<img width="1199" height="590" alt="image" src="https://github.com/user-attachments/assets/bfe2b71a-89c2-435f-ad1c-9a1464981fce" />

<img width="1187" height="664" alt="image" src="https://github.com/user-attachments/assets/eff21bb5-891d-4ef0-a172-03961b34e13d" />

<img width="1045" height="676" alt="image" src="https://github.com/user-attachments/assets/0c639569-bb4b-4289-92b8-66e2a72b42ac" />

<img width="1135" height="702" alt="image" src="https://github.com/user-attachments/assets/a684669f-4a46-451b-867d-8eef62828b6c" />

<img width="1177" height="495" alt="image" src="https://github.com/user-attachments/assets/637733c6-3a40-4daf-b8ba-5a22c4f11d2f" />

<img width="1298" height="653" alt="image" src="https://github.com/user-attachments/assets/c4d4c795-f501-4716-a03d-feae71170e12" />


<img width="1114" height="597" alt="image" src="https://github.com/user-attachments/assets/2900a289-30e4-4319-be73-69e215548966" />


## 6.4 Circuit Diagram

<img width="737" height="666" alt="image" src="https://github.com/user-attachments/assets/bad395de-a570-4fa8-b222-7398e06b895c" />



## Major Components

| Sl. No | Component | Quantity | Description |
|---:|---|:---:|---|
| 1 | ESP32 DOIT DevKit V1 | 1 | Main controller. Generates step/direction signals for both axes and the PWM signal for the pen servo |
| 2 | NEMA 17 bipolar stepper motor | 2 | Drives the X-axis and Y-axis. 1.8° step angle, 40–45 N·cm holding torque |
| 3 | Stepper motor driver (EasyDriver A3967 / A4988) | 2 | Converts ESP32 control signals into coil currents for each stepper motor |
| 4 | MG90S servo motor | 1 | Lifts and lowers the pen (pen up / pen down) |
| 5 | 12 V DC power supply | 1 | Powers the stepper motors and drivers |
| 6 | L7805 voltage regulator with capacitor | 1 | Provides a regulated 5 V supply for the logic and servo, with filtering |
| 7 | Limit switches (micro switches) | 2 | Detect end of travel and set the home position for the X and Y axes |
| 8 | GT2 belt and pulley set | 2 sets | Converts motor rotation into linear motion of the gantry |
| 9 | Smooth rods with linear bearings | As required | Guide the X and Y gantry for smooth, low-friction movement |
| 10 | Aluminium extrusion frame with base board | 1 | Rigid structure that holds the motors, rods, belts and drawing surface |

## 6.5 FLOW CHART 

<img width="1054" height="1409" alt="image" src="https://github.com/user-attachments/assets/9854e4e7-70d2-42ab-941e-e976448039de" />



## 6.6 SUMMARY 

## Summary

### Virtual Implementation Summary

The virtual implementation of our Scribble Bot (XY plotter) combines a parametric 3D mechanical assembly with an electronic control architecture to validate motion, clearances, and power budgets prior to physical fabrication.

- **3D CAD & Mechanical Modeling:** Modeled in Onshape, the mechanical system uses two independent axes: an X-axis gantry carrying the pen carriage and a Y-axis gantry, both guided by smooth rods with linear bearings on an aluminium extrusion frame. Each axis is driven by a GT2 belt-and-pulley mechanism, while a servo-actuated pen holder lifts and lowers the pen over the drawing surface.

- **Actuator & Dynamic Verification:** Based on an assumed belt resistance of 5 N and a drawing speed of 25 mm/s (positioning speed 50 mm/s), the mechanical power at the belt was calculated as 0.125 W, or 0.375 W after applying a safety factor of 3. Two NEMA 17 bipolar stepper motors (1.8° step angle, 40–45 N·cm holding torque) were selected to drive the X and Y axes at roughly 37.5 RPM at drawing speed. An MG90S metal gear servo (1.8 kg·cm stall torque at 4.8 V) was selected for pen lifting.

- **Control & Power Simulation:** The electronic system is built around an ESP32 DOIT DevKit V1 microcontroller that sends step and direction signals to two EasyDriver A3967 stepper drivers (A4988 or equivalent) and a PWM signal to the pen servo. Two limit switches provide homing for the X and Y axes. The motors are powered from a 12 V DC supply, and an L7805 regulator with a filter capacitor provides the 5 V rail for the logic and servo. Final torque and performance will be verified after measuring the actual gantry weight and testing the completed mechanism.
