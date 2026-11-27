## NEED STATEMENT: A Scribble bot/ Doodling bot


## 3.1 QUESTION AND ANSWER



<table>
<tr>
<th>No.</th>
<th>Questions</th>
<th>Answers</th>
<th>Objective</th>
<th>Function</th>
<th>Constraint</th>
</tr>

<tr><td>1</td><td>What is an XY Plotter?</td><td>An XY Plotter is an automated machine that draws images, letters, and patterns on paper using X-axis and Y-axis movements.</td><td></td><td>✓</td><td></td></tr>

<tr><td>2</td><td>What is the main objective of this project?</td><td>To automate the drawing process using a computer-controlled pen movement mechanism.</td><td>✓</td><td></td><td></td></tr>

<tr><td>3</td><td>Which controller is used in this model?</td><td>ESP32 DOIT DevKit V1 is used as the main controller.</td><td></td><td>✓</td><td></td></tr>

<tr><td>4</td><td>Which motors are used for axis movement?</td><td>Two NEMA 17 stepper motors are used for X-axis and Y-axis movement.</td><td></td><td>✓</td><td></td></tr>

<tr><td>5</td><td>What is the function of the X-axis?</td><td>The X-axis moves the pen carriage horizontally across the drawing area.</td><td></td><td>✓</td><td></td></tr>

<tr><td>6</td><td>What is the function of the Y-axis?</td><td>The Y-axis controls the vertical movement of the drawing mechanism.</td><td></td><td>✓</td><td></td></tr>

<tr><td>7</td><td>Which motor driver is used in the project?</td><td>EasyDriver A3967 motor drivers are used to control the NEMA 17 stepper motors.</td><td></td><td>✓</td><td></td></tr>

<tr><td>8</td><td>Why are stepper motors used?</td><td>Stepper motors provide controlled and precise movement required for accurate drawing.</td><td></td><td>✓</td><td></td></tr>

<tr><td>9</td><td>How is the pen controlled?</td><td>An SG90 servo motor is used to raise and lower the pen.</td><td></td><td>✓</td><td></td></tr>

<tr><td>10</td><td>What is the purpose of the belt mechanism?</td><td>It transfers motor rotation into linear movement along the respective axes.</td><td></td><td>✓</td><td></td></tr>

<tr><td>11</td><td>Why is an aluminium frame used?</td><td>It provides structural support and maintains the alignment of the moving parts.</td><td></td><td>✓</td><td></td></tr>

<tr><td>12</td><td>What is the function of the pen holder?</td><td>It holds the pen in position and allows it to draw on the paper during operation.</td><td></td><td>✓</td><td></td></tr>

<tr><td>13</td><td>Can the machine draw different designs?</td><td>Yes, it can draw letters, geometric shapes, images, and different patterns using programmed instructions.</td><td>✓</td><td></td><td></td></tr>

<tr><td>14</td><td>What controls the speed and direction of the motors?</td><td>The ESP32 sends control signals to the EasyDriver A3967 modules to control motor movement.</td><td></td><td>✓</td><td></td></tr>

<tr><td>15</td><td>What are the major limitations of this model?</td><td>Drawing accuracy can be affected by belt tension, motor calibration, frame alignment, and pen positioning.</td><td></td><td></td><td>✓</td></tr>

<tr><td>16</td><td>What is the final outcome of the project?</td><td>The project demonstrates automated two-dimensional drawing using an ESP32-controlled XY movement system.</td><td>✓</td><td></td><td></td></tr>

</table>


## 3.2 BASIC SURVEY AND REQUIREMENTS

## Basic Survey

- Manual drawing requires time and effort.
- Repeated patterns are difficult and tedious to draw manually.
- Manual drawing may have variations in size and accuracy.
- An automated drawing robot can reduce human effort.
- Scribble Bot can be used for education and robotics learning.
- It can draw predefined shapes, patterns, letters, and numbers.
- The system should be simple, affordable, and easy to operate.
- Stable motor movement is required for accurate drawing.
- Easily available components should be used.
- Future improvements can include wireless control and image-to-drawing conversion.

## 2. Requirements

### Hardware Requirements

1. **ESP32 Microcontroller** – Controls the robot.
2. **Three Stepper Motors** – Provide precise movement.
3. **One Servo Motor** – Controls pen movement.
4. **Aluminium Frame** – Provides structural support.
5. **Wooden Base** – Supports the robot structure.
6. **Motor Drivers** – Control the stepper motors.
7. **Battery / Power Supply** – Provides electrical power.
8. **Pen Holder** – Holds the sketch pens.

### Software Requirements

1. **Arduino IDE**
2. **Embedded C/C++ Programming**

### Design Requirements

1. Compact and stable structure.
2. Secure pen holding mechanism.
3. Smooth and accurate motor movement.
4. Adjustable pen height.
## 3.3 IDENTIFYING CLIENT'S OBJECTIVES




## 1. Client Identification

The main clients/users of the Scribble Bot are students, teachers, hobbyists, artists, and users who require an automated system for drawing and writing.

The project is designed to understand their needs and provide a simple, affordable, accurate, and programmable drawing solution.

---

## 2. Client Objectives

| Sl. No. | Client Objective | Requirement / Need |
|---:|---|---|
| 1 | Reduce manual effort | Automate drawing and writing to reduce the effort required for manual work. |
| 2 | Save time | Automatically draw repeated patterns, shapes, letters, and numbers. |
| 3 | Improve drawing consistency | Maintain stable movement and consistent pen contact while drawing. |
| 4 | Automate drawing | Use programmed movement commands to automatically draw on paper. |
| 5 | Draw geometric shapes | Provide the ability to draw programmed geometric shapes. |
| 6 | Write letters and numbers | Allow the robot to write letters and numbers using suitable programmed paths. |
| 7 | Easy programming | Use Arduino IDE or compatible programming software for programming and modification. |
| 8 | Easy operation | Provide a simple system that can be operated and understood easily. |
| 9 | Accurate movement | Improve drawing accuracy by calibrating the motors and aligning the pen. |
| 10 | Stable movement | Maintain stable robot movement during the drawing process. |
| 11 | Reliable pen control | Use a servo to raise or lower the pen when required, if included. |
| 12 | Low-cost solution | Use affordable and easily available components such as Arduino, motors, motor driver, chassis, pen holder, wires, and battery. |
| 13 | Educational use | Provide a practical platform for learning robotics, electronics, programming, and automation. |
| 14 | Multiple applications | Support applications such as education, art, handwriting practice, and pattern drawing. |
| 15 | Safe operation | Use safe voltage, insulated wiring, and secure moving parts. |
| 16 | Customizable drawings | Allow users to modify programmed movement commands and create new drawing patterns. |

---


##  Problem Definition VERSION 1.1

To design and develop an affordable, user-friendly, and visually appealing Scribble Bot with a sturdy aluminium frame and wooden base. The bot aims to generate accurate, high-quality patterns, creative shapes, letters, and designs with minimal human effort. It should be compact, easy to operate, and cost-effective while providing smooth and reliable performance.



## 3.4 IDENTIFY CONSTRAINTS


<table>
<tr>
<th>Requirement</th>
<th>Specification</th>
</tr>

<tr>
<td><b>Maximum Weight</b></td>
<td>Should be of light weight</td>
</tr>

<tr>
<td><b>Size</b></td>
<td>Compact size</td>
</tr>

<tr>
<td><b>Battery</b></td>
<td>5V inbuilt battery</td>
</tr>

<tr>
<td><b>Efficiency</b></td>
<td>High efficiency</td>
</tr>

<tr>
<td><b>Power Consumption</b></td>
<td>Very low power consumption</td>
</tr>

<tr>
<td><b>Spare Parts</b></td>
<td>Spare parts should be replaceable</td>
</tr>

<tr>
<td><b>Warranty & Durability</b></td>
<td>Should have a long warranty and long durability</td>
</tr>

<tr>
<td><b>Material</b></td>
<td>Corrosion-resistant metal</td>
</tr>
</table>

## Problem Definition VERSION 1.2

To design and develop a scribble bot that securely grips different types of pens with adjustable height and tilt to generate shapes, patterns, objects and write alphabets on papers. The system must provide at least 20–30 minutes of continuous, low-noise operation powered by standard power inputs. It should also provide accurate and precise movements of stepper motors and servo motor for a good quality outcome.

<table>
<tr>
<th>SL NO</th>
<th>FUNCTIONS</th>
</tr>

<tr>
<td>1</td>
<td>ESP32, motors, motor driver, chassis, pen holder, and battery.</td>
</tr>

<tr>
<td>2</td>
<td>ESP32 or a compatible microcontroller.</td>
</tr>

<tr>
<td>3</td>
<td>Motors control the robot's movement.</td>
</tr>

<tr>
<td>4</td>
<td>A pen attached to the robot draws on paper.</td>
</tr>

<tr>
<td>5</td>
<td>Using programmed movement commands.</td>
</tr>

<tr>
<td>6</td>
<td>Controls motor direction and speed.</td>
</tr>

<tr>
<td>7</td>
<td>Provides electrical power to the system.</td>
</tr>

<tr>
<td>8</td>
<td>A servo can raise or lower the pen, if included.</td>
</tr>

<tr>
<td>9</td>
<td>Arduino IDE or compatible programming software.</td>
</tr>

<tr>
<td>10</td>
<td>Chassis, motors, controller, pen holder, wires, and battery.</td>
</tr>
</table>


## Problem Definition Version 1.3
The proposed Scribble Bot uses an ESP32 microcontroller, three stepper motors, a motor driver, and a servo motor to control movement and pen positioning. It consists of an aluminium frame and wooden base to provide stability and support. The system uses programmed movement commands to draw predefined patterns and creative shapes on paper with minimal human effort. The main aim is to develop a reliable, and cost-effective drawing bot that is easy to operate.

## Final Problem Definition.

The Scribble Bot is designed and developed as an automated drawing bot that uses three stepper motors to control the movement of its X and Y axes and a servo motor to control the lifting and lowering of the pen. The X-Y mechanism enables the bot to move accurately in different directions and create various patterns, shapes, and designs on paper based on programmed instructions. It is designed to support different sizes of pens and perform drawing operations with minimal human intervention. The system aims to reduce manual effort, improve drawing precision, and provide a simple and efficient approach to automated drawing and writing.




