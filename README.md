# DC-DC boost converter 12 V → 24 V

## 1. Circuit characteristics

The converter has the following characteristics:
- input voltage 12 V, from a 12 V / 2 A adapter;
- output voltage 24 V, adjustable with the trimmer RV1 between 22.5 V and 27.5 V;
- output current 0.35 A, output power 8.4 W;
- switching frequency 95.6 kHz;
- peak current mode control, with the current through M1 limited at 2.7 A;
- soft-start;
- overvoltage protection at the output, at about 30.6 V;
- reverse polarity protection (D5) and a 1.6 A fuse (F1);
- LED that shows when the output is on;
- 11 test points for measurements on the board;

The board uses only THT parts. The circuit was simulated in LTspice and the board was designed in KiCad.

## 2. Circuit description

The converter is a boost with peak current mode control. U1 (UC3843) turns M1 (IRFZ44N) on and off at a fixed frequency, and the voltage loop sets the peak current through L1.

### Schematic

![Schematic](Poze/schema_electrica.png)

*Schematic (KiCad)*

The circuit blocks are:
- input and protection (J1, F1, D5, C1, C2), which takes the 12 V from the adapter and protects the board against short circuit and reverse polarity;
- power stage (L1, M1, D1, R13), which steps the voltage up from 12 V to 24 V;
- output (C3, C4, C5, R5, D3, J2), which filters the output voltage and shows it with LED D3;
- feedback and loop compensation (R2, R3, RV1, R9, C9, C8), which brings the output voltage to the FB pin and keeps the voltage loop stable;
- controller and its supply (U1, R1, C6, C7, C11), which drives M1 and filters the supply of U1;
- oscillator and slope compensation (R10, C12, Q1, R11, R12), which set the frequency and add the ramp needed when D > 0.5;
- gate drive (R7, R8), through which U1 drives the gate of M1, while R8 keeps M1 off when U1 is not powered;
- current sense (R14, C10), which filters the voltage across R13 before the CS pin;
- soft-start (R15, C13, Q2, D4), which makes the output rise slowly at power-up;
- overvoltage protection (D2, R4), which takes over the feedback if R2 opens;
- test points TP1 … TP11;

### Operation

When M1 is on, the current through L1 rises and L1 stores energy. When M1 turns off, the current from L1 flows through D1 into C3, C4 and the load, and the voltage of L1 adds to the input voltage => the output voltage is higher than the input voltage.

At the start of each cycle U1 turns M1 on. The voltage across R13 reaches the CS pin through R14 – C10. When V(CS) reaches the threshold (V(comp) − 1.4 V) / 3, U1 turns M1 off.

The output voltage reaches the FB pin through the divider R2 – R3 – RV1, and U1 keeps FB at 2.5 V:

Vout drops => V(comp) rises => the peak current through L1 rises => Vout returns to 24 V

D > 0.5 => Q1 takes the ramp from C12 and adds it to the current signal through R12 => the current loop stays stable.

At power-up C13 charges slowly through R15, and Q2 keeps V(comp) at most 0.6 V above V(ss) => the current rises slowly and Vout rises without overshoot.

If R2 opens, D2 conducts => Vout stops at about 30.6 V.

## 3. Calculations

The calculations are done for Vin = 12 V, Vout = 24 V, Iout = 0.35 A, VF = 0.5 V (D1) and an estimated efficiency η = 91 %. The full calculation, step by step, is in [Calcul_Analitic.docx](Calcul_Analitic.docx).

Duty cycle:

D = 1 − Vin / (Vout + VF) = 1 − 12 / (24 + 0.5) = 0.51

Input current:

Iin = Pout / (η · Vin) = 8.4 / (0.91 · 12) = 0.77 A

Switching frequency:

f = 1.72 / (R10 · C12) = 1.72 / (10 kΩ · 1.8 nF) = 95.6 kHz => T = 10.47 µs, ton = D · T = 5.34 µs

Current through L1:

ΔI = Vin · ton / L1 = 12 · 5.34 µs / 100 µH = 0.64 A => IL = 0.45 … 1.09 A => continuous conduction mode

Current sense. R12 and R14 make a divider: the CS pin gets 0.773 of the voltage across R13 and 0.227 of the ramp from the emitter of Q1 (1.42 V at the current peak):

V(CS) = 0.773 · R13 · Ipeak + 0.227 · 1.42 V = 0.773 · 0.33 · 1.09 + 0.32 = 0.60 V < 1 V => V(comp) = 1.4 + 3 · 0.60 = 3.2 V

Current limit (V(CS) = 1 V):

ILIM = (1 − 0.32) / (0.773 · 0.33) = 2.7 A

Slope compensation:

Sf = (Vout + VF − Vin) / L1 · R13 · 0.773 = 12.5 V / 100 µH · 0.33 · 0.773 = 31.9 mV/µs

Se = 1.6 V / 10.47 µs · 0.227 = 34.7 mV/µs

Se / Sf = 1.09 > 0.5 => the current loop is stable

Output voltage:

Vout = 2.5 · (1 + R2 / (R3 + RV1)) = 2.5 · (1 + 20 / (2 + 0.33)) = 23.96 V

RV1 = 0 => Vout = 27.5 V; RV1 = 500 Ω => Vout = 22.5 V

Output voltage ripple, with C3 ∥ C4 = 440 µF and ESR = 60 mΩ:

ΔVout = Iout · D / (C · f) + Ipeak · ESR = 4 mV + 65 mV = 70 mV

Voltage loop:

fRHP = (1 − D)² · RL / (2π · L1) = 0.49² · 68.6 / (2π · 100 µH) = 26.2 kHz => fc = fRHP / 10 = 2.6 kHz

At fc the power stage has a gain of 0.089 => R9 = R2 / 0.089 = 225 kΩ => R9 = 220 kΩ

fz = 1 / (2π · R9 · C9) = 329 Hz, fp = 1 / (2π · R9 · C8) = 32.9 kHz

Soft-start:

τ = R15 · C13 = 100 kΩ · 0.47 µF = 47 ms => Vout reaches 24 V after about 34 ms

Overvoltage protection:

VOVP = VZ + R4 · I + 2.5 V = 27 + 1 kΩ · 1.07 mA + 2.5 = 30.6 V

Efficiency, with 0.84 W total losses:

η = Pout / (Pout + Plosses) = 8.4 / (8.4 + 0.84) = 90.9 %

## 4. Simulations

The simulations are done in LTspice. U1 is simulated with the LT1243 model. The load is R6 = 68.6 Ω (0.35 A at 24 V), and the adapter voltage rises from 0 to 12 V in 1 ms.

![LTspice schematic](Poze/schema_ltspice.png)

*LTspice schematic*

### 4.1 Start-up

`.tran 0 60m 0 100n`, Vin = 12 V, RV1 = 330 Ω

![Start-up](Poze/sim_01_pornire.png)

*Start-up: V(out), V(ss), V(comp), I(L1)*

V(comp) follows V(ss) => the current through M1 rises slowly => Vout reaches 24 V at about 37 ms, without overshoot.

The 7 A peak at power-up is C3 and C4 charging from the adapter, through L1 and D1.

### 4.2 Steady state

`.tran 0 60m 0 100n`, window 50.00 … 50.05 ms

![Steady state](Poze/sim_02_regim_permanent.png)

*Steady state: V(rtct), V(gate), V(sw), I(L1), V(isense)*

- Vout = 23.958 V, with a ripple of 64.1 mV;
- efficiency = 93.56 %;
- I(L1) = 0.403 … 1.077 A, it does not reach 0 A => continuous conduction mode;
- the I(L1) peaks are equal from one cycle to the next => the slope compensation works;
- f = 89.78 kHz, a bit lower than the calculated 95.6 kHz, because of the LT1243 model;

### 4.3 Input voltage 9 … 15 V

`.step param V_Adaptor 9V 15V 1`

![Vin 9 … 15 V](Poze/sim_03_vin_9-15V.png)

*V(out) for Vin = 9 … 15 V*

All curves end at 23.958 V => Vout does not depend on Vin. The efficiency is between 91.30 % (at 9 V) and 94.35 % (at 15 V).

### 4.4 Load step

`.tran 0 80m 0 100n`, the load drops to half at 60 ms and returns at 70 ms

![Load step](Poze/sim_04_salt_sarcina.png)

*Load step: V(out), I(L1)*

The current through L1 changes in about 0.2 ms, without oscillations => Vout stays between 23.914 V and 24.010 V, a change below 0.25 %.

### 4.5 Overvoltage protection

`.tran 0 60m 0 100n`, R2 = 1G (R2 open)

![Overvoltage protection](Poze/sim_05_ovp.png)

*R2 open: V(out), V(fb), I(D2), V(comp)*

D2 starts to conduct at about 27 V and brings V(fb) to 2.5 V => Vout stops at 30.57 V, close to the calculated 30.6 V.

### 4.6 Adjustment with RV1

`.step param Rtrim list 1 250 330 500`

![Adjustment with RV1](Poze/sim_06_trimmer_rv1.png)

*V(out) for RV1 = 1, 250, 330 and 500 Ω*

When RV1 rises, Vout drops: from 27.49 V (1 Ω) to 22.50 V (500 Ω). 24 V is obtained with RV1 of about 330 Ω.

### 4.7 Reverse polarity

`.tran 0 60m 0 100n`, V_Adaptor = −12 V

![Reverse polarity](Poze/sim_07_mufa_inversata.png)

*Reverse polarity: V(jack), V(in), I(D5), V(out)*

D5 takes the current and keeps V(in) at −1.1 V => the rest of the circuit does not get −12 V, and on the board F1 (1.6 A) blows.

## 5. PCB

The board was designed in KiCad, on 2 layers, with a size of 72.4 × 57.0 mm and a thickness of 1.6 mm. All tracks are on F.Cu. The GND zone is on both layers, and the two layers are connected with 49 vias.

### Track width

The track width was chosen by the current in each net:
- 2.0 mm (Power class) for JACK, IN, SW, OUT and CTRL, which carry the power current: 0.77 A average at the input and 1.09 A peak through L1 and M1;
- 0.8 … 1.0 mm for DRV and GATE, which carry the current that charges the gate of M1 (about 0.3 A peaks);
- 0.8 mm for VCC (18 mA);
- 0.5 mm (Default class) for the signals: FB, COMP, RTCT, ISENSE, VREF, SS;

### KiCad design rules

Rules set in Board Setup:
- minimum clearance 0.2 mm;
- net classes Default (0.5 mm) and Power (2.0 mm), with a minimum track width of 0.25 mm;
- GND vias 0.8 / 0.4 mm, minimum via 0.6 / 0.3 mm;
- minimum copper to board edge clearance 1.1 mm;
- GND zone: 0.5 mm clearance to other nets, minimum width 0.5 mm, thermal relief 0.5 / 0.6 mm;
- silkscreen text: minimum height 1.0 mm, thickness 0.15 mm;

![Tracks on F.Cu](Poze/pcb_trasee_fcu.png)

*Tracks on F.Cu*

![Ground plane on B.Cu](Poze/pcb_plan_masa_bcu.png)

*Ground plane on B.Cu* 

![3D Viewer, top view](Poze/pcb_3d_sus.png)

*3D Viewer: top view*

![3D Viewer, perspective](Poze/pcb_3d_perspectiva.png)

*3D Viewer: perspective*

## 6. Board overview

The adapter (12 V, center positive) is connected to J1, and the load to J2. LED D3 lights up when the output is on, and Vout is adjusted with RV1 (VOUT REGLAJ on the board).

Test points, with the values from the simulation:
- TP1 IN: input voltage after F1;
- TP2 VCC: supply of U1, about 11.9 V;
- TP3 VREF: reference of U1, about 4.9 V;
- TP4 RTCT (RT on the board): oscillator ramp, 1.10 … 2.80 V;
- TP5 GATE: gate of M1, 0 … 11.7 V;
- TP6 SW: drain of M1, 0 … 24.5 V;
- TP7 CTRL (CS on the board): voltage across R13, proportional to the current through M1;
- TP8 COMP: error amplifier output, about 3.1 V;
- TP9 OUT: output voltage, 23.96 V;
- TP10 and TP11: GND;

The Gerber and drill files are ready for manufacturing.

## 7. Repository files

- `KiCad/`: the KiCad project (schematic and PCB) and the boost_lib library, with the footprints and 3D models for J1 and L1;
- `KiCad/Fabricatie/`: Gerber and drill files;
- `LTspice/`: the main simulation (Convertor_boost_12-24V.asc) and the variants for load step, overvoltage protection, RV1 adjustment and reverse polarity;
- `BOM_DC_DC_Converter12V.xlsx`: parts list (BOM), with footprints, TME codes and prices;
- `Calcul_Analitic.docx`: the full calculation, step by step (in Romanian);
- `Prezentare.docx`: the presentation of the project (in Romanian);
- `Poze/`: the pictures used in this README;
