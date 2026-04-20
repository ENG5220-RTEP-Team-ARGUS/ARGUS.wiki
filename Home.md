# ARGUS System Architecture

This wiki documents the internal architecture of the ARGUS 
real-time vision safety system. For build instructions see 
the [README](https://github.com/ENG5220-RTEP-Team-ARGUS/ARGUS/blob/develop/README.md).

---

## 1. Component Diagram

Shows the full system structure — all software modules, 
hardware components, OS drivers, and how they connect 
across the Raspberry Pi 5. Includes the PCA9685 PWM 
mapping, GPIO assignments, and libcamera/libgpiod 
kernel driver interfaces.

![Component Diagram](https://github.com/ENG5220-RTEP-Team-ARGUS/ARGUS/blob/develop/docs/architecture/Component_Diagram.png?raw=true)

---

## 2. UML Class Diagram

Full class diagram showing all C++ classes, their member 
variables, public methods, and relationships 
(creates, owns, adapts, consumes, implements). Covers 
AppController, CameraCapture, VisionProcessor, 
GuardianStateMachine, RobotInterlock, MotionController, 
MetricsLogger and all supporting structs and enums.

![UML Class Diagram](https://github.com/ENG5220-RTEP-Team-ARGUS/ARGUS/blob/develop/docs/architecture/UML_Class_Diagram.png?raw=true)

---

## 3. Sequence Diagram — Normal Safe Operation

Step-by-step message sequence showing the real-time 
safety loop under normal conditions: operator arms 
the system, camera delivers frames at 30FPS, 
VisionProcessor evaluates each frame, GuardianFSM 
stays in SAFE_MONITORING, and MotionController 
writes PWM to PCA9685.

![Normal Operation Sequence](https://github.com/ENG5220-RTEP-Team-ARGUS/ARGUS/blob/develop/docs/architecture/Normal_Operation_Sequence_Diagram.png?raw=true)

---

## 4. Sequence Diagram — Unsafe Detection, Freeze and Recovery

Step-by-step message sequence showing the full 
freeze/recovery path: forbidden colour detected → 
badCount reaches K → onFreezeCallback() → 
FREEZE_NOW sent to RobotInterlock → PWM disabled → 
operator presses button → RESET_PENDING → M good 
frames → onClearFreezeCallback() → motion resumed.

![Unsafe Operation Sequence](https://github.com/ENG5220-RTEP-Team-ARGUS/ARGUS/blob/develop/docs/architecture/Unsafe_Operation_Sequence_Diagram.png?raw=true)

---

*Generated for ENG5220 Real-Time Embedded Programming - 
University of Glasgow, April 2026.*