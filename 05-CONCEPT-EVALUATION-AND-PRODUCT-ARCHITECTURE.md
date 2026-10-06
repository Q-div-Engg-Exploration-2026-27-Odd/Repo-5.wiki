PUGH CHART

# PUGH CHART

## Design Concept Selection Matrix

| Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 |
|---|---:|:---:|:---:|:---:|:---:|
| Safety |  |  |  |  |  |
| Ease of Use |  |  |  |  |  |
| Portability |  |  |  |  |  |
| Use of Standard Components |  |  |  |  |  |
| Cost |  |  |  |  |  |
| **Score (+)** |  |  |  |  |  |
| **Score (-)** |  |  |  |  |  |
| **Total** |  |  |  |  |  |



5.1 JUSTIFICATION FOR SCORE GIVEN

# DESIGN EVALUATION TABLE

| Design No. | Objective | Score Allocated | Justification for the Score |
|:---:|:---|:---:|:---|
| **1** | Safety |  |  |
|  | Ease of use |  |  |
|  | Portability |  |  |
|  | Use of standard |  |  |
|  | Cost |  |  |
| **2** | Safety |  |  |
|  | Ease of use |  |  |
|  | Portability |  |  |
|  | Use of standard |  |  |
|  | Cost |  |  |
| **3** | Safety |  |  |
|  | Ease of use |  |  |
|  | Portability |  |  |
|  | Use of standard |  |  |
|  | Cost |  |  |
| **4** | Safety |  |  |
|  | Ease of use |  |  |
|  | Portability |  |  |
|  | Use of standard |  |  |
|  | Cost |  |  |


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


