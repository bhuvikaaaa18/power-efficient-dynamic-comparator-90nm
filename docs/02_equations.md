# 2. Equations

These are first-order hand equations for choosing starting sizes. Simulation gives the final values.

## Symbols

| Symbol | Meaning |
|---|---|
| $C_{PQ}$ | Capacitance at each input-pair drain (P, Q) |
| $C_{XY}$ | Capacitance at each latch output (X, Y) |
| $I_{CM}$ | Current in each input device at balance |
| $g_{m1}$ | Transconductance of one input device |
| $V_{ov}$ | Input-pair overdrive, $V_{GS}-V_{THN}$ |

## Amplification

P and Q start at VDD. The latch NMOS devices turn on after P and Q fall by about $V_{THN}$:

$$t_1 \approx \frac{C_{PQ}V_{THN}}{I_{CM}}$$

The gain built up in this time is:

$$A_v \approx \frac{g_{m1}V_{THN}}{I_{CM}} \approx \frac{2V_{THN}}{V_{ov}}$$

X and Y then fall until the latch PMOS devices turn on:

$$t_2 \approx \frac{C_{XY}|V_{THP}|}{I_{CM}}$$

## Regeneration

$$\tau \approx \frac{C_{XY}}{g_{mn}+g_{mp}}, \qquad t_{reg} \approx \tau\ln\frac{V_{DD}/2}{A_v\,\Delta V_{in}}$$

Total delay:

$$t_d \approx t_1+t_2+t_{reg}+t_{inv}$$

To measure $\tau$, take two points on the exponential part of $|V_X-V_Y|$:

$$\tau=\frac{t_2-t_1}{\ln(V_2/V_1)}$$

Here $t_1$ and $t_2$ are the times of the two measured points.

## Energy and power

P, Q and one latch output are discharged and recharged in every cycle:

$$E \approx (2C_{PQ}+C_{XY}+C_{clk}+C_{out})V_{DD}^2, \qquad P=E\,f_{clk}$$

$C_{clk}$ is the clocked gate capacitance and $C_{out}$ is the switched inverter output capacitance, including the load.

## Offset

$$\sigma_{VTH}=\frac{A_{VT}}{\sqrt{WL}}, \qquad \sigma_{os}^2 \approx \sigma_{VTH,in}^2+\frac{\sigma_{VTH,latch}^2}{A_v^2}+\left(\frac{V_{ov}}{2}\right)^2\sigma_{\Delta\beta/\beta}^2$$

## Noise

Counting only input-pair thermal noise integrated over $t_1$:

$$\overline{v_n^2} \approx \frac{4kT\gamma}{g_{m1}t_1} \approx \frac{2kT\gamma}{C_{PQ}}\cdot\frac{V_{ov}}{V_{THN}}$$

This is pessimistic, because the input pair keeps integrating after $t_1$.

## Values from gpdk090

Taken from the gpdk090 v4.6 typical models using ngspice, at 27 °C and L = 100 nm.

| Quantity | Value |
|---|---|
| $V_{THN}$ | 0.21 V |
| Magnitude of $V_{THP}$ | 0.27 V |
| $g_m$, NMOS 4 µm, $V_{GS}$ = 0.4 V, $V_{DS}$ = 0.6 V | 2.5 mS at 0.26 mA |
| $\gamma$, NMOS | 1.3 |
| $A_{VT}$, NMOS pair | 4 mV·µm |
| $A_{VT}$, PMOS pair | 3 mV·µm |
| $C_{PQ}$ (average) | 4.8 fF |
| $C_{XY}$ (average) | 7.0 fF |

## Checking the equations

Sizes: input 4 µm, tail 1 µm, latch 1 µm, precharge 0.5 µm.

| Quantity | Equation | Simulation |
|---|---|---|
| Offset σ | √(6.3² + (12.6/3.0)² + (9.5 × 0.09)²) = 7.6 mV | 6.5 mV (ngspice) |
| Energy | (9.6 + 7.0 + 11.5) fF × 1.44 V² = 40 fJ | 74.2 fJ (Spectre) |

In the offset row, 0.09 is the simulated weight of the latch PMOS. The energy equation is low because it leaves out short-circuit current and leakage.

## Kickback

$$\Delta V_{kick} \approx \frac{C_{GD}}{C_{GD}+C_{DAC}}\,\Delta V_{PQ}$$

With $C_{GD}$ = 1.5 fF, a 1.2 V swing and a 256 fF DAC (assumed), each input moves by about 7 mV. Most of this is common to both inputs. The 2.3 mV target applies to the difference, which must be simulated.

## Main trade-offs

| Change | Better | Worse |
|---|---|---|
| Wider input pair | Offset, noise | Energy, kickback |
| Wider tail | Delay | Noise, offset |
| Wider latch | Regeneration, until self-loading dominates | Energy |
| Lower input common mode | Noise, offset | Delay |

## Reference

B. Razavi, "The StrongARM Latch [A Circuit for All Seasons]," *IEEE Solid-State Circuits Magazine*, vol. 7, no. 2, 2015.
