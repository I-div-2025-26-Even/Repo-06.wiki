### 7.1 MOTOR SIZING CALCULATIONS
# Motor and Adapter Selection

## 7.1 Motor Sizing Calculations

### A. Conveyor Motor Calculations

#### Conveyor Belt

- Length = 300 × 2 mm = 600 mm = 0.6 m
- Width = 80 × 2 mm = 160 mm = 0.16 m
- Thickness = 4 mm = 0.004 m

**Volume of Belt**

V = L × W × T

V = 0.6 × 0.16 × 0.004

V = 0.000384 m³

Assuming rubber belt density:

ρ = 1100 kg/m³

**Mass of Belt**

m = ρ × V

m = 1100 × 0.000384

m = 0.422 kg

---

#### Rollers

- Length = 360 mm = 0.36 m
- Diameter = 100 mm = 0.10 m
- Radius = 0.05 m

Volume of one roller:

V = πr²L

V = 3.14 × (0.05)² × 0.36

V = 0.002826 m³

Assuming hollow PVC roller:

Mass of one roller = 0.5 kg

For two rollers:

Total Roller Mass = 1.0 kg

---

#### Total Moving Mass

M = Belt Mass + Roller Mass

M = 0.422 + 1.0

M = 1.422 kg

---

#### Force Required

Assuming coefficient of friction:

μ = 0.2

F = μMg

F = 0.2 × 1.422 × 9.81

F = 2.79 N

---

#### Torque Required

Roller Radius = 0.05 m

T = F × r

T = 2.79 × 0.05

T = 0.1395 N·m

T = 139.5 N-mm

---

#### Including Factor of Safety

Factor of Safety (FOS) = 1.5

Total Torque

= 139.5 × 1.5

= 209.25 N-mm

---

#### Motor Selection

Required Torque = **209 N-mm**

Selected Motor:

- 12V DC Geared Motor
- Speed = 30 RPM
- Torque = 3 kg-cm

Motor Torque:

3 kg-cm = 294 N-mm

30rpm dc motor is suitable.

---

### B. Rotating Platform Motor Calculations

#### Platform Dimensions

- Diameter = 150 mm
- Radius = 75 mm = 0.075 m
- Thickness = 4 mm
- Number of Plates = 3

---

#### Volume of One Plate

V = πr²t

V = 3.14 × (0.075)² × 0.004

V = 0.00007065 m³

---

#### Mass of One Plate

Density of Acrylic:

ρ = 1190 kg/m³

m = ρV

m = 1190 × 0.00007065

m = 0.084 kg

---

#### Total Mass of Three Plates

M = 3 × 0.084

M = 0.252 kg

---

#### Additional Load

Motor mount, shaft, fasteners, and object load:

Additional Mass = 0.35 kg

---

#### Total Rotating Mass

M = 0.252 + 0.35

M = 0.602 kg

---

#### Rotational Force

F = Mg

F = 0.602 × 9.81

F = 5.91 N

---

#### Torque Required

T = F × r

T = 5.91 × 0.075

T = 0.443 N·m

T = 443 N-mm

---

#### Including Factor of Safety

FOS = 1.5

Total Torque

= 443 × 1.5

= 664.5 N-mm

---

#### Motor Selection

Required Torque = **665 N-mm**

Selected Motor:

- NEMA 17 Stepper Motor
- Torque = 4.8 kg-cm
- Current Rating = 2.5 A

Motor Torque:

4.8 kg-cm = 470 N-mm

For improved reliability and future loading:

10rpm Dc motor
---


## Final Motor Selection

| Component | Required Torque | Selected Motor |
|------------|----------------|----------------|
| Conveyor System | 209 N-mm | 12V DC Geared Motor (30 RPM, 3 kg-cm) |
| Rotating Platform | 665 N-mm |  10 rpm Dc motor |

## Prototype Images

### Conveyor System

<img width="812" height="557" alt="image" src="https://github.com/user-attachments/assets/cfebdccb-a13d-4534-b38b-9feb1be8e162" />


### Rotating Platform

<img width="1080" height="1219" alt="image" src="https://github.com/user-attachments/assets/4b998658-d7bb-4cbe-a7d8-56092563fc19" />



