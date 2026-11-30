
# Motor Sizing and Power Supply Design – Scribble Bot

This document is prepared for the actual reference mechanism of the Scribble Bot, consisting of three NEMA 17 stepper motors, one MG90S servo motor, an ESP32 controller and a GT2 belt-and-pulley drive system.

## Motor Arrangement

- **NEMA 17 – Motor 1:** Drives the left side of the Y-axis gantry.
- **NEMA 17 – Motor 2:** Drives the right side of the Y-axis gantry.
- **NEMA 17 – Motor 3:** Moves the pen carriage along the X-axis.
- **MG90S Servo Motor:** Raises and lowers the drawing pen.

The two Y-axis motors must operate synchronously to prevent the gantry from becoming misaligned.

---

## 1. Motor Selection and Arrangement

The motor selection is based on the movement requirements, approximate mechanical load, positioning accuracy, drawing speed and pen-lifting mechanism.

The machine is stationary on a wooden base. Therefore, wheel motors and mobile robot drive motors are not required.

| Motor | Model | Quantity | Function |
|---|---|---:|---|
| Y-axis left | NEMA 17 | 1 | Drives left side of gantry |
| Y-axis right | NEMA 17 | 1 | Drives right side of gantry |
| X-axis | NEMA 17 | 1 | Moves pen carriage horizontally |
| Pen lifting | MG90S | 1 | Raises and lowers pen |

---

## 2. Working Principle of the Motor System

The machine uses three independent stepper motors and one servo motor.

### Y-axis movement
Two NEMA 17 stepper motors drive the left and right sides of the horizontal gantry. Both motors rotate in synchronization to move the gantry along the Y-axis.

### X-axis movement
The third NEMA 17 stepper motor drives the pen carriage horizontally along the moving gantry.

### Pen-lifting mechanism
The MG90S servo operates a mechanical linkage that raises and lowers the drawing pen.

The stepper motors use GT2 timing belts and pulleys to convert rotational movement into linear movement. The servo uses a small mechanical linkage for vertical pen movement.

---

## 3. Motor Selection Summary

| Parameter | X-axis | Y-axis (Each Motor) | Pen Lifting |
|---|---|---|---|
| Motor type | Stepper | Stepper | Servo |
| Model | NEMA 17 | NEMA 17 | MG90S |
| Quantity | 1 | 2 | 1 |
| Proposed holding torque | 40–45 N·cm | 40–45 N·cm | — |
| Step angle | 1.8° | 1.8° | Positional servo |
| Shaft diameter | 5 mm | 5 mm | As per servo horn |
| Supply system | 12 V driver input | 12 V driver input | 4.8–6 V |
| Drive mechanism | GT2 belt | GT2 belt | Mechanical linkage |

> **Note:** The 40–45 N·cm holding torque is a proposed motor selection target, not a verified specification of a purchased motor. The final motor must also provide sufficient torque at the required operating speed.

---

## 4. Design Assumptions Used for Motor Sizing

The following assumed values are used for preliminary calculations.

| Parameter | Assumed Value |
|---|---:|
| Moving gantry and pen carriage mass | 1 kg |
| Drawing speed | 25 mm/s |
| Pen-up positioning speed | 50 mm/s |
| Linear acceleration | 100 mm/s² |
| GT2 belt pitch | 2 mm |
| Pulley tooth count | 20 teeth |
| Stepper motor step angle | 1.8° |
| Safety factor | 3 |
| Estimated total belt resistance per axis | 5 N |
| Number of Y-axis motors | 2 |
| Number of X-axis motors | 1 |

### Important assumptions

1. The 1 kg mass is treated as the moving gantry and pen carriage mass for the Y-axis.
2. The 5 N belt resistance is an estimated total resistance for each axis, not a measured value.
3. The two Y-axis motors are assumed to share the total Y-axis driving force equally.
4. The X-axis has one motor and is sized using the full 5 N resistance allowance.
5. The machine's Y-axis is horizontal across the drawing plane, not a vertical lifting axis against gravity.

### Acceleration Force for the Y-axis

Formula:

$$
F_a = m \times a
$$

Substituting:

$$
F_a = 1 \times 0.1
$$

$$
\boxed{F_a = 0.1\ N}
$$

### Total Estimated Y-axis Force

$$
F_Y = F_r + F_a
$$

$$
F_Y = 5 + 0.1
$$

$$
\boxed{F_Y = 5.1\ N}
$$

This is the estimated total force required from both Y-axis motors together.

---

## 5. X-axis Motor Sizing Calculations

**Selected motor:** NEMA 17 Stepper Motor (1 motor)

The X-axis motor moves the pen carriage horizontally along the moving gantry.

### A. Calculation of Pulley Travel per Revolution

Given:

- Number of pulley teeth, $N = 20$
- GT2 belt pitch, $P = 2\ mm$

Formula:

$$
D = N \times P
$$

Substituting:

$$
D = 20 \times 2
$$

$$
\boxed{D = 40\ mm/revolution}
$$

Therefore, one complete revolution of the motor moves the belt by 40 mm.

### B. Calculation of Pulley Pitch Radius

Formula:

$$
r = \frac{D}{2\pi}
$$

Substituting:

$$
r = \frac{40}{2\pi}
$$

$$
r = 6.366\ mm
$$

Converting into metres:

$$
\boxed{r = 0.006366\ m}
$$

### C. Calculation of Motor Speed

The proposed drawing speed is 25 mm/s.

Formula:

$$
RPM = \frac{V \times 60}{D}
$$

Substituting:

$$
RPM = \frac{25 \times 60}{40}
$$

$$
\boxed{RPM = 37.5}
$$

Therefore, the X-axis motor must rotate at approximately 37.5 RPM to achieve the proposed drawing speed.

At the pen-up positioning speed of 50 mm/s:

$$
RPM = \frac{50 \times 60}{40}
$$

$$
\boxed{RPM = 75}
$$

### D. Calculation of Required Driving Torque

The required belt-driving force is assumed to be 5 N.

For a conservative preliminary calculation, an acceleration force of 0.1 N is also included.

$$
F = F_r + F_a
$$

$$
F = 5 + 0.1 = 5.1\ N
$$

The required torque is:

$$
T = F \times r
$$

Substituting:

$$
T = 5.1 \times 0.006366
$$

$$
T = 0.03247\ N\cdot m
$$

Applying a safety factor of 3:

$$
T_d = 0.03247 \times 3
$$

$$
T_d = 0.09741\ N\cdot m
$$

Converting into N·cm:

$$
T_d = 0.09741 \times 100
$$

$$
\boxed{T_d = 9.74\ N\cdot cm}
$$

Thus, the estimated design torque requirement for the X-axis motor is 9.74 N·cm.

---

## 6. Y-axis Motor Sizing Calculations

**Selected motors:** Two NEMA 17 Stepper Motors

The Y-axis uses two stepper motors, one on each side of the gantry.

Both motors work together to move the complete gantry along the Y-axis.

### A. Total Y-axis Driving Force

Given:

- Estimated belt resistance = 5 N
- Moving gantry mass = 1 kg
- Acceleration = 0.1 m/s²

Acceleration force:

$$
F_a = m \times a
$$

$$
F_a = 1 \times 0.1 = 0.1\ N
$$

Total driving force:

$$
F_Y = 5 + 0.1
$$

$$
\boxed{F_Y = 5.1\ N}
$$

### B. Force Distribution Between Two Motors

Since two motors are used to drive the Y-axis, the total force is assumed to be equally distributed.

$$
F_{\text{each}} = \frac{F_Y}{2}
$$

$$
F_{\text{each}} = \frac{5.1}{2}
$$

$$
\boxed{F_{\text{each}} = 2.55\ N}
$$

### C. Pulley Travel per Revolution

Both Y-axis motors use identical 20-tooth GT2 pulleys.

$$
D = N \times P
$$

$$
D = 20 \times 2
$$

$$
\boxed{D = 40\ mm/revolution}
$$

### D. Calculation of Motor Speed

At the proposed drawing speed of 25 mm/s:

$$
RPM = \frac{V \times 60}{D}
$$

$$
RPM = \frac{25 \times 60}{40}
$$

$$
\boxed{RPM = 37.5}
$$

At the positioning speed of 50 mm/s:

$$
RPM = \frac{50 \times 60}{40}
$$

$$
\boxed{RPM = 75}
$$

Both Y-axis motors must operate at the same speed to maintain gantry alignment.

### E. Calculation of Required Driving Torque

The pulley pitch radius is:

$$
r = 0.006366\ m
$$

Required torque for each motor:

$$
T = F_{\text{each}} \times r
$$

$$
T = 2.55 \times 0.006366
$$

$$
T = 0.01623\ N\cdot m
$$

Applying a safety factor of 3:

$$
T_d = 0.01623 \times 3
$$

$$
T_d = 0.04869\ N\cdot m
$$

Converting into N·cm:

$$
T_d = 0.04869 \times 100
$$

$$
\boxed{T_d = 4.87\ N\cdot cm}
$$

Therefore, the estimated design torque requirement for each Y-axis motor is 4.87 N·cm.

---

## 7. Step Resolution and Positioning Accuracy

The stepper motors provide controlled movement by rotating through small angular steps.

Given:

- Step angle = 1.8°
- Pulley travel per revolution = 40 mm

### A. Steps per Revolution

$$
N = \frac{360}{1.8}
$$

$$
\boxed{N = 200\ steps}
$$

Therefore, each motor requires 200 full steps to complete one revolution.

### B. Linear Movement per Full Step

Formula:

$$
\text{Movement per step} =
\frac{\text{Belt travel per revolution}}
{\text{Steps per revolution}}
$$

Substituting:

$$
= \frac{40}{200}
$$

$$
\boxed{0.2\ mm/step}
$$

### C. Linear Movement Using 16× Microstepping

The A4988 driver supports up to 1/16 microstepping.

Microsteps per revolution:

$$
200 \times 16 = 3200
$$

Therefore:

$$
\text{Movement per microstep} =
\frac{40}{3200}
$$

$$
\boxed{0.0125\ mm/microstep}
$$

This is the theoretical commanded resolution. Actual drawing accuracy depends on belt tension, mechanical alignment, backlash, motor torque and load.

### D. Required Step Pulse Frequency

At 16× microstepping:

$$
\text{Microsteps per mm} =
\frac{3200}{40}
$$

$$
= 80\ microsteps/mm
$$

At a drawing speed of 25 mm/s:

$$
f = 25 \times 80
$$

$$
\boxed{f = 2000\ pulses/s}
$$

At a positioning speed of 50 mm/s:

$$
f = 50 \times 80
$$

$$
\boxed{f = 4000\ pulses/s}
$$

Therefore, the controller must generate approximately 2000 pulses/s during drawing and 4000 pulses/s during positioning for each moving axis motor.

For the two Y-axis motors, the ESP32 must generate synchronized step pulses.

---

## 8. Pen-Lifting Servo Motor Sizing

**Selected motor:** MG90S Metal Gear Servo Motor

The servo motor controls the vertical movement of the drawing pen.

The following assumptions are used:

| Parameter | Value |
|---|---:|
| Assumed pen-lifting force | 2 N |
| Servo horn effective length | 20 mm |
| Safety factor | 3 |
| Servo supply | 5 V regulated |

### A. Calculation of Required Servo Torque

Formula:

$$
T = F \times L
$$

Where:

- $F = 2\ N$
- $L = 20\ mm = 0.02\ m$

Substituting:

$$
T = 2 \times 0.02
$$

$$
\boxed{T = 0.04\ N\cdot m}
$$

### B. Applying the Safety Factor

$$
T_d = 0.04 \times 3
$$

$$
\boxed{T_d = 0.12\ N\cdot m}
$$

Converting into kgf·cm:

$$
T_d = \frac{0.12}{0.0981}
$$

$$
\boxed{T_d = 1.22\ kgf\cdot cm}
$$

The official TowerPro MG90S specification gives a stall torque of approximately 1.8 kgf·cm at 4.8 V.

Since:

$$
1.8 > 1.22
$$

The MG90S is considered a suitable preliminary selection for the pen-lifting mechanism, subject to verifying the actual linkage load.

---

## 9. Motor Driver Selection

Motor drivers are required to control the direction, speed and current supplied to the stepper motors.

Since the machine uses three NEMA 17 stepper motors, three independent stepper motor drivers are required.

### A. Recommended Motor Drivers

| Motor | Recommended Driver | Quantity |
|---|---|---:|
| X-axis NEMA 17 | A4988 | 1 |
| Y-axis left NEMA 17 | A4988 | 1 |
| Y-axis right NEMA 17 | A4988 | 1 |
| MG90S servo | ESP32 PWM control | 1 |

The two Y-axis drivers receive synchronized control signals from the ESP32.

### B. A4988 Driver Specifications

| Parameter | Specification |
|---|---|
| Driver model | A4988 |
| Motor supply voltage | 8–35 V |
| Logic supply voltage | 3–5.5 V |
| Microstepping | Up to 1/16 |
| Current control | Adjustable |
| Number required | 3 |

The A4988 provides current regulation and supports microstepping, making it suitable for controlling the three stepper motors.

> **Important driver selection consideration:**  
> The A4988 IC has a maximum output rating of 2 A per coil, but the practical current capability of commonly available carrier boards is limited by heat dissipation. Additional cooling is generally required above approximately 1 A per phase on standard carriers.
>
> Therefore, the actual NEMA 17 phase current must be checked before purchasing the drivers. If the selected motors require more current than the A4988 carrier can safely provide, a higher-current driver should be selected.

---

## 10. Power Supply / Adapter Sizing and Selection

The Scribble Bot requires a stable DC power supply to operate three NEMA 17 stepper motors, one MG90S servo motor and an ESP32 controller.

A separate regulated supply arrangement is proposed for the stepper motor system and the servo motor.

### A. Recommended Main Power Supply

The following adapter is proposed for the three stepper motor drivers.

| Parameter | Selected Specification |
|---|---|
| Adapter type | Regulated DC SMPS |
| Input voltage | 230 V AC, 50 Hz |
| Output voltage | 12 V DC |
| Output current | 5 A |
| Maximum output power | 60 W |
| Quantity | 1 |
| Application | Three stepper motor drivers |

### B. Calculation of Main Adapter Power

The output power of a DC adapter is calculated using:

$$
P = V \times I
$$

Where:

- $P$ = Output power
- $V$ = Output voltage
- $I$ = Output current

Given:

$$
V = 12\ V
$$

$$
I = 5\ A
$$

Substituting:

$$
P = 12 \times 5
$$

$$
\boxed{P = 60\ W}
$$

Therefore, the selected 12 V, 5 A adapter provides a maximum output power of 60 W.

### C. Preliminary Power Estimation for Three Stepper Motors

Since the exact motor winding specifications have not yet been finalized, the following values are used only as an illustrative electrical sizing assumption.

Assumed specifications for each NEMA 17:

| Parameter | Assumed Value |
|---|---:|
| Phase current | 1 A |
| Winding resistance | 3 Ω |
| Number of energized phases for conservative copper-loss estimate | 2 |

Copper power loss per motor:

$$
P_m = 2I^2R
$$

Substituting:

$$
P_m = 2 \times 1^2 \times 3
$$

$$
\boxed{P_m = 6\ W}
$$

For three motors:

$$
P_{\text{total}} = 3 \times 6
$$

$$
\boxed{P_{\text{total}} = 18\ W}
$$

Assuming 85% driver conversion efficiency for preliminary estimation:

$$
P_{\text{input}} = \frac{P_{\text{total}}}{\eta}
$$

$$
P_{\text{input}} = \frac{18}{0.85}
$$

$$
\boxed{P_{\text{input}} = 21.18\ W}
$$

The estimated current drawn from the 12 V supply is:

$$
I = \frac{P}{V}
$$

$$
I = \frac{21.18}{12}
$$

$$
\boxed{I = 1.77\ A}
$$

Applying a design margin of 1.5:

$$
I_d = 1.77 \times 1.5
$$

$$
\boxed{I_d = 2.65\ A}
$$

Thus, under these illustrative assumptions, the estimated stepper motor supply requirement is approximately 2.65 A.

A 12 V, 5 A adapter provides sufficient preliminary capacity for this example.

### D. Servo Motor Power Supply

The MG90S servo motor requires a regulated low-voltage supply.

A separate regulated 5 V, 2 A supply is proposed.

$$
P = V \times I
$$

$$
P = 5 \times 2
$$

$$
\boxed{P = 10\ W}
$$

Therefore, the proposed servo supply provides a maximum output power of 10 W.

The servo is powered separately to reduce the effect of sudden current demand during movement on the ESP32 and stepper motor control circuits.

The actual servo current should be checked under operating load because it varies with mechanical load and movement.

### E. ESP32 Power Supply

The ESP32 development board requires a regulated supply appropriate to its board specifications.

A DC-DC buck converter can be used to reduce the 12 V main supply to 5 V.

Proposed arrangement:

| Parameter | Value |
|---|---|
| Converter type | DC-DC buck converter |
| Input voltage | 12 V |
| Output voltage | 5 V |
| Proposed output current rating | 1 A |
| Application | ESP32 development board |

The ESP32 GPIO pins operate at 3.3 V logic levels. The 5 V supply must not be connected directly to GPIO pins.

### F. Overall Power Supply Arrangement

| Component | Supply Voltage | Power Source |
|---|---|---|
| X-axis NEMA 17 | 12 V driver input | Main SMPS |
| Y-axis left NEMA 17 | 12 V driver input | Main SMPS |
| Y-axis right NEMA 17 | 12 V driver input | Main SMPS |
| MG90S servo | 5 V regulated | Separate 5 V supply |
| ESP32 | 5 V regulated input | 12 V to 5 V buck converter |
| Three A4988 drivers | 12 V motor input | Main SMPS |

The grounds of the ESP32, stepper drivers and servo supply must be connected together to provide a common reference for the control signals.

> **Important:** The servo must never be powered through an ESP32 GPIO pin.

---

## 11. Justification for Selecting a 12 V Adapter Instead of a 5 V Adapter

A 12 V adapter is selected for the stepper motor power supply because it provides suitable operating conditions for the A4988 drivers and better voltage headroom for stepper motor operation.

### 1. Compatibility with A4988 Motor Drivers

The A4988 driver supports a motor supply voltage range of 8–35 V.

Therefore, a 12 V supply falls within the driver's specified operating range, whereas a 5 V supply is below its minimum operating voltage.

### 2. Better Stepper Motor Performance

Stepper motors have inductive windings. When motor speed increases, the current in the windings must rise and fall rapidly.

A higher driver supply voltage helps the driver overcome winding inductance and regulate the required current more quickly.

This helps maintain motor torque at higher speeds.

### 3. Improved Suitability for the Belt-Driven Mechanism

The Scribble Bot uses GT2 timing belts and pulleys for linear movement.

The stepper motors must provide consistent movement during drawing and positioning.

A 12 V supply provides better voltage headroom for the drivers to control the motors at the proposed operating speeds.

### 4. Support for Three Stepper Motors

The machine uses three independent stepper motor drivers.

A common 12 V supply can distribute power to all three drivers, provided its current and power ratings are sufficient for the actual motor loads.

### 5. Future Expansion

A 12 V supply also allows additional low-voltage components to be powered through suitable DC-DC converters, if required.

### Comparison Between 5 V and 12 V Adapters

| Parameter | 5 V Adapter | 12 V Adapter |
|---|---|---|
| A4988 motor supply compatibility | Not suitable | Suitable |
| Voltage headroom | Low | Higher |
| High-speed stepper operation | Limited | Better potential |
| Suitable for proposed stepper system | No | Yes |
| Recommended application | Regulated low-voltage electronics | Stepper motor drivers |

### Selected Power Supply

**12 V, 5 A regulated DC SMPS adapter**

Therefore, a 12 V adapter is selected for the three stepper motor drivers because it satisfies the A4988 motor driver voltage requirements and provides suitable voltage headroom for controlling the NEMA 17 motors.

The MG90S servo is supplied separately with regulated 5 V power.

---

## 12. Mechanical Power Calculation

Mechanical power is calculated using:

$$
P = F \times V
$$

Where:

- $P$ = Mechanical power
- $F$ = Driving force
- $V$ = Linear velocity

### A. X-axis Mechanical Power

Given:

$$
F_X = 5.1\ N
$$

$$
V = 25\ mm/s = 0.025\ m/s
$$

Substituting:

$$
P_X = 5.1 \times 0.025
$$

$$
\boxed{P_X = 0.1275\ W}
$$

### B. Y-axis Mechanical Power

The total Y-axis driving force from both motors is 5.1 N.

$$
P_Y = F_Y \times V
$$

$$
P_Y = 5.1 \times 0.025
$$

$$
\boxed{P_Y = 0.1275\ W}
$$

This is the combined mechanical power delivered by both Y-axis motors.

### C. Total Mechanical Power

$$
P_{\text{total}} = P_X + P_Y
$$

$$
P_{\text{total}} = 0.1275 + 0.1275
$$

$$
\boxed{P_{\text{total}} = 0.255\ W}
$$

With a safety factor of 3:

$$
P_d = 0.255 \times 3
$$

$$
\boxed{P_d = 0.765\ W}
$$

This is the estimated mechanical power requirement at the belts during simultaneous drawing movement.

---

## 13. Final Motor Sizing and Selection Table

The following table summarizes the proposed motor selection based on the preliminary calculations.

| Specification | X-axis | Y-axis (Each) | Pen Lifting |
|---|---|---|---|
| Motor model | NEMA 17 | NEMA 17 | MG90S |
| Motor type | Stepper | Stepper | Servo |
| Quantity | 1 | 2 | 1 |
| Required design torque | 9.74 N·cm | 4.87 N·cm | 1.22 kgf·cm |
| Proposed motor torque | 40–45 N·cm holding | 40–45 N·cm holding | 1.8 kgf·cm stall |
| Step angle | 1.8° | 1.8° | Positional servo |
| Pulley | GT2, 20 teeth | GT2, 20 teeth | Servo horn |
| Operating speed | 37.5 RPM | 37.5 RPM | As required |
| Driver | A4988 | A4988 | ESP32 PWM |
| Supply | 12 V system | 12 V system | Regulated 5 V |

---

## 14. Final Power Supply Selection Table

| Component | Selected Specification | Quantity |
|---|---|---:|
| Main adapter | 12 V, 5 A, 60 W SMPS | 1 |
| Stepper motor driver | A4988 or suitable equivalent | 3 |
| Servo power supply | Regulated 5 V, 2 A | 1 |
| DC-DC buck converter | 12 V to 5 V, 1 A output | 1 |
| Controller | ESP32 | 1 |

---

## 15. Conclusion

The Scribble Bot uses three NEMA 17 bipolar stepper motors and one MG90S metal gear servo motor to perform its drawing operations.

Two NEMA 17 stepper motors are used for Y-axis movement, driving both sides of the horizontal gantry simultaneously. The third NEMA 17 stepper motor controls the horizontal movement of the pen carriage along the X-axis. The MG90S servo motor is used for raising and lowering the drawing pen.

Based on the preliminary calculations, the X-axis requires an estimated design torque of 9.74 N·cm, while each Y-axis motor requires approximately 4.87 N·cm under the assumed equal-load-sharing condition. NEMA 17 motors with a proposed holding torque of 40–45 N·cm are selected for the three axes.

The GT2 timing belt system with 20-tooth pulleys provides a theoretical linear movement of 40 mm per motor revolution. With 16× microstepping, the theoretical commanded resolution is 0.0125 mm per microstep.

For the electrical system, a regulated 12 V, 5 A SMPS adapter is proposed as the main supply for the three stepper motor drivers. A separate regulated 5 V, 2 A supply is proposed for the MG90S servo, while a 12 V to 5 V buck converter powers the ESP32.

The 12 V supply is selected because it is compatible with the A4988 motor driver voltage requirements and provides suitable voltage headroom for stepper motor operation.

The proposed drawing speed is 25 mm/s, with a positioning speed of 50 mm/s. These values provide a starting point for testing and calibration.

Final motor performance, adapter capacity and positioning accuracy will be verified after measuring the actual gantry weight, motor specifications and operating current of the completed mechanism.

---