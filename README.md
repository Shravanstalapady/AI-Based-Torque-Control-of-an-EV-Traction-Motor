# AI-Based Torque Control of an EV Traction Motor

A software-defined dual-motor powertrain in which a neural network replaces the mechanical differential and an adaptive slip limit keeps each wheel from spinning. It runs on a Raspberry Pi 4 and an Arduino Uno on a bench-scale platform.

Internship project at the Centre of Excellence in E-Mobility, RV College of Engineering, Bengaluru, in association with Greaves Cotton Limited (18 August 2026 to 17 November 2026).

**Author:** Nishita Singhvi (1RV23EC192), Dept. of Electronics and Communication Engineering
**Guide:** Dr. S Praveen, Assistant Professor, Dept. of ECE

## Problem statement

Develop a software-defined dual-motor powertrain capable of integrating electronic differential control, real-time wheel-slip estimation, adaptive traction management and AI-based terrain recognition on an embedded platform, to improve traction performance and vehicle adaptability under varying surface conditions.

## What it does

- **Electronic differential.** A small neural network (MLP, 64-32 hidden units, INT8 TensorFlow Lite) turns the steering angle and throttle into left and right wheel-speed targets, trained on Ackermann steering geometry.
- **Slip estimation.** Wheel speeds from the encoders give a slip ratio for each wheel.
- **Adaptive slip limit.** The slip limit is set as `limit = k × friction estimate`. When a wheel slips past the limit, its PWM is reduced.
- **Per-wheel control.** A PID loop per wheel runs at 20 Hz and drives the motors through 1 kHz PWM.
- **Surface-state model (HSSR).** A MobileNetV2-S based friction estimator is part of the design. The camera path has not been tested on the Raspberry Pi hardware; only the trained model exists.

## System overview

```
Wheel encoders -> Arduino Uno -- UART --> Raspberry Pi 4 (decision layer)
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
| Interface | LabVIEW operator console |
| Simulation | MATLAB throttle-distribution simulation |

## Results (bench platform)

Mean sustained wheel slip over four injected friction levels (dry, wet, mud, ice):

| Strategy | Mean slip |
|---|---|
| Open loop | 27.7% |
| Fixed slip threshold | 17.1% |
| Adaptive slip limit (proposed) | 9.9% |

The adaptive limit cut mean slip by about 43% against the fixed threshold and about 64% against open loop. The largest gain was on ice (62.8% open loop to 21.3% adaptive); on dry asphalt the three strategies were about the same. The control loop used 11.5 ms of its 50 ms period.

These results come from a bench platform with free-running wheels, not a full vehicle. Full-vehicle validation is future work.

## Repository contents

> Adjust this section to match the folders you actually push.

| Item | Description |
|---|---|
| `report/` | LaTeX source of the internship report (RVCE project template) and the compiled PDF |
| `paper/` | IEEE conference paper source (`IEEEtran`) and figures |
| `poster/` | Project poster (PowerPoint and PDF) |
| `code/` | Raspberry Pi control program (Python) and the MATLAB throttle-distribution simulation |

The report's Appendix A lists the code: terrain detection and friction lookup, PI controller with differential prediction and slip compensation, PWM output and the main control cycle, and the MATLAB simulation.

## Building the report

Requires a LaTeX distribution with `pdflatex`, `bibtex` and `makeglossaries`.

```bash
cd report
pdflatex InternshipReport
makeglossaries InternshipReport
bibtex InternshipReport
pdflatex InternshipReport
pdflatex InternshipReport
```

Or run `sh build.sh`. On Overleaf, upload the folder as a zip and set `InternshipReport.tex` as the main file; if the free plan times out, recompile in draft mode first.

## Known limitations

- Tested on a bench platform only.
- The camera-based surface recognition has not been run on the Raspberry Pi hardware.
- The listing in Appendix A assumes 360 pulses per revolution, while the bench encoders give 7 pulses per revolution. Check the encoder constant before reusing the code.

## Acknowledgements

Centre of Excellence in E-Mobility, RV College of Engineering, and Greaves Cotton Limited.

## License

Add a license of your choice (for example MIT) before making the repository public.
