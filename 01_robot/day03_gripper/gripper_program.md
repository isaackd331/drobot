# Gripper Program

---

### Cup_Grip
- Grasp
    - Input : DI10
    - Output : RG2-0 Width 80mm / 10N, DO10
- Release
    - Input : DI01
    - Output : RG2-0 Width 100mm / 10N, DO01

---

### Block_Grip
- Grasp
    - Input : DI10 & RG2-0 Width >= 40mm
    - Output : RG2-0 Width 35mm / 15N, DO10
- Release
    - Input : DI01 & RG2-0 Width <= 40mm
    - Output : RG2-0 Width 100mm / 15N, DO01