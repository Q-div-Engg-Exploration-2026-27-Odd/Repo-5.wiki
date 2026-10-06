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

## Functional Decomposition – Scribble Bot

```mermaid
flowchart TB

    %% =====================================================
    %% TOP LEVEL
    %% =====================================================

    A["<b>✏️ Scribble Bot</b><br/><br/>Automated drawing and writing robot<br/>that draws programmed patterns, geometric<br/>shapes, letters, and numbers on paper."]

    B["<b>Main Function</b><br/><br/>Draw programmed patterns,<br/>shapes, letters and numbers<br/>on paper"]

    A --> B


    %% =====================================================
    %% MAIN FOUR FUNCTIONS
    %% =====================================================

    B --> C
    B --> D
    B --> E
    B --> F

    C["<b>📥 Input / Command<br/>Handling</b><br/><br/>Receive and interpret<br/>drawing instructions"]

    D["<b>⚙️ Motion Control</b><br/><br/>Move the robot to the<br/>correct position on paper"]

    E["<b>✏️ Pen Control</b><br/><br/>Keep the pen in contact<br/>with paper and lift it<br/>when required"]

    F["<b>📝 Drawing Output</b><br/><br/>Produce accurate<br/>patterns and writing<br/>on paper"]


    %% =====================================================
    %% INPUT / COMMAND HANDLING
    %% =====================================================

    C --> C1
    C --> C2

    C1["<b>📥 Receive Input</b><br/><br/>• Predefined shapes<br/>• Letters / numbers<br/>• Custom patterns"]

    C2["<b>⚙️ Process<br/>Instructions</b><br/><br/>• Convert input to movement<br/>• Generate path coordinates"]


    %% =====================================================
    %% MOTION CONTROL
    %% =====================================================

    D --> D1
    D --> D2

    D1["<b>⚙️ Control Drive<br/>Motors</b><br/><br/>• Motor driver<br/>• Move in X direction<br/>• Move in Y direction<br/>• Rotate / turn"]

    D2["<b>↻ Maintain<br/>Position & Speed</b><br/><br/>• Accurate movement<br/>• Smooth motion<br/>• Follow drawing path"]


    %% =====================================================
    %% PEN CONTROL
    %% =====================================================

    E --> E1
    E --> E2

    E1["<b>✏️ Lower Pen</b><br/><br/>• Use servo motor<br/>• Move pen downward<br/>• Follow pen-to-paper movement"]

    E2["<b>⬆️ Raise Pen</b><br/><br/>• Lift pen from drawing surface<br/>• Prevent unwanted marks"]


    %% =====================================================
    %% DRAWING OUTPUT
    %% =====================================================

    F --> F1
    F --> F2

    F1["<b>⭐ Draw Shapes</b><br/><br/>• Geometric shapes<br/>• Circles<br/>• Patterns<br/>• Custom designs"]

    F2["<b>🔤 Write Characters</b><br/><br/>• Letters (A–Z)<br/>• Numbers (0–9)<br/>• Words / text"]


    %% =====================================================
    %% FORCE HORIZONTAL ARRANGEMENT
    %% =====================================================

    C ~~~ D
    D ~~~ E
    E ~~~ F

    C1 ~~~ D1
    D1 ~~~ E1
    E1 ~~~ F1

    C2 ~~~ D2
    D2 ~~~ E2
    E2 ~~~ F2


    %% =====================================================
    %% COLORS
    %% =====================================================

    %% Scribble Bot
    style A fill:#e7c6e7,stroke:#333,stroke-width:2px,color:#000

    %% Main Function
    style B fill:#f3b5c5,stroke:#333,stroke-width:2px,color:#000

    %% Four main functions
    style C fill:#b9dcea,stroke:#333,stroke-width:2px,color:#000
    style D fill:#b9e4c5,stroke:#333,stroke-width:2px,color:#000
    style E fill:#f4dfa0,stroke:#333,stroke-width:2px,color:#000
    style F fill:#d7c5e8,stroke:#333,stroke-width:2px,color:#000

    %% Bottom boxes
    style C1 fill:#ffffff,stroke:#555,stroke-width:1.5px,color:#000
    style C2 fill:#ffffff,stroke:#555,stroke-width:1.5px,color:#000

    style D1 fill:#ffffff,stroke:#555,stroke-width:1.5px,color:#000
    style D2 fill:#ffffff,stroke:#555,stroke-width:1.5px,color:#000

    style E1 fill:#ffffff,stroke:#555,stroke-width:1.5px,color:#000
    style E2 fill:#ffffff,stroke:#555,stroke-width:1.5px,color:#000

    style F1 fill:#ffffff,stroke:#555,stroke-width:1.5px,color:#000
    style F2 fill:#ffffff,stroke:#555,stroke-width:1.5px,color:#000
```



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