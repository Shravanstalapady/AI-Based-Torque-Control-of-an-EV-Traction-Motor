# AI-Based Torque Control of an EV Traction Motor

A software-defined dual-motor powertrain for a bench-scale electric vehicle platform. A neural network replaces the mechanical differential, and an adaptive slip limit stops each driven wheel from spinning. Everything runs on a Raspberry Pi 4 with an Arduino Uno for sensing.

## Problem

In a conventional EV, a mechanical differential shares torque between the driven wheels and lets them turn at different speeds, but it adds weight and mechanical complexity. EVs with independently driven wheels can replace it with electronic motor control. Good torque distribution then has to respond to wheel slip and changing road conditions, which a fixed slip threshold handles poorly: it is too strict on dry roads and too loose on ice.

This project builds a software-defined dual-motor powertrain that combines electronic differential control, real-time wheel-slip estimation and adaptive traction management on an embedded platform.

## How it works

- **Electronic differential.** A small neural network (MLP with 64 and 32 hidden units, INT8 TensorFlow Lite) turns the steering angle and throttle into left and right wheel-speed targets. It was trained on Ackermann steering geometry, so the inner wheel turns slower than the outer one in a corner.
- **Slip estimation.** Wheel speeds from the encoders give a slip ratio for each wheel.
- **Adaptive slip limit.** The limit is set as `limit = k × friction estimate`. When a wheel slips past its limit, its PWM duty cycle is reduced.
- **Per-wheel control.** A PID loop for each wheel runs at 20 Hz and drives the motors with 1 kHz PWM.
- **Surface-state model (HSSR).** A MobileNetV2-S based friction estimator is part of the design. The camera path has not been run on the Raspberry Pi hardware; only the trained model exists.

## System overview

```
Wheel encoders -> Arduino Uno -- UART --> Raspberry Pi 4
                                           |- Electronic differential (TFLite)
                                           |- Slip estimation
                                           |- Adaptive slip limit + per-wheel PID (20 Hz)
                                           '- TCP server for the LabVIEW operator console
Raspberry Pi 4 -- 1 kHz PWM --> L298N dual H-bridge --> left and right DC motors
```

| Layer | Hardware and software |
|---|---|
| Perception | Wheel quadrature encoders read by an Arduino Uno, RPM every 100 ms over UART |
| Decision | Raspberry Pi 4, Python, TensorFlow Lite, per-wheel PID, TCP server |
| Actuation | L298N dual H-bridge, 12 V geared DC motors |
| Interface | LabVIEW operator console (steering and throttle sent over TCP) |
| Simulation | MATLAB throttle-distribution simulation |

## Results

Tested on a bench platform with free-running wheels. Mean sustained wheel slip over four injected friction levels (dry, wet, mud, ice):

| Strategy | Mean slip |
|---|---|
| Open loop | 27.7% |
| Fixed slip threshold | 17.1% |
| Adaptive slip limit (proposed) | 9.9% |

The adaptive limit cut mean slip by about 43% against the fixed threshold and about 64% against open loop. The largest gain was on ice (62.8% open loop to 21.3% adaptive); on dry asphalt the three strategies gave about the same slip. The control loop used 11.5 ms of its 50 ms period.

## Hardware

- Raspberry Pi 4
- Arduino Uno
- L298N dual H-bridge motor driver
- Two 12 V geared DC motors with quadrature encoders
- Raspberry Pi Camera Module v2 (for the surface-state model)


