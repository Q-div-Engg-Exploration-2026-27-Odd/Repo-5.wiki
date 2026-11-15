## 5. Design Objectives – Pugh Chart

| Design Objectives | Weight | Design 1 | Design 2 | Design 3 | Design 4 |
|---|---:|:---:|:---:|:---:|:---:|
| Ease of Use | 5 | + | - | Datum | + |
| Portability | 6 | - | - | Datum | - |
| Use of Standard Components | 4 | 0 | + | Datum | + |
| Cost | 3 | + | - | Datum | + |
| Drawing Accuracy | 9 | - | + | Datum | - |
| **Score (+)** | | **8** | **13** | **0** | **12** |
| **Score (-)** | | **-15** | **-14** | **0** | **-15** |
| **Total** | | **-7** | **-1** | **0** | **-3** |


## 5.2 Design Selection – Score Justification

| Design | Objective | Score | Justification for the Score |
|---|---|---:|---|
| Design 1 | Ease of Use | +5 | Simple mechanical arrangement makes operation relatively easy. |
| Design 1 | Portability | -6 | The wheeled structure and supporting components affect portability. |
| Design 1 | Standard Components | 0 | Uses commonly available motors and mechanical components. |
| Design 1 | Cost | +3 | Simple construction reduces overall manufacturing cost. |
| Design 1 | Drawing Accuracy | -9 | Basic movement mechanism offers limited drawing precision. |
| Design 2 | Ease of Use | -5 | Multiple motors, linear slides and rotary mechanisms increase complexity. |
| Design 2 | Portability | -6 | Multiple mechanical assemblies make the structure bulky. |
| Design 2 | Standard Components | +4 | Uses standard Arduino, stepper motors and servo motors. |
| Design 2 | Cost | -3 | Multiple motors and mechanical assemblies increase cost. |
| Design 2 | Drawing Accuracy | +9 | Linear slides and rotary positioning provide better movement control. |
| Design 3 | Ease of Use | 0 | Datum design used as the reference for comparison. |
| Design 3 | Portability | 0 | Datum design used as the reference for comparison. |
| Design 3 | Standard Components | 0 | Datum design used as the reference for comparison. |
| Design 3 | Cost | 0 | Datum design used as the reference for comparison. |
| Design 3 | Drawing Accuracy | 0 | Datum design used as the reference for comparison. |
| Design 4 | Ease of Use | +5 | Compact mechanism provides a relatively simple operating arrangement. |
| Design 4 | Portability | -6 | The supporting frame and attached mechanical parts affect portability. |
| Design 4 | Standard Components | +4 | Uses commonly available motors and electronic components. |
| Design 4 | Cost | +3 | Relatively simple construction helps reduce fabrication cost. |
| Design 4 | Drawing Accuracy | -9 | The mechanism has fewer controlled positioning features than Design 3. |




5.2 SELECTED DESIGN 
   
<img width="1584" height="1151" alt="image" src="https://github.com/user-attachments/assets/b8cfa76e-65f8-4f8e-a538-3738296398b1" />







## 5.3 PRODUCT ARCHITECTURE 

<img width="1519" height="993" alt="image" src="https://github.com/user-attachments/assets/11786ac9-f8ca-4b4a-9d0b-7d40b187a580" />


## 5.4 FUNCTION CLUSTERING
<img width="1505" height="621" alt="image" src="https://github.com/user-attachments/assets/388959d0-068c-4581-abe0-04a4b088e9a2" />


## INTERACTION BETWEEN SUBSYSTEMS 

## 5.5 Interaction Between Subsystems

### Subsystem List

| Sl. No. | Subsystem | Main Components |
|---|---|---|
| 1 | Move Around (Locomotion) | Wheel/Motor Assembly, Chassis/Frame, Drive Control, Balance/Stability Mechanism |
| 2 | Hold and Move Pen | Pen Holder/Clamp, Servo Motor, Linkage Arm, Pen Tip/Marker |
| 3 | Control System | Microcontroller (Arduino/ESP32), Motor Driver, Servo Driver, Power Supply (Battery) |
| 4 | Sense Position & Feedback | Position Sensor (Encoder/IR), Obstacle Sensor (Ultrasonic/IR), Limit Switch, Feedback to Microcontroller |
| 5 | Drawing Surface & Output | Paper/Board, Marker/Pen, Pen Pressure Mechanism, Finished Scribble Output |


## Interaction Details

### Interaction Between Subsystem 1 and Subsystem 2

| Type | Subsystem 1: Move Around (Locomotion) | Subsystem 2: Hold and Move Pen |
|---|---|---|
| Spatial | Wheels, motors and chassis support the pen mechanism | Pen holder and linkage mechanism mounted on the moving structure |
| Data | Sends movement and direction information | Receives movement commands for pen positioning |
| Material | Wheels, motors, chassis and mechanical connections | Pen holder, servo motor, linkage arm and pen |

- The locomotion subsystem moves the Scribble Bot across the drawing surface.
- The movement of the bot determines the path followed by the pen.
- The pen mechanism moves along with the bot and maintains the required drawing position.

### Interaction Between Subsystem 2 and Subsystem 3

| Type | Subsystem 2: Hold and Move Pen | Subsystem 3: Control System |
|---|---|---|
| Spatial | Pen holder, servo motor and linkage mechanism mounted on the chassis | Microcontroller, motor drivers and power supply connected to the system |
| Data | Receives pen movement commands | Sends commands for pen movement and position |
| Material | Pen holder, servo motor, linkage arm and pen | Microcontroller, motor driver, servo driver and battery |
 
- The control system generates commands for moving the pen.
- The microcontroller controls the servo motor through the servo driver.
- The servo motor moves the linkage mechanism to position the pen.

### Interaction Between Subsystem 3 and Subsystem 4

| Type | Subsystem 3: Control System | Subsystem 4: Sense Position & Feedback |
|---|---|---|
| Spatial | Microcontroller and drivers connected to the sensing system | Position, obstacle and limit sensors mounted on the robot |
| Data | Receives sensor feedback and processes it for control | Sends position, obstacle and limit information |
| Material | Microcontroller, motor drivers, servo driver and wiring | Position sensor, obstacle sensor, limit switch and signal connections |

- The sensing subsystem detects the position and operating conditions of the Scribble Bot.
- Sensors send feedback information to the microcontroller.
- The control system uses this feedback to adjust movement and maintain safe operation.

### Interaction Between Subsystem 4 and Subsystem 5

| Type | Subsystem 4: Sense Position & Feedback | Subsystem 5: Drawing Surface & Output |
|---|---|---|
| Spatial | Sensors monitor the bot and drawing area | Paper/board provides the drawing surface |
| Data | Provides position and movement feedback | Receives the controlled pen movement to create the drawing |
| Material | Sensors, limit switches and connections | Paper/board, marker/pen and pen pressure mechanism |

- The sensing subsystem helps determine the position and movement of the Scribble Bot.
- Position feedback helps the robot maintain the required drawing path.
- The drawing subsystem converts the controlled pen movement into the final scribbled output.

### Interaction Between Subsystem 1 and Subsystem 3

| Type | Subsystem 1: Move Around (Locomotion) | Subsystem 3: Control System |
|---|---|---|
| Spatial | Motors and wheels are mechanically connected to the chassis | Microcontroller and motor driver control the motors |
| Data | Receives movement and speed commands | Sends movement and speed commands |
| Material | Wheels, motors, chassis and drive mechanism | Microcontroller, motor driver, servo driver and wiring |

- The control system generates the required movement commands.
- The motor driver receives signals from the microcontroller and controls the motors.
- The locomotion system converts these commands into physical movement of the Scribble Bot.

### Interaction Between Subsystem 2 and Subsystem 5

| Type | Subsystem 2: Hold and Move Pen | Subsystem 5: Drawing Surface & Output |
|---|---|---|
| Spatial | Pen mechanism is positioned above the drawing surface | Paper/board provides the surface for drawing |
| Data | Controls pen position and movement | Receives pen movement to produce the drawing |
| Material | Pen holder, servo motor, linkage arm and pen | Paper/board, marker/pen and pressure mechanism |

- The pen-holding subsystem positions the pen over the drawing surface.
- The pen mechanism controls the contact and movement of the pen.
- The drawing surface receives the pen movement and produces the final scribble.
