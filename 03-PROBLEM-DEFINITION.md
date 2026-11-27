## NEED STATEMENT: A Scribble bot/ Doodling bot


## 3.1 QUESTION AND ANSWER
<h3>3.1 QUESTION AND ANSWER</h3>

<table>
<tr>
<th>No.</th>
<th>Questions</th>
<th>Answers</th>
<th>Objective</th>
<th>Function</th>
<th>Constraint</th>
</tr>

<tr>
<td>1</td>
<td>What is an XY Plotter?</td>
<td>An XY Plotter is an automated machine that draws images, letters, and patterns on paper using X-axis and Y-axis movements.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>2</td>
<td>What is the main objective of this project?</td>
<td>To automate the drawing process using a computer-controlled pen movement mechanism.</td>
<td>✓</td><td></td><td></td>
</tr>

<tr>
<td>3</td>
<td>Which controller is used in this model?</td>
<td>ESP32 DOIT DevKit V1 is used as the main controller.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>4</td>
<td>Which motors are used for axis movement?</td>
<td>Two NEMA 17 stepper motors are used for X-axis and Y-axis movement.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>5</td>
<td>What is the function of the X-axis?</td>
<td>The X-axis moves the pen carriage horizontally across the drawing area.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>6</td>
<td>What is the function of the Y-axis?</td>
<td>The Y-axis controls the vertical movement of the drawing mechanism.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>7</td>
<td>Which motor driver is used in the project?</td>
<td>EasyDriver A3967 motor drivers are used to control the NEMA 17 stepper motors.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>8</td>
<td>Why are stepper motors used?</td>
<td>Stepper motors provide controlled and precise movement required for accurate drawing.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>9</td>
<td>How is the pen controlled?</td>
<td>An SG90 servo motor is used to raise and lower the pen.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>10</td>
<td>What is the purpose of the 12V DC power supply?</td>
<td>It provides electrical power to the motor-driving system.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>11</td>
<td>How does the XY Plotter draw an image?</td>
<td>The ESP32 controls both stepper motors according to programmed movement commands to reproduce the image on paper.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>12</td>
<td>What is the purpose of the belt mechanism?</td>
<td>It transfers motor rotation into linear movement along the respective axes.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>13</td>
<td>Why is an aluminium frame used?</td>
<td>It provides structural support and maintains the alignment of the moving parts.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>14</td>
<td>What is the function of the pen holder?</td>
<td>It holds the pen in position and allows it to draw on the paper during operation.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>15</td>
<td>Can the machine draw different designs?</td>
<td>Yes, it can draw letters, geometric shapes, images, and different patterns using programmed instructions.</td>
<td>✓</td><td></td><td></td>
</tr>

<tr>
<td>16</td>
<td>What happens when the pen is lifted?</td>
<td>The pen moves without touching the paper, allowing the machine to shift to another drawing position.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>17</td>
<td>What controls the speed and direction of the motors?</td>
<td>The ESP32 sends control signals to the EasyDriver A3967 modules to control motor movement.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>18</td>
<td>What are the major limitations of this model?</td>
<td>Drawing accuracy can be affected by belt tension, motor calibration, frame alignment, and pen positioning.</td>
<td></td><td></td><td>✓</td>
</tr>

<tr>
<td>19</td>
<td>What type of output does the project produce?</td>
<td>It produces drawings, text, images, and patterns on a sheet of paper.</td>
<td>✓</td><td></td><td></td>
</tr>

<tr>
<td>20</td>
<td>What is the final outcome of the project?</td>
<td>The project demonstrates automated two-dimensional drawing using an ESP32-controlled XY movement system.</td>
<td>✓</td><td></td><td></td>
</tr>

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

## Requirements

### Hardware
- Arduino / Microcontroller
- Motors
- Motor Driver
- Servo Motor
- Chassis
- Wheels
- Pen Holder
- Pen
- Battery / Power Supply
- Connecting Wires

### Software
- Arduino IDE
- Arduino / Embedded C programming
- Motor control program
- Servo control program
- Predefined drawing patterns

### Functional Requirements
- Automatic movement
- Motor control
- Pen control
- Drawing of predefined patterns
- Drawing of geometric shapes
- Writing of simple letters and numbers
- Programmable drawing paths

### Non-Functional Requirements
- Low cost
- Easy to use
- Compact design
- Safe operation
- Reliable movement
- Good drawing accuracy
- Easy maintenance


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
| 16 | Compact system | Build the robot using a simple chassis and compact components suitable for drawing on paper. |
| 17 | Customizable drawings | Allow users to modify programmed movement commands and create new drawing patterns. |
| 18 | Sensor support | Allow optional sensors to detect obstacles or reference positions. |
| 19 | Easy maintenance | Use simple and easily replaceable components for maintenance and troubleshooting. |
| 20 | Future expansion | Provide a base for future improvements such as wireless control, image conversion, and better calibration. |

---

## 3. Primary Client Needs

Based on the survey and requirements, the primary needs identified are:

- Automatic drawing and writing.
- Reduced manual effort.
- Easy-to-use operation.
- Programmable drawing patterns.
- Ability to draw geometric shapes.
- Ability to write letters and numbers.
- Stable and accurate movement.
- Proper pen control.
- Affordable and easily available components.
- Safe and reliable operation.

---

## 4. Client Expectations

The client/user expects the Scribble Bot to:

1. Draw automatically according to programmed instructions.

2. Move smoothly using motors.

3. Control the pen properly during drawing.

4. Produce reasonably accurate drawings.

5. Draw predefined shapes and patterns.

6. Support simple letters and numbers.

7. Be easy to program using Arduino IDE or compatible programming software.

8. Be simple to operate and maintain.

9. Use safe electrical connections and a suitable power supply.

10. Provide scope for future improvements and additional features.

---

## 5. Client Problems Identified

The following problems were identified from the survey:

- Manual drawing requires time and effort.
- Repeated drawing of patterns can be tedious.
- Maintaining uniform size and shape manually can be difficult.
- Manual drawing may have variations in accuracy.
- Stable pen movement is difficult to maintain manually.
- Repeated handwriting and pattern drawing can require considerable effort.
- A simple and affordable automated drawing solution is needed.

---

## 6. Proposed Solution

The Scribble Bot addresses these client objectives by providing an automated drawing and writing system.

The robot uses a microcontroller, motors, motor driver, pen holder, pen, chassis, and power supply to control its movement and drawing process. Programmed movement commands allow the robot to draw predefined shapes, patterns, letters, and numbers.

The system can be further improved through motor calibration, pen alignment, optional sensors, wireless control, and image-to-drawing conversion.

---

## 7. Success Criteria

The Scribble Bot will be considered successful if it can:

- Automatically move according to programmed commands.
- Draw predefined patterns and geometric shapes.
- Write simple letters and numbers.
- Maintain stable movement during drawing.
- Maintain proper pen contact with the paper.
- Provide acceptable drawing accuracy.
- Operate safely.
- Be programmed and modified easily.
- Use affordable and easily available components.
- Provide a suitable base for future improvements.

##  Problem Definition VERSION 1.1

Problem Definition: Manual drawing and writing can require significant time and effort and may produce inconsistent results. Therefore, there is a need to design and develop a low-cost, compact, and easy-to-operate Scribble Bot that can automatically draw shapes, patterns, letters, and numbers with accurate and stable pen movement. The system should use programmable motors and a pen mechanism, be easy to program and maintain, and provide a safe platform for educational and creative applications.

## 3.4 IDENTIFY CONSTRAINTS
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Laptop/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Laptop/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{border:.5pt solid windowtext;}
.xl64
	{font-size:10.0pt;
	font-family:Aptos, sans-serif;
	mso-font-charset:0;
	border:.5pt solid windowtext;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


SL   NO | CONSTRAINTS
-- | --
1 | Maintaining accuracy, stable   movement, and pen contact
2 | Safe   voltage, insulated wiring, and secure moving parts



</body>

</html>

## Problem Definition VERSION 1.2– Based on Constraints Table

The problem is to design a scribble bot that can draw accurately while maintaining stable movement and continuous contact between the pen and the paper. The system must operate safely using suitable voltage, insulated wiring, and securely fixed moving parts to ensure reliable and safe operation.

## 3.5 ESTABLISH FUNCTIONS
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Laptop/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Laptop/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Column1 | Column2
-- | --
SL NO | FUNCTIONS
1 | Arduino,   motors, motor driver, chassis, pen holder, and battery.
2 | Arduino or a compatible   microcontroller.
3 | Motors   control the robot's movement.
4 | A pen attached to the robot   draws on paper.
5 | Using   programmed movement commands.
6 | Controls motor direction and   speed.
7 | Provides   electrical power to the system.
8 | A servo can raise or lower the   pen, if included.
9 | Arduino   IDE or compatible programming software.
10 | Optional sensors detect   obstacles or reference positions.
11 | Chassis,   motors, controller, pen holder, wires, and battery.



</body>

</html>

## Problem Definition VERSION 1.3 – Based on Functions Table

The problem is to design a scribble bot that can automatically move and draw patterns on paper. It should use a motor, driver, chassis, pen holder, battery, Arduino or microcontroller, sensors, and suitable programming to control its movement, direction, speed, and pen position accurately.