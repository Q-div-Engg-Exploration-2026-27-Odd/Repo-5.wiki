## 1. Motor Selection and Arrangement

The motor selection is based on the movement requirements, approximate mechanical load, positioning accuracy, drawing speed, and pen-lifting mechanism.

The motor arrangement for the actual model consists of three motors:

1. **NEMA 17 Stepper Motor (X-axis):** One NEMA 17 stepper motor is used for X-axis movement.
2. **NEMA 17 Stepper Motor (Y-axis):** One NEMA 17 stepper motor is used for Y-axis movement.
3. **MG90S Servo Motor:** One MG90S servo motor is used for pen lifting and lowering.

The machine is stationary on its wooden base. Therefore, wheel motors and mobile robot drive motors are not required.

## 2. Working Principle of the Motor System

The machine uses two independent stepper motors to control the position of the pen.

- **X-axis movement:** The first stepper motor moves the pen carriage horizontally along the moving gantry.
- **Y-axis movement:** The second stepper motor moves the complete gantry vertically across the drawing area.
- **Pen-lifting mechanism:** The servo motor raises and lowers the pen according to the drawing commands.

The stepper motors use **GT2 timing belts and pulleys** to convert rotational motion into linear motion. The servo motor uses a small mechanical linkage to control the vertical movement of the pen.

## 3. Motor Selection Summary

| Parameter | X-axis | Y-axis | Pen Lifting |
|---|---|---|---|
| Motor type | Stepper | Stepper | Servo |
| Model | NEMA 17 | NEMA 17 | MG90S |
| Quantity | 1 | 1 | 1 |
| Holding torque | 40–45 N·cm | 40–45 N·cm | 2–2.2 kg·cm |
| Step angle | 1.8° | 1.8° | Approx. 180° travel |
| Shaft diameter | 5 mm | 5 mm | As per servo horn |
| Operating voltage | 12 V system | 12 V system | 4.8–6 V |

These are proposed component specifications. The exact values must be checked against the datasheets of the motors purchased.

## 4. Design Assumptions Used for Motor Sizing

Since the actual weight of the moving gantry has not yet been measured, the following assumed values are used for preliminary calculations.

| Parameter | Assumed Value |
|---|---|
| Moving gantry and pen carriage mass | 1 kg |
| Drawing speed | 25 mm/s |
| Pen-up positioning speed | 50 mm/s |
| Linear acceleration | 100 mm/s² |
| GT2 belt pitch | 2 mm |
| Pulley tooth count | 20 teeth |
| Stepper motor step angle | 1.8° |
| Safety factor for drive sizing | 3 |
| Estimated total belt resistance | 5 N |

The 5 N belt resistance is a conservative preliminary design allowance, not a measured friction force. It is used to estimate the motor torque requirement until the actual mechanism can be tested.

## 5. X-axis Motor Sizing Calculations

**Selected motor:** NEMA 17 Stepper Motor

The X-axis motor moves the pen carriage horizontally along the gantry.

### A. Calculation of Pulley Travel per Revolution

**Given:**

- Number of pulley teeth (N) = 20
- GT2 belt pitch (P) = 2 mm

**Formula:**

$$
D = N \times P
$$

**Substituting:**

$$
D = 20 \times 2
$$

**Therefore:**

$$
\boxed{D = 40 \text{ mm/revolution}}
$$

Therefore, one complete revolution of the motor moves the belt by **40 mm**.

### B. Calculation of Pulley Pitch Radius

**Formula:**

$$
r = \frac{D}{2\pi}
$$

**Substituting:**

$$
r = \frac{40}{2\pi}
$$

**Therefore:**

$$
\boxed{r = 6.37 \text{ mm}}
$$

**Converting into metres:**

$$
r = 0.00637 \text{ m}
$$

### C. Calculation of Motor Speed

The proposed drawing speed is **25 mm/s**.

**Formula:**

$$
RPM = \frac{V \times 60}{D}
$$

**Substituting:**

$$
RPM = \frac{25 \times 60}{40}
$$

**Therefore:**

$$
\boxed{RPM = 37.5}
$$

Therefore, the motor must rotate at approximately **37.5 RPM** to achieve the proposed drawing speed.

**At the pen-up positioning speed of 50 mm/s:**

$$
RPM = \frac{50 \times 60}{40}
$$

**Therefore:**

$$
\boxed{RPM = 75}
$$

### D. Calculation of Required Driving Torque

The required belt-driving torque is calculated using:

**Formula:**

$$
T = F \times r
$$

**Assumed total belt resistance:**

$$
F = 5 \text{ N}
$$

**Pulley radius:**

$$
r = 0.00637 \text{ m}
$$

**Substituting:**

$$
T = 5 \times 0.00637
$$

**Therefore:**

$$
T = 0.03185 \text{ N}\cdot\text{m}
$$

**Applying a safety factor of 3:**

$$
T_d = 0.03185 \times 3
$$

**Final required driving torque:**

$$
\boxed{T_d = 0.09555 \text{ N}\cdot\text{m}}
$$

**Converting into N·cm:**

$$
T_d = 0.09555 \times 100
$$

**Therefore:**

$$
\boxed{T_d = 9.56 \text{ N}\cdot\text{cm}}
$$

Thus, the estimated design torque requirement for the X-axis is **9.56 N·cm**.

A NEMA 17 motor with a holding torque of **40–45 N·cm** is selected as the preliminary motor choice.

---

## 6. Y-axis Motor Sizing Calculations

**Selected motor:** NEMA 17 Stepper Motor

The Y-axis motor moves the complete horizontal gantry, including the pen carriage, along the vertical guide rails.

For preliminary sizing, the same conservative belt resistance allowance of **5 N** is used.

The pulley and belt specifications remain the same as the X-axis.

### A. Pulley Travel per Revolution

**Formula:**

$$
D = N \times P
$$

**Substituting:**

$$
D = 20 \times 2
$$

**Therefore:**

$$
\boxed{D = 40 \text{ mm/revolution}}
$$

### B. Motor Speed

At the drawing speed of **25 mm/s**:

**Formula:**

$$
RPM = \frac{V \times 60}{D}
$$

**Substituting:**

$$
RPM = \frac{25 \times 60}{40}
$$

**Therefore:**

$$
\boxed{RPM = 37.5}
$$

### C. Required Driving Torque

**Formula:**

$$
T = F \times r
$$

**Substituting:**

$$
T = 5 \times 0.00637
$$

**Therefore:**

$$
T = 0.03185 \text{ N}\cdot\text{m}
$$

**With a safety factor of 3:**

$$
T_d = 0.03185 \times 3
$$

**Final required driving torque:**

$$
\boxed{T_d = 0.09555 \text{ N}\cdot\text{m}}
$$

## 7. Step Resolution and Positioning Accuracy

The stepper motor provides controlled movement by rotating in small angular steps.

**Given:**

- Step angle = 1.8°
- Steps per revolution = 360° / 1.8°

**Calculation:**

$$
N = \frac{360}{1.8} = 200
$$

Therefore, the motor requires **200 full steps** for one revolution.

### A. Linear Movement per Full Step

**Formula:**

$$
\text{Movement per step} =
\frac{\text{Belt travel per revolution}}
{\text{Steps per revolution}}
$$

**Substituting:**

$$
= \frac{40}{200}
$$

**Therefore:**

$$
\boxed{0.2 \text{ mm/step}}
$$

### B. Linear Movement Using 16x Microstepping

When a 16-microstep setting is used:

**Microsteps per revolution:**

$$
\text{Microsteps per revolution} = 200 \times 16
$$

$$
= 3200
$$

**Therefore:**

$$
\text{Movement per microstep} = \frac{40}{3200}
$$

**Final result:**

$$
\boxed{0.0125 \text{ mm/microstep}}
$$

This is the theoretical commanded resolution. Actual drawing accuracy will depend on belt tension, mechanical alignment, backlash, and motor performance.