# 🤖 Robotic Arm Torque Calculation & Motor Selection

## 📌 Overview
This project calculates the torque required at each joint of a 2-segment robotic arm to lift specific payloads (1 kg and 2 kg). It also determines whether the motors used in a previous project can handle the increased load with or without additional gearing, and discusses the drawbacks and possible solutions.

---

## 📐 System Specifications

- **Segment 1 length**: 10 cm (0.1 m)
- **Segment 2 length**: 15 cm (0.15 m)
- **Load 1**: 1 kg (at end of Segment 2)
- **Load 2**: 2 kg (at mid of Segment 2)
- **Gravity**: 9.81 m/s²

---

## 🧮 Torque Calculations

**Formula**:
```
Torque (Nm) = mass (kg) × gravity (9.81 m/s²) × distance (m)
```

### Joint 1 (Base Motor)
Carries **both** loads.

- Load 1:  
  `T1 = 1 × 9.81 × 0.25 = 2.45 Nm`
- Load 2:  
  `T2 = 2 × 9.81 × 0.175 = 3.43 Nm`

**Total torque**:
```
T_base = 2.45 + 3.43 = 5.88 Nm
```

### Joint 2 (Elbow Motor)
Carries **Segment 2 loads only**.

- Load 1:  
  `T1 = 1 × 9.81 × 0.15 = 1.47 Nm`
- Load 2:  
  `T2 = 2 × 9.81 × 0.075 = 1.47 Nm`

**Total torque**:
```
T_elbow = 1.47 + 1.47 = 2.94 Nm
```

---

## ⚙️ Motor Selection

| Motor Model       | Max Torque (Nm) | Suitable for 1kg | Suitable for 2kg | Notes |
|-------------------|-----------------|------------------|------------------|-------|
| MG996R Servo      | ~1.0            | ❌               | ❌               | Too weak |
| DS3218 Servo      | ~2.0            | ❌               | ❌               | Insufficient torque |
| JX PDI-6221MG     | ~3.0            | ✅ (elbow only)  | ❌               | Barely meets elbow torque |
| NEMA 17 + Gearbox | ~3.5            | ✅ (elbow)       | ❌               | Needs higher ratio for 2kg |
| NEMA 23 + Gearbox | ~6–10           | ✅               | ✅               | Best for heavy load |

---

## ❓ Can the Same Motors Lift 2 kg with Gears?
Yes, but **only** with significant gear reduction (e.g., 10:1 or 20:1).  
**Trade-offs**:
- ✅ Increased torque
- ❌ Slower movement
- ❌ Higher weight and mechanical complexity
- ❌ Increased backlash (reduced precision)

---

## 🚧 Potential Drawbacks & Solutions

| Drawback                      | Solution |
|--------------------------------|----------|
| Slower speed due to gears      | Balance torque vs. speed by adjusting ratio |
| Overheating motors             | Use higher-torque motors, cooling systems |
| Increased system weight        | Use lightweight materials for arm and gearbox |
| Backlash from gears            | Use high-quality, low-backlash gearboxes |

---

## 📚 References
- [Torque - Wikipedia](https://en.wikipedia.org/wiki/Torque)
- [Newton’s Laws of Motion](https://en.wikipedia.org/wiki/Newton%27s_laws_of_motion)
- [Servo Motor Selection Guide (Pololu)](https://www.pololu.com/category/23/rc-servos)

---

## 📌 Conclusion
For lifting **1 kg**, medium-torque servos can suffice for the elbow, but the base requires a higher torque motor.  
For lifting **2 kg**, higher torque motors or motors with gear reduction are essential. The trade-off with gears is reduced speed and possible backlash, which must be addressed with careful mechanical design.
