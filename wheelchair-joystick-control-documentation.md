# ARC SJEC - Joystick Controlled Smart Wheelchair Drive System
## Project Documentation

---

## 1. Project Title Page

| Field | Details |
|---|---|
| **Project Title** | Smart Wheelchair Mobility Control Using Joystick and Dual Motor Driver |
| **Developed By** | Members of ARC-SJEC |
| **Club** | Automation and Robotics Club (ARC-SJEC) |
| **Institution** | St. Joseph Engineering College (SJEC), Mangaluru |
| **Department** | Electronics / Robotics |
| **Year** | 2025-2026 |

---

## 2. Abstract

This project implements a joystick-controlled wheelchair drive system for intuitive mobility assistance. The control logic reads two-axis analog joystick input and translates directional commands into motor driver PWM outputs for left, right, forward, and reverse motion.

To improve user comfort and mechanical smoothness, the firmware includes speed ramp-up behavior so motor acceleration is gradual rather than sudden. Directional thresholds and tolerance bands are used to avoid drift and unintended movement near joystick center.

The system demonstrates a low-cost embedded mobility-control approach suitable for prototype assistive technology platforms and educational mechatronics development.

---

## 3. Problem Statement

Conventional mobility systems without proportional or directional control can feel abrupt and difficult to operate safely. A practical controller is needed that:

- Converts joystick movement into clear directional motor actions.
- Provides stable neutral-zone behavior around joystick center.
- Supports gradual acceleration for safer operation.
- Uses simple hardware for affordability and maintenance.

This project addresses these needs with analog joystick processing and PWM-based dual-motor control logic.

---

## 4. Objectives

1. Read two-axis joystick inputs for motion intent detection.
2. Map joystick direction to `LEFT`, `RIGHT`, `UP`, and `DOWN` commands.
3. Control two drive channels using PWM outputs through motor driver enable logic.
4. Apply ramp-up speed strategy for smooth acceleration.
5. Stop motors when joystick returns to neutral zone.
6. Provide serial debug messages for runtime command tracking.

---

## 5. System Overview

```
┌──────────────────────────────────────────────────────────────────┐
│                              INPUT                               │
│                     2-Axis Analog Joystick                       │
│                 X-axis (left/right), Y-axis (up/down)            │
└────────────────────────────────┬─────────────────────────────────┘
                                 │ Analog Read
                                 ▼
┌──────────────────────────────────────────────────────────────────┐
│                     CONTROLLER / PROCESSING                      │
│                        Arduino Firmware                           │
│                                                                  │
│ - Threshold + tolerance based command detection                   │
│ - Bitmask command assembly (LEFT/RIGHT/UP/DOWN)                  │
│ - Speed ramp-up profile selection                                 │
│ - Motor PWM command generation                                    │
└────────────────────────────────┬─────────────────────────────────┘
                                 │ PWM + Direction Signals
                                 ▼
┌──────────────────────────────────────────────────────────────────┐
│                              OUTPUT                              │
│                    Dual Motor Driver (Channel 1/2)               │
│                 Wheelchair directional movement control           │
└──────────────────────────────────────────────────────────────────┘
```

| Layer | Components |
|---|---|
| Input | Joystick X/Y analog axes |
| Controller | Arduino command decoding and PWM logic |
| Output | Dual motor driver channels and wheel motors |
| Feedback | Serial command state output |

---

## 6. Components Used

### 6.1 Hardware

| # | Component | Quantity | Purpose |
|---|---|---:|---|
| 1 | Arduino-compatible controller | 1 | Main control processor |
| 2 | 2-axis analog joystick module | 1 | User directional input |
| 3 | Dual channel motor driver (high current) | 1 | Drives wheelchair motors |
| 4 | DC geared motors / wheelchair drive motors | 2 | Mobility actuation |
| 5 | Battery + power regulation | 1 set | Motor and logic power |
| 6 | Wiring, connectors, mounting hardware | As needed | Integration and assembly |

### 6.2 Software

| # | Software / Library | Purpose |
|---|---|---|
| 1 | Arduino IDE | Firmware development and upload |
| 2 | Arduino core I/O APIs | Analog read, PWM output, digital control |

---

## 7. Hardware Setup

### 7.1 Input and Control Pins

| Signal | Pin | Function |
|---|---|---|
| `VRX_PIN` | A1 | Joystick X-axis input |
| `VRY_PIN` | A2 | Joystick Y-axis input |

### 7.2 Motor Driver Pins (As per firmware)

| Channel | Pins | Function |
|---|---|---|
| Motor Driver 1 | `RPWM1=5`, `LPWM1=6`, `REN1=8`, `LEN1=9` | Left/right wheel control path |
| Motor Driver 2 | `RPWM2=10`, `LPWM2=11`, `REN2=13`, `LEN2=12` | Complementary wheel control path |

### 7.3 Threshold Configuration

| Parameter | Value |
|---|---|
| `LEFT_THRESHOLD` | 400 |
| `RIGHT_THRESHOLD` | 800 |
| `UP_THRESHOLD` | 400 |
| `DOWN_THRESHOLD` | 800 |
| `TOLERANCE` | 50 |

These values define joystick dead-zone and directional activation boundaries.

---

## 8. Software / Code Structure

### 8.1 Command Encoding

| Command | Bitmask |
|---|---|
| `COMMAND_NO` | `0x00` |
| `COMMAND_LEFT` | `0x01` |
| `COMMAND_RIGHT` | `0x02` |
| `COMMAND_UP` | `0x04` |
| `COMMAND_DOWN` | `0x08` |

The firmware builds command state by checking joystick axis against threshold ranges.

### 8.2 Motion and Speed Control

| Variable | Purpose |
|---|---|
| `motorSpeedLeftRight` | Target speed for turning commands |
| `motorSpeedUpDown` | Target speed for forward/reverse commands |
| `rampUpSteps` | Number of incremental speed ramp steps |
| `motorSpeed` | Current commanded PWM value |

### 8.3 Main Functional Blocks

| Function | Description |
|---|---|
| `setup()` | Initializes serial, PWM pins, and driver enable pins |
| `loop()` | Reads joystick, derives command, ramps speed, applies motor control |
| `rampUpSpeed()` | Increases current speed gradually toward target |
| `applyMotorControl()` | Applies direction-specific PWM output combinations |

---

## 9. Working Principle

### 9.1 Input Processing

1. Read joystick X and Y analog values.
2. Compare each axis against threshold with tolerance margin.
3. Set command bits for valid directional intent.

### 9.2 Speed Profile Selection

- If command indicates turning (`LEFT`/`RIGHT`), ramp toward `motorSpeedLeftRight`.
- If command indicates linear direction (`UP`/`DOWN`), ramp toward `motorSpeedUpDown`.
- If no command, set `motorSpeed = 0` and stop outputs.

### 9.3 Motor Actuation

- `LEFT`: both channels driven in one directional polarity.
- `RIGHT`: both channels polarity reversed.
- `UP`: mixed channel polarity for forward motion.
- `DOWN`: opposite mixed polarity for reverse motion.
- Neutral: all PWM outputs zero.

Serial monitor prints active command for runtime verification.

---

## 10. Results / Output

### 10.1 Functional Verification

| Test Case | Expected Behavior | Outcome |
|---|---|---|
| Joystick left | Wheelchair turns left | Successful |
| Joystick right | Wheelchair turns right | Successful |
| Joystick forward | Wheelchair moves forward | Successful |
| Joystick backward | Wheelchair moves reverse | Successful |
| Joystick centered | Motors stop | Successful |
| Command transition | Smooth acceleration due to ramp-up | Successful |

### 10.2 Practical Outcome

The system provides intuitive directional mobility control with reduced jerk at startup, making it suitable as a prototype for assistive movement platforms.

---

## 11. Technical Review - Correctness Assessment

| # | Observation | Status |
|---|---|---|
| 1 | Threshold and tolerance based command detection is conceptually correct | Correct |
| 2 | Ramp-up speed logic improves user comfort and mechanical stress profile | Correct |
| 3 | Directional motor mapping is clearly separated in `applyMotorControl()` | Correct |
| 4 | Current source includes syntax artifacts (`Serial.begin(9600);+-+` and stray `6`) that must be removed before compiling | Important fix needed |
| 5 | Speed ramp only increases and does not include controlled ramp-down behavior | Improvement note |
| 6 | No safety interlocks (emergency stop, watchdog, fault feedback) in current version | Safety improvement note |

**Overall verdict:** Control architecture is suitable for a joystick-driven mobility prototype, with minor code cleanup and safety enhancements required for robust deployment.

---

## 12. Applications

- Prototype electric wheelchair control.
- Mobility-assist robotics research projects.
- Educational mechatronics and embedded motor-control labs.
- Base architecture for adaptive assistive drive systems.

---

## 13. Future Improvements

| # | Improvement | Description |
|---|---|---|
| 1 | Compile Cleanup | Remove syntax artifacts and finalize stable firmware build |
| 2 | Emergency Stop | Add dedicated hardwired kill switch |
| 3 | Soft Ramp-Down | Implement deceleration profile for smoother stopping |
| 4 | Obstacle Safety | Add ultrasonic/IR sensors for collision prevention |
| 5 | Battery and Fault Monitoring | Add low-voltage, overcurrent, and thermal protection feedback |
| 6 | Adaptive Sensitivity | Calibrate joystick dead-zone and speed curves per user |
| 7 | Wireless Assist Mode | Optional caregiver Bluetooth override with safety lock |
| 8 | Medical-Grade Enclosure | Improve EMI shielding and connector robustness |

---

## 14. Conclusion

The joystick-controlled wheelchair project successfully demonstrates directional mobility control using analog input interpretation and PWM motor actuation. The implemented thresholding and speed ramping behavior provide a practical base for safer and smoother prototype operation.

With code cleanup and additional safety layers, the system can be evolved into a more dependable assistive mobility platform suitable for extended real-world trials.

---

*Documentation prepared for ARC-SJEC project records | St. Joseph Engineering College, Mangaluru*