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
- [Architecture](Architecture)

---

*ENG5220 Real-Time Embedded Programming - University of Glasgow, April 2026.*
