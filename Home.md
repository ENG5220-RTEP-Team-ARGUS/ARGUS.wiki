# ARGUS Wiki

This wiki is the practical manual for ARGUS.  
For repository-level overview, see the
[README](https://github.com/ENG5220-RTEP-Team-ARGUS/ARGUS/blob/develop/README.md).

## ARGUS v1.2 (Current baseline)

The current validated baseline includes:
- colour-based unsafe detection
- guardian/interlock safety path
- retract-safe then freeze on unsafe
- single operator control (`space` key or physical button)

### Quick start
```bash
sudo apt update
sudo apt install -y build-essential cmake pkg-config libopencv-dev libopencv-contrib-dev libcamera-tools libcamera-dev libturbojpeg0-dev
cmake -S . -B build
cmake --build build -j$(nproc)
./scripts/live_test.sh
```

### Manual pages
- [Setup and Build (Pi)](Setup-and-Build-Pi)
- [Hardware Wiring and Power](Hardware-Wiring-and-Power)
- [Run Modes and Controls](Run-Modes-and-Controls)
- [Latency and Validation](Latency-and-Validation)
- [Troubleshooting](Troubleshooting)

---

## Architecture

### 1) Component diagram
Shows system structure across software modules, hardware components, OS drivers, PCA9685 mapping, GPIO assignments, and camera path.

![Component Diagram](https://github.com/ENG5220-RTEP-Team-ARGUS/ARGUS/blob/develop/docs/architecture/Component_Diagram.png?raw=true)

### 2) UML class diagram
Shows C++ classes, public methods, and relationships across AppController, CameraCapture, VisionProcessor, GuardianStateMachine, RobotInterlock, MotionController, and support types.

![UML Class Diagram](https://github.com/ENG5220-RTEP-Team-ARGUS/ARGUS/blob/develop/docs/architecture/UML_Class_Diagram.png?raw=true)

### 3) Sequence diagram: normal safe operation
Shows operator arm, frame processing at runtime, SAFE_MONITORING flow, and motion output path.

![Normal Operation Sequence](https://github.com/ENG5220-RTEP-Team-ARGUS/ARGUS/blob/develop/docs/architecture/Normal_Operation_Sequence_Diagram.png?raw=true)

### 4) Sequence diagram: unsafe detection, freeze, recovery
Shows forbidden-layer detection, freeze command path, reset pending, and operator-acknowledged recovery.

![Unsafe Operation Sequence](https://github.com/ENG5220-RTEP-Team-ARGUS/ARGUS/blob/develop/docs/architecture/Unsafe_Operation_Sequence_Diagram.png?raw=true)

---

*ENG5220 Real-Time Embedded Programming - University of Glasgow, April 2026.*
