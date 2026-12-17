# Exp. No.: 7 – INPUT OUTPUT CHARACTERISTICS OF CE CONFIGURATION

**Date:**

## AIM:

To Plot the input and output characteristics of the transistor in CE mode, to determine the h - Parameters from the graph.

## APPARATUS REQUIRED:

| S.NO | ITEM | SPECIFICATION | QTY |
|---|---|---|---|
| 1 | Transistor | BC107/BC547 | 1 |
| 2 | Resistors | 1K | 2 |
| 3 | Regulated power supply | DUAL(0-30) V | 1 |
| 4 | Voltmeters | (0-1) V<br>(0-30) V | 1<br>1 |
| 5 | Ammeters | (0-10) mA<br>(0-250)µA | 1<br>1 |
| 6 | Bread board | - | 1 |
| 7 | connecting wires | - | 1 bunch |

## THEORY:

A NPN function transistor consist of a silicon (or germanium) crystal in which a layer of p – type silicon is sandwiched between two layers of N – type silicon. The arrow on emitter lead specifies the direction of the current flow when the emitter – base Junction is biased in the forward direction since the conductivity of the BJT depends on both the majority and minority carriers it is called bipolar device. In CE configuration base is the i/p terminal, collector is the o/p terminal and emitter is common to both input and output. The ratio of change in Ic to change in base current Ib is known as Current amplification factor or current gain.

## PROCEDURE:

### INPUT CHARACTERISTICS

1. Connect as per the circuit diagram.
2. Keep VCE constant (say 5v), vary VBE in steps of 0.1v and tabulate IB. Repeat for different constant values.
3. Plot VBE vs IB and find the h – parameters.

### OUTPUT CHARACTERISTICS

1. Connect as per the circuit diagram.
2. Keep IB constant, vary VCE in steps of 1V and tabulate IC. Repeat for different IB values.
3. Plot VCE vs Ic and find the h – parameters.

## CIRCUIT DIAGRAM
<img width="1222" height="531" alt="image" src="https://github.com/user-attachments/assets/db072551-b805-4123-a120-f6bf9c18f773" />

## FORMULEA USED:

- Input impedance, h<sub>ie</sub> = ∆V<sub>BE</sub> / ∆I<sub>B</sub> Ω, V<sub>CE</sub> constant
- Output admittance, h<sub>oe</sub> = ∆I<sub>C</sub> / ∆V<sub>CE</sub> mho, I<sub>B</sub> constant
- Forward current gain, h<sub>fe</sub> = ΔI<sub>C</sub> / ΔI<sub>B</sub>, V<sub>CE</sub> = constant
- Reverse voltage gain, h<sub>re</sub> = ΔV<sub>BE</sub> / ΔV<sub>CE</sub>, I<sub>B</sub> = constant

## INPUT CHARACTERISTICS:

| S.NO | VBE (V) at VCE = 0V | IB (μA) at VCE = 0V | VBE (V) at VCE = 5V | IB (μA) at VCE = 5V | VBE (V) at VCE = 10V | IB (μA) at VCE = 10V |
|---|---|---|---|---|---|---|
| 1 | 0.02 | 3.42 | 0.02 | 3.42 | 0.02 | 3.76 |
| 2 | 0.14 | 2.46 | 0.14 | 4.02 | 0.16 | 4.21 |
| 3 | 0.30 | 3.08 | 0.30 | 4.86 | 0.30 | 4.77 |
| 4 | 0.42 | 3.66 | 0.42 | 5.20 | 0.46 | 5.56 |
| 5 | 0.56 | 4.47 | 0.56 | 6.50 | 0.60 | 6.41 |
| 6 | 0.68 | 5.30 | 0.68 | 7.68 | 0.76 | 7.62 |
| 7 | 0.82 | 6.47 | 0.82 | 8.82 | 0.88 | 8.73 |
| 8 | 0.94 | 7.67 | 0.94 | 9.12 | 1.00 | 10.05 |
| 9 | 1.12 | 9.92 | 1.12 | 10.83 | 1.14 | 11.90 |
| 10 | 1.30 | 12.83 | 1.30 | 13.17 | 1.32 | 14.89 |

## OUTPUT CHARACTERISTICS:

| S.NO | VCE (V) at IB = 10μA | IC (mA) at IB = 10μA | VCE (V) at IB = 20μA | IC (mA) at IB = 20μA | VCE (V) at IB = 30μA | IC (mA) at IB = 30μA |
|---|---|---|---|---|---|---|
| 1 | 0.10 | 5.99 | 0.10 | 9.22 | 0.10 | 10.16 |
| 2 | 0.80 | 39.94 | 0.70 | 55.80 | 0.70 | 78.42 |
| 3 | 1.40 | 53.25 | 0.90 | 83.57 | 1.50 | 117.7 |
| 4 | 2.00 | 57.48 | 2.20 | 90.06 | 2.20 | 124.7 |
| 5 | 2.70 | 59.60 | 2.80 | 91.64 | 3.00 | 126.4 |
| 6 | 3.30 | 59.98 | 3.40 | 92.27 | 3.80 | 130.0 |
| 7 | 3.90 | 60.09 | 4.10 | 92.31 | 4.60 | 130.1 |
| 8 | 4.70 | 60.13 | 4.90 | 92.32 | 5.30 | 130.1 |
| 9 | 5.50 | 60.14 | 5.70 | 92.32 | 6.00 | 130.1 |
| 10 | 6.20 | 60.14 | 6.30 | 92.32 | 6.70 | 130.1 |


## MODEL GRAPH 
<img width="771" height="315" alt="image" src="https://github.com/user-attachments/assets/ce852cd9-2ebc-4f19-b86f-fecbe4c35a81" />

## CALCULATION OF h PARAMETERS:

### A) To find the parameter hfe (Current Gain):

**Step1:** Draw dotted vertical line corresponding to any constant Vce. This line will intersect the constant ib curves at different values of ic on Y- axis.

**Step:2** Note down the y- intercept corresponding to the constant ib curve.

**Step3:** Let the intersecting points be ic1 and ic2 on two different curves of Ibsay ib1 and ib2

**Step 4:** Calculate

$$h_{fe} = \left.\frac{\Delta i_c}{\Delta i_b}\right|_{v_{ce}\,=\,constant} = \frac{i_{c2}-i_{c1}}{i_{b2}-i_{b1}}$$

### B) To find the parameter hoe (Output Admittance):

**Step1:** Draw dotted vertical lines on one of the output characteristics curve corresponding to any two constant Vce values. This line will intersect the constant ib curves at different values of ic on Y-axis.

**Step 2:** Let the intersecting points be ic1 and ic2 on same curve of Ib constant

**Step3:** Calculate

$$h_{oe} = \left.\frac{\Delta i_c}{\Delta V_{ce}}\right|_{i_b\,=\,constant} = \frac{i_{c2}-i_{c1}}{V_{ce2}-V_{ce1}}$$

### C) To find the parameter hie (Input Impedance):

**Step1:** Draw dotted vertical lines on one of the input characteristics curve corresponding to any two constant ib1 and ib2 values.

**Step 2:** This line will intersect the constant Vce curves at different values of Vbe on Y- axis.

**Step 3:** Calculate

$$h_{ie} = \left.\frac{\Delta V_{be}}{\Delta i_b}\right|_{v_{ce}\,=\,constant} = \frac{V_{be2}-V_{be1}}{i_{b2}-i_{b1}}$$

### D) To find the parameter hre (Voltage Gain):

**Step1:** Draw dotted vertical line corresponding to any constant ib. This line will intersect the constant Vce curves at different values of Vbe on Y- axis.

**Step:2** Note down the y- intercept corresponding to the constant Vce curve.

**Step3:** Let the intersecting points be Vbe1 and Vbe2 on two different curves of Vce

**Step 3:** Calculate

$$h_{re} = \left.\frac{\Delta V_{be}}{\Delta V_{ce}}\right|_{i_b\,=\,constant} = \frac{V_{be2}-V_{be1}}{V_{ce2}-V_{ce1}}$$

## RESULT:

The input and output characteristics of transistor in CE mode is drawn and, the h parameters are calculated.

- Input impedance, h<sub>ie</sub> = Ω
- Output admittance, h<sub>oe</sub> = mho
- Forward current gain, h<sub>fe</sub> =
- Reverse voltage gain, h<sub>re</sub> =
