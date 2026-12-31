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

--- 

### bit

- 0 / 1의 2진 신호(off / on)
- 2 bits 체계에서는 신호 4개를 만들 수 있음(00, 01, 10, 11)
- 예제(Grip_All)
    - 00 : Release
        - Input : DI00
        - Output : RG2-0 Width 100mm / 10N, DO00
    - 01 : Cup Grasp
        - Input : DI01
        - Output : RG2-0 Width 80mm / 10N, DO01
    - 10 : Block Grasp
        - Input : DI10
        - Output : RG2-0 Width 40mm / 15N, DO10
    - 11 : Board Marker Grasp
        - Input : DI11
        - Output : RG2-0 Width 20mm / 20N, DO11z