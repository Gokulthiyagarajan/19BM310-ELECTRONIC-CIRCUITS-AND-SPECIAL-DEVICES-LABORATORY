# Exp. No.: 3 – CHARACTERISTICS OF JFET

**Date:** 

## AIM:

To plot the drain and transfer characteristics of JFET, to find drain resistance, Trans-conductance, pinch off voltage, I<sub>DSS</sub> and also to simulate the same using MULTISIM software.

## APPARATUS REQUIRED:

| S.NO | ITEM | SPECIFICATION | QTY |
|---|---|---|---|
| 1 | FET BFW10 | BFW10 | 1 |
| 2 | Resistors | 100KΩ<br>1KΩ | 1<br>1 |
| 3 | Regulated dual power supply | (0-30) V | 1 |
| 4 | Voltmeters | (0-30) V, (0-10) V | Each 1 |
| 5 | Ammeters | (0-30) mA | 1 |
| 6 | Bread board & connecting wires | - | |

## THEORY:

Field effect transistor is a semiconductor device that depends for its operation on the control of current by an electric field. Its operation depends on the flow of majority carriers only. It is therefore a unipolar device. It exhibits a high input resistance. An N-channel JFET consists of a N-type bar is sandwiched between two heavily doped P-type regions. Due to the concentration gradient, the depletion region is formed. On both sides of the semiconductor bar the ohmic contacts are made. One terminal is called source & other is called drain. Both the p-type regions are connected together.

## PROCEDURE:

### DRAIN CHARACTERISTICS

1. Connections are made as per the circuit diagram.
2. Gate – source voltage V<sub>GS</sub> is kept constant (say -1V), drain voltage V<sub>DS</sub> is varied in steps of 1V and the corresponding drain current I<sub>D</sub> values are tabulated.
3. The above procedure is repeated for V<sub>GS</sub> = -2V, 0V.
4. The graph is plotted V<sub>DS</sub> and I<sub>D</sub> for a constant V<sub>GS</sub>.
5. The drain resistance is found from the graph.

$$r_d = \frac{\Delta V_{DS}}{\Delta I_D}$$

### TRANSFER CHARACTERISTICS

1. Connections are made as per the circuit diagram.
2. Drain – source voltage V<sub>DS</sub> is kept constant (say 5V), the gate – source voltage V<sub>GS</sub> is varied in steps of 1V (-VE voltage) and the corresponding drain current I<sub>D</sub> values are tabulated.
3. The above procedure is repeated for V<sub>DS</sub> = 10V, 15V.
4. Graph is plotted between V<sub>GS</sub> and I<sub>D</sub> for a constant V<sub>DS</sub>.
5. The transconductance is found from the graph.

$$g_m = \frac{\Delta I_D}{\Delta V_{GS}}$$


## CIRCUIT DIAGRAM:
<img width="747" height="330" alt="Untitled Design" src="https://github.com/user-attachments/assets/b04ee8a8-720f-47bd-92cc-7b146c746e64" />


## DRAIN CHARACTERISTICS:

| S.NO | VDS (V) at VGS = 0V | ID (mA) at VGS = 0V | VDS (V) at VGS = -1V | ID (mA) at VGS = -1V | VDS (V) at VGS = -2V | ID (mA) at VGS = -2V |
|---|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 2 | 2.5 | 2 | 2.5 | 1.6 | 2.5 | 2 |
| 3 | 5 | 4 | 5 | 3.5 | 5 | 2.5 |
| 4 | 5.5 | 5.2 | 5.5 | 4 | 5.5 | 2.5 |
| 5 | 10 | 5.9 | 10 | 4 | 10 | 2.5 |
| 6 | 10.5 | 6 | 10.5 | 4 | 10.5 | 2.5 |
| 7 | 15 | 6 | 15 | 4 | 15 | 2.5 |
| 8 | 15.5 | 6 | 15.5 | 4 | 15.5 | 2.5 |

## TRANSFER CHARACTERISTICS:

V<sub>DS</sub> = 3V

| S.NO | V<sub>GS</sub> (V) | I<sub>D</sub> (mA) |
|---|---|---|
| 1 | 0 | 4 |
| 2 | 1 | 3.3 |
| 3 | 2 | 2.5 |
| 4 | 4 | 1.2 |
| 5 | 6 | 0 |

## MODEL GRAPH:
<img width="562" height="322" alt="image" src="https://github.com/user-attachments/assets/61550140-6a0d-4c0c-b450-ab13a33a563b" />

## CALCULATION:

### A) Drain Resistance:

$$r_d = \left.\frac{\Delta V_{DS}}{\Delta I_D}\right|_{V_{GS}\,=\,constant}$$

### B) Transconductance:

$$g_m = \left.\frac{\Delta I_D}{\Delta V_{GS}}\right|_{V_{DS}\,=\,constant}$$

### C) Amplification Factor:

$$\mu = g_m r_d$$

## RESULT:

Thus the drain and transfer characteristics of the given JFET are drawn, the following parameters are calculated.

1. Drain Resistance = KΩ
2. Trans conductance = m mho
3. Amplification factor, μ = g<sub>m</sub>r<sub>d</sub> =
4. Pinch off voltage =
5. I<sub>DSS</sub> =
