# 🛠 Automatic Can Crusher using 3.5 RPM DC Motor

## 7. Motor and Adapter Selection

---

# 7.1 MOTOR SIZING CALCULATIONS

## X-AXIS MOTOR CALCULATIONS:

Mass of acrylic parts ≈ 1.2 kg  
Mass of aluminium plate ≈ 0.6 kg  
Mass of nylon parts ≈ 0.3 kg  
Mass of foam board base ≈ 0.5 kg  

Total mass to be moved ≈ 2.6 kg  

Total weight = 2.6 × 9.81 = 25.5 N  

Assume coefficient of friction, μ = 0.3  

Horizontal force required:

F = μ × W  
F = 0.3 × 25.5 = **7.65 N**

Assume lead screw / shaft radius = 10 mm = 0.01 m  

Torque required:

T = F × r  
T = 7.65 × 0.01 = **0.0765 N·m**

Adding Factor of Safety (FOS = 2):

T_required = 0.0765 × 2 = **0.153 N·m**

---

## DC MOTOR SELECTED:

We selected a **3.5 RPM DC Gear Motor** which provides:

- Rated Torque ≈ **1.5 N·m**
- Voltage = **12V**
- Speed = **3.5 RPM**

> Since available torque (1.5 N·m) >> required torque (0.153 N·m),  
> The motor is **SAFE and SUITABLE**.

---

# 7.2 ADAPTER SELECTION

Motor Voltage = **12V**  
Motor Current ≈ **2A**

Power required:

P = V × I  
P = 12 × 2 = **24 W**

---
## ADAPTER SELECTED:
> **12V, 2A DC Adapter**
This adapter is sufficient to drive the 3.5 RPM DC motor safely.



