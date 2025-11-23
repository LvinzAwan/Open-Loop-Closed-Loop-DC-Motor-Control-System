# Open-Loop & Closed-Loop DC Motor Control System  
**October 2024 – November 2024**

## Overview  
Designed and built a fully analog DC motor control system—from simulation to final hardware implementation. The project features both **open-loop PWM control** and a **closed-loop analog PID control system** to regulate motor speed dynamically.

---

## Technical Implementation  

### ✅ Key Components & Circuits  
- **Analog PID Controller**: Implemented using **LM324 op-amps** for Proportional (P), Integral (I), Derivative (D), and full PID configurations.  
- **PWM Generator**: Built with an **IC 555 timer** and refined using op-amp-based signal shaping for clean, stable duty cycle control.  
- **Signal Conditioning**: Added filtering and scaling stages to ensure noise-free, precise waveform generation.  
- **Speed Feedback**: Integrated an **LM2917 Frequency-to-Voltage (F-to-V) converter** to translate motor tachometer pulses into a DC voltage proportional to speed.  
- **Closed-Loop Operation**: System automatically adjusts PWM output based on real-time speed feedback to maintain the desired setpoint—even under varying mechanical loads.

### 🔧 Control Features  
- Manual PWM adjustment (open-loop mode)  
- Automatic speed regulation (closed-loop mode)  
- Tunable PID gains for performance optimization  

---

## Development Process  
1. **Simulation**: Designed and tested circuit behavior in **Circuit Wizard**.  
2. **Breadboarding**: Validated functionality and tuned component values on a breadboard.  
3. **Hardware Finalization**: Soldered the complete system onto a **perforated PCB** for durability and stable operation.

---

## Video Demo


https://github.com/user-attachments/assets/f11d3e95-ebfd-45e8-94ee-0810e7405b59



---
## Outcome  
A fully functional **analog DC motor control system** that:  
- Responds smoothly to user-defined speed changes  
- Maintains target speed under load disturbances  
- Demonstrates that **classic PID control can be realized entirely with discrete analog components**—no microcontrollers or digital logic required  
