# 4. Simulation Setup

## Testbench

![Testbench](../img/simulation/testbench.png)

| Source | Setting |
|---|---|
| Supply | `vdd`, default 1.2 V |
| Clock | 0 to `vdd`, 50 ps edges, 10 MHz, 50% duty |
| `vin` | `vcm`, default 0.6 V |
| `vip` | `vcm + vdiff` |
| Loads | 10 fF on `vop` and `von` |

Tie the clock level and every measurement threshold to `vdd`, not to a fixed voltage.

## Measurements

| Quantity | Method |
|---|---|
| Delay | `clk` rising through VDD/2 to the rising output crossing VDD/2, same cycle |
| τ | Two points on the exponential part of the X-Y difference |
| Energy | Integral of supply power over whole cycles, divided by the number of cycles |
| Precharge time | `clk` falling through VDD/2 to X and Y both above 0.9 VDD |
| Offset | Ramp `vip` slowly and record `vip - vin` where the decision flips |
| Noise | Transient noise at fixed inputs; fit the fraction of ones to a Gaussian CDF |
| Kickback | Drive each input through 100 kΩ with 256 fF to ground at the comparator pin, and measure the peak change after the clock edge |

Put the supply for the clock driver on a separate source, so that clock power can be reported separately.

## Offset ramp

Use 1 mV per clock cycle from -40 to +40 mV. A 100 MHz clock shortens the run: 80 cycles take 800 ns. Widen the ramp if any sample never flips.

## Sweeps

| Sweep | Values |
|---|---|
| Input difference | 0.1, 1, 5, 10, 50, 100 mV |
| Common mode | 0.4 to 0.8 V |
| Corners | TT, FF, SS, FS, SF |
| Supply | 1.08, 1.2, 1.32 V |
| Temperature | -40, 27, 125 °C |
| Monte Carlo | 200 samples, mismatch enabled |

Check the corner and statistical section names in the installed gpdk090 model files.

## Plots

Save to `img/simulation/` with a light background and readable axes.

## Functional test (Spectre)

`vin` is fixed at 0.6 V while `vip` ramps from 0.58 to 0.62 V over 20 clock cycles (2 mV per cycle).

![Ramp transient](../img/simulation/transient_ramp.png)

- `von` pulses for the first 10 cycles, while `vip < vin`.
- `vop` pulses for the last 10 cycles, while `vip > vin`.
- Both outputs return to 0 whenever `clk` is low.

## Nominal results, standard-threshold baseline (Spectre)

Conditions: 1.2 V supply, 0.6 V at `vin`, 10 MHz clock, 10 fF loads, pre-layout.

| Quantity | Result | Target |
|---|---|---|
| Delay of `vop` at +1 mV | 119.7 ps | < 1 ns |
| Delay of `von` at -1 mV | 120 ps | < 1 ns |
| Energy of the +1 mV comparison | 74.2 fJ | < 100 fJ |
| Average power over the ramp | 0.66 µW | < 1 µW |

Energy and power cover the comparator supply only, not the clock source.

![Nominal results](../img/simulation/nominal_results.png)

## PVT results, standard-threshold baseline (Spectre)

45 combinations: NN, FF, SS, FS and SF; 1.08, 1.2 and 1.32 V; -40, 27 and 125 °C. Full data: [../results/pvt_svt.csv](../results/pvt_svt.csv).

| Quantity | Best | Worst | Worst condition | Target | Points meeting target |
|---|---|---|---|---|---|
| Delay at 1 mV | 67.3 ps | 278.5 ps | SS, 1.08 V, 125 °C | < 1 ns | 45 of 45 |
| Energy per comparison | 45.3 fJ | 189.2 fJ | FF, 1.32 V, 125 °C | < 100 fJ | 34 of 45 |
| Power at 10 MHz | 0.40 µW | 1.78 µW | FF, 1.32 V, 125 °C | < 1 µW | 37 of 45 |

The ±1 mV decisions are correct at every point. Delay values are the larger of the `vop` and `von` delays.

Energy rises strongly with temperature: at FF and 1.32 V it goes from 95 fJ at -40 °C to 189 fJ at 125 °C. This is transistor leakage accumulating over the 100 ns period. It is worst when the NMOS devices are fast (FF and FS).

## HVT version, 4 µm input pair (Spectre)

All devices except the input pair (NM0, NM1) were changed to high-threshold (HVT) types, with the same widths. The testbench and the 45 PVT points are the same. Full data: [../results/pvt_hvt_4u.csv](../results/pvt_hvt_4u.csv).

| Metric | Standard threshold | HVT | Change |
|---|---|---|---|
| Energy per comparison, nominal | 74.2 fJ | 53.0 fJ | -29% |
| Energy per comparison, worst PVT | 189.2 fJ | 76.5 fJ | -60% |
| Average power, nominal | 0.66 µW | 0.49 µW | -27% |
| Average power, worst PVT | 1.78 µW | 0.69 µW | -61% |
| Delay at 1 mV, nominal | 120 ps | 201 ps | +68% |
| Delay at 1 mV, worst PVT | 278.5 ps | 532.6 ps | +91% |
| PVT points meeting delay, energy and power targets | 34 of 45 | 45 of 45 | |

The worst energy and power are at FF, 1.32 V, 125 °C. The worst delay is at SS, 1.08 V, 125 °C. The ±1 mV decisions are correct at every point.

HVT devices reduce leakage, which dominated the baseline energy at high temperature. The comparator is slower, so its nominal energy-delay product is higher (10.7 against 8.9 fJ·ns). At a 10 MHz clock the evaluation phase is 50 ns, so the extra delay does not limit the ADC.

## Final design: HVT with a 6 µm input pair (Spectre)

The input pair was widened from 4 to 6 µm because offset and noise were close to their limits. All 45 PVT points meet the delay, energy and power targets. Full data: [../results/pvt_hvt_6u.csv](../results/pvt_hvt_6u.csv).

| Metric | A: standard threshold, 4 µm input | B: HVT, 4 µm input | C: HVT, 6 µm input (final) |
|---|---|---|---|
| Energy per comparison, nominal | 74.2 fJ | 53.0 fJ | 59.8 fJ |
| Energy per comparison, worst PVT | 189.2 fJ | 76.5 fJ | 85.0 fJ |
| Average power, nominal | 0.66 µW | 0.49 µW | 0.55 µW |
| Average power, worst PVT | 1.78 µW | 0.69 µW | 0.78 µW |
| Delay at 1 mV, nominal | 120 ps | 201 ps | 206 ps |
| Delay at 1 mV, worst PVT | 278.5 ps | 532.6 ps | 548.3 ps |
| Offset σ | Not measured | 9.28 mV | 7.57 mV |
| Input-referred noise, 27 °C | Not measured | 0.70 mV | 0.61 mV |
| PVT points meeting delay, energy and power targets | 34 of 45 | 45 of 45 | 45 of 45 |

A to B changes only the device type, and reduces worst-case energy by 60%. B to C widens the input pair to improve offset and noise, for 11% more worst-case energy. Overall, C uses 55% less worst-case energy than A.

## Offset Monte Carlo, HVT version (Spectre)

200 samples, mismatch only, typical corner, 1.2 V, 0.6 V common mode. `vip` ramps from -40 to +40 mV around `vin` at 1 mV per clock cycle.

![Offset histogram, 6 µm input pair](../img/simulation/offset_monte_carlo_6u.png)

| Quantity | 4 µm input | 6 µm input | Target |
|---|---|---|---|
| Standard deviation | 9.28 mV | **7.57 mV** | < 10 mV |
| Minimum / maximum, as measured | -26.5 / +22.5 mV | -21.5 / +17.5 mV | |
| Mean, after removing the 0.5 mV ramp half-step | 0.07 mV | 0.02 mV | |

Every sample is inside the ±40 mV ramp range. For the 6 µm pair, the 95% confidence range of the standard deviation is about 6.9 to 8.4 mV. The ratio of the two results matches $\sqrt{4/6}$, so the input pair sets the offset. The 4 µm histogram is [here](../img/simulation/offset_monte_carlo_4u.png). Summary: [../results/offset_hvt_summary.csv](../results/offset_hvt_summary.csv).

## Transient noise, HVT version (Spectre)

A fixed 0.5 mV input is applied and the fraction of decisions won by `vop` is measured. For Gaussian noise, this fraction is Φ(0.5 mV / σ).

| Run | Noise Fmax | Stop time | Fraction of `vop` decisions | σ |
|---|---|---|---|---|
| Setup check | 20 GHz | 5 µs | 0.782 | 0.64 mV rms |
| Input pair 4 µm | 50 GHz | 20 µs | 0.7625 | 0.70 mV rms |
| Input pair 6 µm | 50 GHz | 20 µs | 0.792 | **0.61 mV rms** |

The 4 µm input pair is at the 0.7 mV limit (95% range about 0.64 to 0.76 mV). The 6 µm pair meets the target, with a 95% range of about 0.57 to 0.67 mV for 2000 decisions. At 8 bits, 0.61 mV costs about 0.8 dB of SNDR.

## Kickback, final design (Spectre)

Each input is driven through 100 kΩ, with 256 fF to ground at the comparator pin to represent the DAC (assumed value). Typical corner, 1.2 V, 27 °C, 10 MHz clock. The result is the peak change of `vip - vin` within 5 ns of the rising clock edge.

| Input difference | Peak differential kickback | Target | Met |
|---|---|---|---|
| 1 mV | 0.43 mV | < 2.3 mV | Yes |
| 100 mV | 5.08 mV | < 2.3 mV | No |

The 5.08 mV peak is small compared with the 100 mV input, so it is not expected to change that decision. Whether any of it remains on the DAC for the next comparison was not tested. Data: [../results/kickback_hvt_6u.csv](../results/kickback_hvt_6u.csv).

## Estimates still to be confirmed in Spectre

For the standard-threshold version, from ngspice with converted gpdk090 v4.6 models, at the typical corner, 1.2 V and 27 °C.

| Quantity | Estimate | Target |
|---|---|---|
| τ | 11 ps | < 170 ps |
| Offset σ, 200 samples, threshold mismatch only | 6.5 mV | < 10 mV |
| Input-referred noise, without flicker noise | 0.64 mV rms | < 0.7 mV rms |
| Offset change, 0.5 to 0.7 V common mode, 25 samples | 1.6 mV mean, 5.1 mV maximum | < 2.3 mV |
