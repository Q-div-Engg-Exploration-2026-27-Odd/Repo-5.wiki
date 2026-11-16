## 6.1 Introduction 

Virtual Implementation

The virtual implementation phase focuses on developing a digital representation of the Scribble Bot to understand its structure, functionality, and overall operation before physical fabrication. The robot's mechanical components, electronic components, sensors, motors, and control system are modelled and integrated in a virtual environment.

This phase helps evaluate the arrangement of components, movement of the robot, wheel operation, sensor placement, and pen mechanism. It also allows the team to identify potential design issues, study subsystem interactions, and make necessary modifications before building the physical prototype.

The primary objective is to verify the proposed design, improve its functionality, and ensure that the Scribble Bot can accurately perform drawing and writing operations with minimal design errors.


## 6.2 2D Sketches 




## 6.3 3D IMPLEMENTATION 



## 6.4 Circuit Diagram

<img width="963" height="706" alt="image" src="https://github.com/user-attachments/assets/5cfa8025-c197-4d56-815b-bbfdd8fd32c0" />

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
