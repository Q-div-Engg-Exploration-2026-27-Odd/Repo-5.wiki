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

<img width="747" height="442" alt="Screenshot 2026-11-30 115511" src="https://github.com/user-attachments/assets/b7a20e89-3c1b-412f-9bf2-969bdcc2df33" />

<img width="825" height="757" alt="Screenshot 2026-11-30 115601" src="https://github.com/user-attachments/assets/d8163f98-7b03-461e-8106-8454592f9dbe" />

<img width="395" height="660" alt="Screenshot 2026-11-30 115618" src="https://github.com/user-attachments/assets/af9ae52e-0fef-48d7-b6f3-8fc403727173" />
<img width="1137" height="337" alt="Screenshot 2026-11-30 115537" src="https://github.com/user-attachments/assets/23b67bc0-5ccc-4fc4-b0ed-06b2ac332e81" />
<img width="1128" height="172" alt="Screenshot 2026-11-30 120323" src="https://github.com/user-attachments/assets/e056ed1b-2b1d-4d9f-ae6a-7841c81e7573" />

## 6.3 3D IMPLEMENTATION 

<img width="1356" height="693" alt="WhatsApp Image 2026-11-23 at 10 31 46 AM" src="https://github.com/user-attachments/assets/f7f04505-cd2c-4f1a-85d3-b14cab1403a2" />

<img width="330" height="344" alt="WhatsApp Image 2026-11-23 at 10 31 46 AM (1)" src="https://github.com/user-attachments/assets/0532644a-7429-479b-9f7e-958f468a7c22" />

<img width="768" height="466" alt="WhatsApp Image 2026-11-23 at 10 31 47 AM" src="https://github.com/user-attachments/assets/f747fe36-bd39-451a-a745-851edfca786a" />

<img width="859" height="475" alt="WhatsApp Image 2026-11-23 at 10 31 47 AM (1)" src="https://github.com/user-attachments/assets/ea27702a-9914-47af-bee9-b28bca3083c5" />

<img width="831" height="574" alt="WhatsApp Image 2026-11-23 at 10 31 48 AM" src="https://github.com/user-attachments/assets/66291e4a-be1a-446a-86fe-b98de5287878" />

<img width="1108" height="608" alt="WhatsApp Image 2026-11-23 at 10 31 48 AM (1)" src="https://github.com/user-attachments/assets/f5c338c4-1e42-43f3-bae9-5bb818eec992" />

<img width="404" height="351" alt="WhatsApp Image 2026-11-23 at 10 31 49 AM" src="https://github.com/user-attachments/assets/42c35ce1-0d73-4cb2-94c8-a8b4a3cf680b" />

<img width="408" height="357" alt="WhatsApp Image 2026-11-23 at 10 31 49 AM (1)" src="https://github.com/user-attachments/assets/db0fec49-aa6b-4e5e-93a8-b4bbb27f68a5" />

<img width="453" height="561" alt="WhatsApp Image 2026-11-23 at 10 31 50 AM" src="https://github.com/user-attachments/assets/b791404a-0cbf-495c-940b-35783febbc44" />

<img width="817" height="459" alt="WhatsApp Image 2026-11-23 at 10 31 50 AM (1)" src="https://github.com/user-attachments/assets/e041501a-f208-429f-b782-a2df73b83413" />

<img width="1002" height="548" alt="WhatsApp Image 2026-11-23 at 10 31 50 AM (2)" src="https://github.com/user-attachments/assets/39f3312d-0e7a-4ccc-927c-a440dafcd8e2" />

<img width="432" height="438" alt="WhatsApp Image 2026-11-23 at 10 31 51 AM" src="https://github.com/user-attachments/assets/63c71184-16a3-43ab-9be9-16c380acfcb3" />

<img width="1361" height="731" alt="Screenshot 2026-11-27 232523" src="https://github.com/user-attachments/assets/6711ff11-6357-4ce8-aaec-db55eefd1c65" />


## 6.4 Circuit Diagram

<img width="737" height="666" alt="image" src="https://github.com/user-attachments/assets/bad395de-a570-4fa8-b222-7398e06b895c" />



## Major Components

| Sl. No | Component | Quantity | Description |
|---:|---|:---:|---|
| 1 | ESP32 DOIT DevKit V1 | 1 | Main controller. Generates step/direction signals for both axes and the PWM signal for the pen servo |
| 2 | NEMA 17 bipolar stepper motor | 3 | Drives the X-axis and Y-axis. 1.8° step angle, 40–45 N·cm holding torque |
| 3 | Stepper motor driver (EasyDriver A3967 / A4988) | 3 | Converts ESP32 control signals into coil currents for each stepper motor |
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
