PUGH CHART
## Design Objectives

| Design Objectives | Weight | Design 1 | Design 2 | Design 3 | Design 4 |
|-------------------|:------:|:--------:|:--------:|:--------:|:--------:|
| Ease of Use       | 5      | ++       | -        | Datum    | +        |
| Portability       | 6      | 0        | 0        | Datum    | 0        |
| Use of Standard Components | 4 | 0 | + | Datum | + |
| Cost              | 3      | +        | -        | Datum    | +        |
| Drawing Accuracy  | 9      | 0        | ++       | Datum    | +        |
| **Score (+)**     |        | **27**   | **36**   | **0**    | **35**   |
| **Score (-)**     |        | **0**    | **-8**   | **0**    | **0**    |
| **Total**         |        | **27**   | **28**   | **0**    | **35**   |

5.1 JUSTIFICATION FOR SCORE GIVEN
## Design Selection – Score Justification

| Design No. | Objective | Score Allocated | Justification for the Score |
|:----------:|-----------|:---------------:|-----------------------------|
| **1** | Ease of Use | **+10** | More user-friendly and intuitive. |
| **1** | Portability | **0** | Lighter and easier to transport. |
| **1** | Use of Standard Components | **0** | Similar parts as datum. |
| **1** | Cost | **+3** | Almost the same as that of the datum. |
| **1** | Drawing Accuracy | **0** | Same as that of the datum. |
| **2** | Ease of Use | **-5** | More complex and harder to operate. |
| **2** | Portability | **0** | Same as the datum. |
| **2** | Use of Standard Components | **+4** | Uses standard components for easy repair. |
| **2** | Cost | **-3** | Higher cost due to added components. |
| **2** | Drawing Accuracy | **+18** | More precise and accurate drawings can be obtained. |
| **3** | Ease of Use | **0** | Datum. |
| **3** | Portability | **0** | Datum. |
| **3** | Use of Standard Components | **0** | Datum. |
| **3** | Cost | **0** | Datum. |
| **3** | Drawing Accuracy | **0** | Datum. |
| **4** | Ease of Use | **+5** | Easier to use than the datum. |
| **4** | Portability | **0** | Similar to the datum in portability. |
| **4** | Use of Standard Components | **+4** | Components are better than those of the datum. |
| **4** | Cost | **+3** | Cost-efficient and easy to use. |
| **4** | Drawing Accuracy | **+9** | Produces manageable and accurate drawings. |



5.2 SELECTED DESIGN 
   





## 5.3 PRODUCT ARCHITECTURE

### Scribble Bot Product Architecture

The Scribble Bot is divided into multiple physical modules that work together to automatically draw predefined shapes, patterns, letters and numbers.

```text
                         SCRIBBLE BOT
                              │
             ┌────────────────┴────────────────┐
             │                                 │
       INPUT & COMMAND                    POWER SUPPLY
          MODULE                              MODULE
             │                                 │
             └──────────────┬──────────────────┘
                            │
                    MAIN CONTROL UNIT
                       Arduino/ESP32
                            │
             ┌──────────────┼──────────────┐
             │              │              │
             ▼              ▼              ▼
       X-AXIS MOTION    Y-AXIS MOTION   PEN CONTROL
          MODULE           MODULE          MODULE
             │              │              │
          Motor +         Motor +       Servo /
          Mechanism       Mechanism     Solenoid
             │              │              │
             └──────────────┼──────────────┘
                            │
                       PEN / MARKER
                            │
                            ▼
                    DRAWING SURFACE
                     PAPER / BOARD
                            ▲
                            │
                    FEEDBACK SYSTEM
                 Position / Limit Sensors
##  5.4 FUNCTION CLUSTERING




<img width="792" height="368" alt="WhatsApp Image 2026-10-07 at 9 07 33 AM" src="https://github.com/user-attachments/assets/b4c0089e-c290-45b4-a607-af634e511d81" />



