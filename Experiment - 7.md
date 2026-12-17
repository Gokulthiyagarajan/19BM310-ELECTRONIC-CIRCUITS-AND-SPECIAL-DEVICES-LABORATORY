# Exp. No.: 2 – INPUT OUTPUT CHARACTERISTICS OF CE CONFIGURATION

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

## FORMULEA USED:

- Input impedance, h<sub>ie</sub> = ∆V<sub>BE</sub> / ∆I<sub>B</sub> Ω, V<sub>CE</sub> constant
- Output admittance, h<sub>oe</sub> = ∆I<sub>C</sub> / ∆V<sub>CE</sub> mho, I<sub>B</sub> constant
- Forward current gain, h<sub>fe</sub> = ΔI<sub>C</sub> / ΔI<sub>B</sub>, V<sub>CE</sub> = constant
- Reverse voltage gain, h<sub>re</sub> = ΔV<sub>BE</sub> / ΔV<sub>CE</sub>, I<sub>B</sub> = constant

## INPUT CHARATERISTICS:

<table>
<tr><th colspan="2">VCE = 0V</th><th colspan="2">VCE = 5V</th><th colspan="2">VCE = 10V</th></tr>
<tr><th>VBE (V)</th><th>IB (μA)</th><th>VBE (V)</th><th>IB (μA)</th><th>VBE (V)</th><th>IB (μA)</th></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
</table>

## OUTPUT CHARACTERISTICS:

<table>
<tr><th colspan="2">IB = 10 μA</th><th colspan="2">IB = 20 μA</th><th colspan="2">IB = 30μA</th></tr>
<tr><th>VCE (V)</th><th>IC (mA)</th><th>VCE (V)</th><th>IC (mA)</th><th>VCE (V)</th><th>IC (mA)</th></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
</table>

## PROCEDURE:

### INPUT CHARACTERISTICS

1. Connect as per the circuit diagram.
2. Keep VCE constant (say 5v), vary VBE in steps of 0.1v and tabulate IB. Repeat for different constant values.
3. Plot VBE vs IB and find the h – parameters.

### OUTPUT CHARACTERISTICS

1. Connect as per the circuit diagram.
2. Keep IB constant, vary VCE in steps of 1V and tabulate IC. Repeat for different IB values.
3. Plot VCE vs Ic and find the h – parameters.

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
