# AI-Based Self-Healing Solar Microgrid with Predictive Fault Detection and Automatic Power Restoration

BE project, Electrical Engineering, Savitribai Phule Pune University (2026-27)
Team of 4 · Guide: Mr. Navnath S. Govekar
**Status: ongoing (Stage I complete: design, literature review and plan)**

## Problem
Solar microgrids face variable generation and sudden faults. Conventional protection reacts only after a fault, may interrupt healthy loads, and restoration is manual and slow.

## Aim
Design a low-voltage solar microgrid that detects faults early, isolates only the faulty section using relays, keeps critical loads supplied, and restores power automatically after the fault is cleared and verified.

## How it works
1. **Measure:** sensors read voltage and current on each bus (temperature and irradiance are also planned).
2. **Detect:** an AI/ML model classifies normal operation, short-circuit faults, overloads and low-solar conditions.
3. **Isolate:** the controller opens the relay of only the faulty section.
4. **Restore:** critical loads are restored first, using a tie-switch and a backup feeder, after the fault clears and is verified.

## Proposed hardware (12V prototype)
| Part | Role |
|---|---|
| 12V 20W solar panel + PWM charge controller | Power source |
| 12V 7Ah battery | Energy storage |
| ESP32 | Reads sensors and controls relays |
| INA219 sensors (I2C) | Voltage and current on three buses |
| 4-channel relay module | Isolation, load shedding, tie-switch and backup feeder |
| DC-DC buck converter | 5V supply for relays |
| Critical load (LED strip, fan) and non-critical load (bulb) | Load priority demonstration |
| Fault injection switches with high-wattage resistors | Safe short-circuit and overload tests |

## AI approach (under evaluation)
- **Fault detection:** XGBoost and Random Forest classifiers are being compared.
- **Power restoration:** a Deep Q-Network (DQN) is being evaluated for choosing relay actions.
- Accuracy will be reported only after testing on unseen data.

## Plan
- [x] Literature review and research gap
- [x] System design and block diagram
- [ ] Simulation in MATLAB/Simulink
- [ ] Data collection and model training
- [ ] ESP32 prototype build
- [ ] Testing: detection accuracy, isolation time, restoration time

## Safety
This is a 12V learning prototype, not a certified protection device. Faults are injected through high-wattage resistors with a fuse, never by shorting the battery directly.

## Documents
- 📄 [Project Stage-I Report (PDF)](Project_Stage_I_Report_Merged_(1).pdf)
- 📊 [Project Presentation (PPTX)](Project%20PPT.pptx)

## Author
Aryan Suryawanshi · [Portfolio](https://aryanssuryawanshi.github.io) · [LinkedIn](https://www.linkedin.com/in/aryan-s-suryawanshi)
