**4.1 ESTABLISHING FUNCTIONS**
## Functions from User and Designer Perspective

| Team | Functions from User Perspective | Functions from Designer Perspective |
|------|--------------------------------|-------------------------------------|
| 1 | Draw on paper | Hold pen/marker |
| 2 | Move automatically | Convert electrical energy into mechanical motion |
| 3 | Move in different direction | Control motor direction |
| 4 | Create random scribble patterns | Generate irregular movement |
| 5 | Start and stop easily | Switch ON/OFF the power supply |
| 6 | Move smoothly | Provide stable wheel rotation |
| 7 | Hold the pen | Design a pen holder |
| 8 | Draw continuously | Supply continuous electrical power |
| 9 | Work on a flat surface | Maintain contact with the drawing surface |
| 10 | Produce different patterns | Vary motor speed / direction |
| 11 | Be easy to operate | Provide a simple control system |
| 12 | Be lightweight | Use lightweight materials |
| 13 | Be portable | Make a compact body |
| 14 | Be safe to use | Cover / protect moving and electrical parts |
| 15 | Make clear marks | Maintain proper pen pressure |
| 16 | Move without falling | Maintain balance and stability |
| 17 | Work for sufficient time | Use an appropriate battery |
| 18 | Be low-cost | Use inexpensive, easily available components |
| 19 | Be easy to maintain | Make components accessible for replacement/repair |




**4.2 FUNCTION TREE**

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Scribble Bot - Function Tree</title>

<style>

body {
    font-family: Arial, sans-serif;
    background: white;
    margin: 30px;
    color: #222;
}

.title {
    text-align: center;
    font-size: 28px;
    font-weight: bold;
    margin-bottom: 30px;
}

/* Main boxes */

.box {
    border: 2px solid #555;
    border-radius: 12px;
    padding: 15px;
    text-align: center;
    box-sizing: border-box;
}

.main {
    width: 480px;
    margin: auto;
    background: #eadcf8;
}

.main h2 {
    margin: 0 0 8px;
}

.main-function {
    width: 350px;
    margin: 20px auto;
    background: #f3d6d6;
}

/* Four main functions */

.main-functions {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 25px;
    margin-top: 40px;
}

.function {
    min-width: 200px;
}

.input {
    background: #cfe8e8;
}

.motion {
    background: #dcefd2;
}

.pen {
    background: #f5e4a8;
}

.output {
    background: #eadcf8;
}

/* Sub functions */

.sub-functions {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
    margin-top: 20px;
}

.sub-box {
    background: #f1e5a8;
    border: 2px solid #666;
    border-radius: 10px;
    padding: 14px;
    min-height: 180px;
    text-align: center;
}

.motion-sub {
    background: #e8d4df;
}

.pen-sub {
    background: #edf0c5;
}

.output-sub {
    background: #ead9dc;
}

h3 {
    margin-top: 0;
}

ul {
    text-align: left;
    padding-left: 20px;
}

li {
    margin-bottom: 7px;
}

.arrow {
    text-align: center;
    font-size: 30px;
    font-weight: bold;
}

.description {
    font-size: 14px;
    line-height: 1.4;
}

/* Make it fit on smaller screens */

@media(max-width: 900px) {

    .main-functions,
    .sub-functions {
        grid-template-columns: 1fr;
    }

    .main {
        width: 90%;
    }

    .main-function {
        width: 70%;
    }
}

</style>
</head>

<body>

<div class="title">
    Activity 2 - Function Tree
</div>

<!-- SCRIBBLE BOT -->

<div class="box main">

    <h2>Scribble Bot</h2>

    <div class="description">
        Automated drawing and writing robot that draws programmed
        patterns, geometric shapes, letters and numbers on paper.
    </div>

</div>

<div class="arrow">↓</div>

<!-- MAIN FUNCTION -->

<div class="box main-function">

    <h2>Main Function</h2>

    <div class="description">
        Draw programmed patterns, shapes, letters and numbers
        on paper.
    </div>

</div>


<!-- FOUR MAIN FUNCTIONS -->

<div class="main-functions">

    <!-- INPUT -->

    <div class="function">

        <div class="box input">

            <h3>Input / Command<br>Handling</h3>

            <div class="description">
                Receive and interpret drawing instructions.
            </div>

        </div>

        <div class="arrow">↓</div>

        <div class="sub-functions">

            <div class="sub-box">

                <h3>Receive Input</h3>

                <ul>
                    <li>Predefined shapes</li>
                    <li>Letters / numbers</li>
                    <li>Custom patterns</li>
                </ul>

            </div>

            <div class="sub-box">

                <h3>Process Instructions</h3>

                <ul>
                    <li>Convert input to motor movements</li>
                    <li>Generate path coordinates</li>
                </ul>

            </div>

        </div>

    </div>


    <!-- MOTION -->

    <div class="function">

        <div class="box motion">

            <h3>Motion Control</h3>

            <div class="description">
                Move the robot to the correct position on paper.
            </div>

        </div>

        <div class="arrow">↓</div>

        <div class="sub-functions">

            <div class="sub-box motion-sub">

                <h3>Control Drive Motors</h3>

                <ul>
                    <li>Use motor driver</li>
                    <li>Move in X direction</li>
                    <li>Move in Y direction</li>
                    <li>Rotate / turn</li>
                </ul>

            </div>

            <div class="sub-box motion-sub">

                <h3>Maintain Position & Speed</h3>

                <ul>
                    <li>Accurate movement</li>
                    <li>Smooth motion</li>
                    <li>Follow drawing path</li>
                </ul>

            </div>

        </div>

    </div>


    <!-- PEN CONTROL -->

    <div class="function">

        <div class="box pen">

            <h3>Pen Control</h3>

            <div class="description">
                Keep the pen in contact with paper and lift it
                when required.
            </div>

        </div>

        <div class="arrow">↓</div>

        <div class="sub-functions">

            <div class="sub-box pen-sub">

                <h3>Lower Pen</h3>

                <ul>
                    <li>Use servo motor (or mechanism)</li>
                    <li>Follow pen to paper</li>
                </ul>

            </div>

            <div class="sub-box pen-sub">

                <h3>Raise Pen</h3>

                <ul>
                    <li>Lift pen when moving without drawing</li>
                    <li>Prevent unwanted marks</li>
                </ul>

            </div>

        </div>

    </div>


    <!-- DRAWING OUTPUT -->

    <div class="function">

        <div class="box output">

            <h3>Drawing Output</h3>

            <div class="description">
                Produce accurate patterns and writing on paper.
            </div>

        </div>

        <div class="arrow">↓</div>

        <div class="sub-functions">

            <div class="sub-box output-sub">

                <h3>Draw Shapes</h3>

                <ul>
                    <li>Geometric shapes</li>
                    <li>Patterns</li>
                    <li>Custom designs</li>
                </ul>

            </div>

            <div class="sub-box output-sub">

                <h3>Write Characters</h3>

                <ul>
                    <li>Letters (A-Z)</li>
                    <li>Numbers (0-9)</li>
                    <li>Words / text</li>
                </ul>

            </div>

        </div>

    </div>

</div>

</body>
</html>
**4.3 MORPHOLOGICAL CHART**

<table>
<tr>
<th>Serial No.</th>
<th>Subfunctions</th>
<th>Means 1</th>
<th>Means 2</th>
<th>Means 3</th>
<th>Means 4</th>
</tr>

<tr>
<td align="center">1</td>
<td><b>Power Supply</b></td>
<td align="center">🔋<br>Battery</td>
<td align="center">🔌<br>USB</td>
<td align="center">⚡<br>Adapter</td>
<td align="center">🔋<br>Powerbank</td>
</tr>

<tr>
<td align="center">2</td>
<td><b>Controller</b></td>
<td align="center">Arduino Uno</td>
<td align="center">Arduino Nano</td>
<td align="center">Raspberry Pi Pico</td>
<td align="center">ESP32</td>
</tr>

<tr>
<td align="center">3</td>
<td><b>Movement</b></td>
<td align="center">DC Motor</td>
<td align="center">Gear Motor</td>
<td align="center">Servo Motor</td>
<td align="center">Stepper Motor</td>
</tr>

<tr>
<td align="center">4</td>
<td><b>Vibration</b></td>
<td align="center">Vibration Motor</td>
<td align="center">Servo Pen</td>
<td align="center">Solenoid</td>
<td align="center">DC Motor</td>
</tr>

<tr>
<td align="center">5</td>
<td><b>Pen Holding</b></td>
<td align="center">Spring Clip Pen Holder</td>
<td align="center">Screw Clamp Holder</td>
<td align="center">3D Printed Holder</td>
<td align="center">Rubber-band Holder</td>
</tr>

<tr>
<td align="center">6</td>
<td><b>Body / Frame</b></td>
<td align="center">Cardboard</td>
<td align="center">Wood</td>
<td align="center">3D Printed</td>
<td align="center">Acrylic Sheet</td>
</tr>

<tr>
<td align="center">7</td>
<td><b>Control Method</b></td>
<td align="center">Switch</td>
<td align="center">Bluetooth</td>
<td align="center">Wi-Fi</td>
<td align="center">Mobile App</td>
</tr>

<tr>
<td align="center">8</td>
<td><b>Wheels</b></td>
<td align="center">Toy Wheels</td>
<td align="center">Plastic Wheels</td>
<td align="center">Omni Wheels</td>
<td align="center">Rubber Wheels</td>
</tr>

</table>




**4.4 GENERATED CONCEPTS**
<table>
  <tr>
    <th rowspan="2" style="background-color:#d9d4e8;">Serial No.</th>
    <th rowspan="2" style="background-color:#d9d4e8;">Subfunctions</th>
    <th colspan="4" style="background-color:#b7d7a8;">CONCEPT DESIGN</th>
  </tr>

  <tr>
    <th style="background-color:#b7d7a8;">Concept 1</th>
    <th style="background-color:#b7d7a8;">Concept 2</th>
    <th style="background-color:#b7d7a8;">Concept 3</th>
    <th style="background-color:#b7d7a8;">Concept 4</th>
  </tr>

  <tr>
    <td align="center" style="background-color:#d9d4e8;">1</td>
    <td align="center" style="background-color:#d9d4e8;">Movement</td>
    <td style="background-color:#dcebd4;">2-wheel drive</td>
    <td style="background-color:#dcebd4;">3-wheel drive</td>
    <td style="background-color:#dcebd4;">4-wheel drive</td>
    <td style="background-color:#dcebd4;">Single wheel</td>
  </tr>

  <tr>
    <td align="center" style="background-color:#d9d4e8;">1</td>
    <td align="center" style="background-color:#d9d4e8;">Pen holder</td>
    <td style="background-color:#dcebd4;">Fixed pen holder</td>
    <td style="background-color:#dcebd4;">Spring pen holder</td>
    <td style="background-color:#dcebd4;">Clamp holder</td>
    <td style="background-color:#dcebd4;">Adjustable holder</td>
  </tr>

  <tr>
    <td align="center" style="background-color:#d9d4e8;">3</td>
    <td align="center" style="background-color:#d9d4e8;">Power source</td>
    <td style="background-color:#dcebd4;">Battery</td>
    <td style="background-color:#dcebd4;">USB</td>
    <td style="background-color:#dcebd4;">Rechargeable battery</td>
    <td style="background-color:#dcebd4;">Adapter</td>
  </tr>

  <tr>
    <td align="center" style="background-color:#d9d4e8;">4</td>
    <td align="center" style="background-color:#d9d4e8;">Control</td>
    <td style="background-color:#dcebd4;">Switch</td>
    <td style="background-color:#dcebd4;">Arduino</td>
    <td style="background-color:#dcebd4;">Bluetooth</td>
    <td style="background-color:#dcebd4;">Remote control</td>
  </tr>

  <tr>
    <td align="center" style="background-color:#d9d4e8;">5</td>
    <td align="center" style="background-color:#d9d4e8;">Body</td>
    <td style="background-color:#dcebd4;">Cardboard</td>
    <td style="background-color:#dcebd4;">Acrylic sheet</td>
    <td style="background-color:#dcebd4;">Plastic</td>
    <td style="background-color:#dcebd4;">Wooden sheet</td>
  </tr>

  <tr>
    <td align="center" style="background-color:#d9d4e8;">6</td>
    <td align="center" style="background-color:#d9d4e8;">Motor</td>
    <td style="background-color:#dcebd4;">DC motor</td>
    <td style="background-color:#dcebd4;">Gear motor</td>
    <td style="background-color:#dcebd4;">Servo motor</td>
    <td style="background-color:#dcebd4;">Stepper motor</td>
  </tr>

  <tr>
    <td align="center" style="background-color:#d9d4e8;">7</td>
    <td align="center" style="background-color:#d9d4e8;">Drawing pattern</td>
    <td style="background-color:#dcebd4;">Circular</td>
    <td style="background-color:#dcebd4;">Random</td>
    <td style="background-color:#dcebd4;">Zig-Zag</td>
    <td style="background-color:#dcebd4;">Programmable</td>
  </tr>
</table>