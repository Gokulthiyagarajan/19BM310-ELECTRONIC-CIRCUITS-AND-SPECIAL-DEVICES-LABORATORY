# Exp. No.: 3 – INPUT OUTPUT CHARACTERISTICS OF CB CONFIGURATION

**Date:**

## AIM:

To Plot the input and output characteristics of the transistor in CB mode, to determine the h - Parameters from the graph.

## APPARATUS REQUIRED:

| SN | ITEM | SPECIFICATION | QTY |
|---|---|---|---|
| 1 | Transistor | BC107/BC547 | 1 |
| 2 | Resistors | 1K Ω | 2 |
| 3 | Regulated power supply | (0-30) V | 1 |
| 4 | Voltmeters | (0-1) V<br>(0-30) V | 1<br>1 |
| 5 | Ammeters | (0-10) mA<br>(0-30) mA | 1<br>1 |
| 6 | Bread board & connecting wires | - | 1 |

## FORMULA USED:

- Input impedance, h<sub>ib</sub> = ∆V<sub>EB</sub> / ∆I<sub>E</sub> Ω, V<sub>CB</sub> CONSTANT
- Output admittance, h<sub>ob</sub> = ∆I<sub>C</sub> / ∆V<sub>CB</sub> mho, I<sub>E</sub> CONSTANT
- Forward current gain, h<sub>fb</sub> = ΔI<sub>C</sub> / ΔI<sub>E</sub>, V<sub>CB</sub> = const
- Reverse voltage gain, h<sub>rb</sub> = ΔV<sub>EB</sub> / ΔV<sub>CB</sub>, I<sub>E</sub> = const

## THEORY:

A NPN function transistor consist of a silicon (or germanium) crystal in which a layer of p – type silicon is sandwiched between two layers of N – type silicon. The arrow on emitter lead specifies the direction of the current flow when the emitter – base function is biased in the forward direction since the conductivity of the BJT depends on both the majority and minority carriers it is called bipolar device. In CE configuration emitter is the i/p terminal, collector is the o/p terminal and base is common to both input and Output.

## INPUT CHARATERISTICS

<table>
<tr><th colspan="2">VCB = 5V</th><th colspan="2">VCB = 10V</th><th colspan="2">VCB = 15V</th></tr>
<tr><th>VEB (V)</th><th>IE (mA)</th><th>VEB (V)</th><th>IE (mA)</th><th>VEB (V)</th><th>IE (mA)</th></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
</table>

## OUTPUT CHARACTERISTICS:

<table>
<tr><th colspan="2">IE = 1 mA</th><th colspan="2">IE = 2.5 mA</th><th colspan="2">IE = 5 mA</th></tr>
<tr><th>VCB (V)</th><th>IC (mA)</th><th>VCB (V)</th><th>IC (mA)</th><th>VCB (V)</th><th>IC (mA)</th></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>&nbsp;</td><td></td><td></td><td></td><td></td><td></td></tr>
</table>

## PROCEDURE:

### INPUT CHARACTERISTICS

1. Connect as per the circuit diagram.
2. Keep VCB constant (say 5v), vary VEB in steps of 0.1v and tabulate IB. Repeat for 10v, 15v, etc.
3. Plot VBE vs Ie for a constant VCb and find the h-parameters.

### OUTPUT CHARACTERISTICS

1. Connect as per the circuit diagram.
2. Keep IE constant, vary VCB in step IV and tabulate IC. Repeat for different constant values.
3. Plot VCB vs Ic for a constant IE and find the h-parameters.

## CALCULATION OF h PARAMETERS:

### A) To find the parameter hfe (Current Gain):

**Step1:** Draw dotted vertical line corresponding to any constant Vcb. This line will intersect the constant ie curves at different values of ic on Y- axis.

**Step:2** Note down the y- intercept corresponding to the constant ie curve.

**Step3:** Let the intersecting points be ic1 and ic2 on two different curves of Ie say ie1 and ie2

**Step 4:** Calculate

$$h_{fb} = \left.\frac{\Delta i_c}{\Delta i_e}\right|_{v_{cb}\,=\,constant} = \frac{i_{c2}-i_{c1}}{i_{e2}-i_{e1}}$$

### B) To find the parameter hob (Output Admittance):

**Step1:** Draw dotted vertical lines on one of the output characteristics curve corresponding to any two constant Vcb values. This line will intersect the constant ie curves at different values of ic on Y- axis.

**Step 2:** Let the intersecting points be ic1 and ic2 on same curve of Ie constant

**Step 3:** Calculate

$$h_{oe} = \left.\frac{\Delta i_c}{\Delta V_{cb}}\right|_{i_e\,=\,constant} = \frac{i_{c2}-i_{c1}}{V_{cb2}-V_{cb1}}$$

### C) To find the parameter hib (Input Impedance):

**Step1:** Draw dotted vertical lines on one of the input characteristics curve corresponding to any two constant Veb1 and Veb2 values.

**Step 2:** This line will intersect the constant Vcb curve at different values of ie on Y- axis.

**Step 3:** Calculate

$$h_{ib} = \left.\frac{\Delta V_{eb}}{\Delta i_e}\right|_{v_{cb}\,=\,constant} = \frac{V_{eb2}-V_{eb1}}{i_{e2}-i_{e1}}$$

### D) To find the parameter hrb (Voltage Gain):

**Step1:** Draw dotted vertical lines on input characteristics curves corresponding to any two constant Vcb1 and Vcb2 values.

**Step 2:** This line will intersect the constant Vcb curve at different values of Veb on Y- axis.

**Step 3:** Calculate

$$h_{rb} = \left.\frac{\Delta V_{eb}}{\Delta V_{cb}}\right|_{i_e\,=\,constant} = \frac{V_{eb2}-V_{eb1}}{V_{cb2}-V_{cb1}}$$

## RESULT:

Thus the input , output characteristic of BJT in common base mode is drawn , h – Parameter values are found.
