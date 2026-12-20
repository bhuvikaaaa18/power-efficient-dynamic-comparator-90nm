# Design and Analysis of a Power Efficient Dynamic Comparator for SAR ADC Applications

A comparator looks at two voltages and decides which one is higher. An ADC uses this decision to turn an analog voltage into digital bits. An 8-bit SAR ADC makes 8 such decisions for every sample, so the comparator must be accurate, fast enough and low in power.

This project designs a **StrongARM latch comparator** in 90 nm CMOS (gpdk090) at 1.2 V, from specification to post-layout simulation, in Cadence Virtuoso.

## Main results

- **55% less worst-case energy** than the first version of the design (189.2 fJ reduced to 85.0 fJ), by using high-threshold transistors.
- **Energy and power targets are met at all 45 process, voltage and temperature points**, before and after layout.
- The layout passes **DRC and LVS**. Its area is about 119 µm².
- **Main limitation:** the layout adds a fixed offset of about 20 mV. See [section 8](#8-post-layout-simulation).

## Contents

1. [Specification](#1-specification)
2. [Calculations](#2-calculations)
3. [Schematic and how it works](#3-schematic-and-how-it-works)
4. [Functional simulation](#4-functional-simulation)
5. [Making it power efficient](#5-making-it-power-efficient)
6. [Accuracy: offset, noise and kickback](#6-accuracy-offset-noise-and-kickback)
7. [Layout, DRC and LVS](#7-layout-drc-and-lvs)
8. [Post-layout simulation](#8-post-layout-simulation)
9. [Conclusion](#9-conclusion)
10. [Files in this folder](#10-files-in-this-folder)

## 1. Specification

The ADC is 8-bit, 1 MS/s, with a 1.2 V range. One step (LSB) is 1.2 V / 256 = 4.69 mV. The comparator clock is 10 MHz.

| Quantity | Target | Why it matters |
|---|---|---|
| Energy per comparison | < 100 fJ | Gives less than 1 µW at 10 MHz |
| Average power | < 1 µW | Low-power ADC |
| Delay at 1 mV input | < 1 ns | Small part of the 50 ns available |
| Random offset (σ) | < 10 mV | Shifts the decision point |
| Input noise | < 0.7 mV rms | Causes wrong decisions near the threshold |
| Kickback | < 2.3 mV (half an LSB) | Disturbs the ADC input voltage |

## 2. Calculations

Simple hand equations were used to choose the starting sizes. Simulation then gave the final values. The full derivation is in [docs/02_equations.md](docs/02_equations.md).

**Step 1: turn the ADC requirement into comparator targets**

```
LSB                = 1.2 V / 2^8             = 4.69 mV
Quantisation noise = LSB / √12               = 1.35 mV rms
Comparator clock   = (8 + 2) × 1 MS/s        = 10 MHz
Energy budget      = 1 µW / 10 MHz           = 100 fJ per comparison
Noise penalty      = 10 log(1 + (0.7/1.35)²) = 1 dB for 0.7 mV of noise
```

**Step 2: input pair width, from offset**

Wider transistors match better. For this process, A_VT = 4 mV·µm and L = 0.1 µm.

```
σ = A_VT / √(W × L)
W = 0.12 µm  →  σ = 37 mV     too large
W = 4 µm     →  σ = 6.3 mV    first choice
W = 6 µm     →  σ = 5.2 mV    final choice
```

This counts only the input pair. Simulation of the whole comparator gave 9.28 mV at 4 µm. Scaling by √(4/6) predicts 7.58 mV at 6 µm, and simulation gave 7.57 mV.

**Step 3: latch speed**

The latch grows a small difference exponentially, with time constant τ.

```
τ     = C / (gmn + gmp)
t     = τ × ln(0.6 V / 1 mV) = 6.4 τ
τ max = 1 ns / 6.4           = 156 ps
```

This ignores the gain of the input pair, so it is a safe limit. An early ngspice estimate gave τ of about 11 ps with a 1 µm latch, so 1 µm is enough.

**Step 4: energy**

```
E = C × VDD² = (9.6 + 7.0 + 11.5) fF × (1.2 V)² = 40 fJ     first version, 4 µm input
```

Simulation gave 74.2 fJ for that version. The equation leaves out leakage and short-circuit current, and leakage turned out to be important (see [section 5](#5-making-it-power-efficient)).

**Step 5: final sizes**

All transistors have a length of 100 nm.

| Transistors | Width | Type | Reason |
|---|---|---|---|
| Input pair | 6 µm | Standard threshold | Wide, for low offset and noise |
| Tail | 1 µm | High threshold | Narrow, for low noise and energy |
| Latch | 1 µm | High threshold | Fast enough, with small capacitance |
| Precharge | 0.5 µm | High threshold | Enough to reset the nodes |
| Inverters | 0.24 µm NMOS, 0.48 µm PMOS | High threshold | Small load on the latch |

## 3. Schematic and how it works

![Final schematic](img/schematic/schematic_hvt.png)

| Clock | What happens |
|---|---|
| Low (reset) | The internal nodes are charged to VDD. Both outputs, `vop` and `von`, are 0 |
| High (decide) | The input pair pulls one side down faster. The latch turns that small difference into a full 0 or 1 |

If `vip` is higher than `vin`, `vop` goes high. Otherwise `von` goes high. It is called *dynamic* because it has no constant bias current: apart from leakage, it uses power only when the clock switches.

| Transistors | Job |
|---|---|
| NM0, NM1 | Input pair: sense `vin` and `vip` |
| NM4 | Tail: turns the comparator on with the clock |
| NM2, NM3, PM0, PM1 | Latch: makes the final decision |
| PM2 to PM5 | Precharge: reset the internal nodes |
| PM6, PM7, NM5, NM6 | Output inverters |

## 4. Functional simulation

**Testbench:** the clock runs at 10 MHz, and each output drives a 10 fF load.

![Testbench](img/simulation/testbench.png)

`vin` is held at 0.6 V and `vip` rises slowly from 0.58 V to 0.62 V.

![Ramp simulation](img/simulation/transient_ramp.png)

While `vip` is below `vin`, only `von` pulses. Once `vip` is above `vin`, only `vop` pulses. Both return to 0 when the clock is low, so the comparator works correctly.

These pictures are from the first version of the design. All measurement settings are in [docs/04_simulation.md](docs/04_simulation.md).

## 5. Making it power efficient

The first version missed its energy target in hot, high-voltage conditions. The cause was **leakage**: current that flows through transistors even when they are off. High-threshold transistors leak much less, so all devices except the input pair were changed to that type. The input pair was then widened to improve accuracy.

![Energy comparison](img/results/energy_comparison.svg)

| | A: first version | B: high threshold | C: final, wider input |
|---|---|---|---|
| Input pair width | 4 µm | 4 µm | 6 µm |
| Energy, nominal | 74.2 fJ | 53.0 fJ | 59.8 fJ |
| Energy, worst case | 189.2 fJ | 76.5 fJ | **85.0 fJ** |
| Power, worst case | 1.78 µW | 0.69 µW | **0.78 µW** |
| Delay, worst case | 278.5 ps | 532.6 ps | 548.3 ps |
| Random offset (σ) | Not measured | 9.28 mV | **7.57 mV** |
| Noise | Not measured | 0.70 mV | **0.61 mV** |
| Points meeting delay, energy and power targets | 34 of 45 | 45 of 45 | **45 of 45** |

The cost is speed: the final version is about twice as slow as the first. It is still well inside the 1 ns target.

"Worst case" means the worst of 45 simulations: 5 process corners, 3 supply voltages (1.08, 1.2 and 1.32 V) and 3 temperatures (-40, 27 and 125 °C).

## 6. Accuracy: offset, noise and kickback

These results are for the final version, before layout.

**Random offset.** Real transistors are never perfectly matched. A 200-sample Monte Carlo simulation gives σ = 7.57 mV, inside the 10 mV target.

![Offset histogram](img/simulation/offset_monte_carlo_6u.png)

**Noise.** Transient noise simulation gives 0.61 mV rms at 27 °C, inside the 0.7 mV target.

**Kickback.** This is the disturbance the comparator sends back to its inputs. It is 0.43 mV at 1 mV input, which meets the target. At 100 mV input it is 5.08 mV, which does not. An error of that size is not expected to change a 100 mV decision.

## 7. Layout, DRC and LVS

![Layout](img/layout/layout_v1.png)

| Check | Question it answers | Result |
|---|---|---|
| DRC | Does the layout follow the manufacturing rules? | **No errors** |
| LVS | Is the layout the same circuit as the schematic? | **Match** |

![DRC result](img/verification/drc_clean.png)

![LVS result](img/verification/lvs_match.png)

## 8. Post-layout simulation

Real wires have resistance and capacitance. These were extracted from the layout and the simulations were repeated.

| Quantity | Before layout | After layout | Target |
|---|---|---|---|
| Energy, nominal | 59.8 fJ | 64.1 fJ | < 100 fJ |
| Energy, worst case | 85.0 fJ | 87.9 fJ | < 100 fJ |
| Power, nominal | 0.55 µW | 0.63 µW | < 1 µW |
| Power, worst case | 0.78 µW | 0.86 µW | < 1 µW |
| Delay of `von`, nominal | 206 ps | 199 ps | < 1 ns |
| Delay of `von`, worst case | 548.3 ps | 517.5 ps | < 1 ns |
| Fixed offset from the layout | About 0 | **20 mV** | None set |
| Kickback, 1 mV input | 0.43 mV | 0.84 mV | < 2.3 mV |
| Kickback, 100 mV input | 5.08 mV | 3.65 mV | < 2.3 mV (not met) |
| Noise | 0.61 mV | Not measured | < 0.7 mV |

**Energy and power still meet their targets at all 45 points.**

**The offset is the main problem.** After layout, `vip` must be about 20 mV above `vin` before `vop` wins. Across the 45 points this ranges from 9 to 32 mV.

![Offset after layout](img/post_layout/offset_pvt_v1.png)

- **Likely cause:** the wires on the left and right halves of the latch are not identical, so one side is slower. This was not checked wire by wire.
- **Effect on the ADC:** a constant offset shifts every output code equally and does not cause nonlinearity. It does reduce the usable input range, and it changes with temperature.
- **Effect on the delay result:** `vop` does not switch at +1 mV, so only the `von` delay could be measured. That delay is slightly lower because the offset helps `von`. It is not a real speed improvement.

## 9. Conclusion

The comparator meets its energy and power targets in every condition tested, before and after layout. Changing to high-threshold transistors was the key step, because leakage dominated the energy at high temperature.

**Limitations**

- The layout adds a 20 mV offset.
- Kickback at 100 mV input is above its target.
- Noise was not measured after layout.
- Overdrive recovery, precharge time and offset against common-mode voltage were not tested.

**Future work:** a second layout with matched left and right wiring, an interleaved input pair, and metal 2 in place of long polysilicon wires.

## 10. Files in this folder

| Folder | What is inside |
|---|---|
| [docs](docs) | Detailed notes for each design step, numbered 01 to 08 |
| [img](img) | Schematic, waveform, layout and result pictures |
| [results](results) | All measured numbers as CSV tables |
| [netlist](netlist) | Spectre netlists exported from Cadence |

| Netlist | What it simulates |
|---|---|
| [comparator_hvt_ramp.scs](netlist/comparator_hvt_ramp.scs) | Final design: function, delay, energy and power |
| [comparator_hvt_offset_mc.scs](netlist/comparator_hvt_offset_mc.scs) | Final design: offset, 200 Monte Carlo samples |
| [comparator_hvt_noise.scs](netlist/comparator_hvt_noise.scs) | Final design: transient noise |
| [comparator_hvt_kickback.scs](netlist/comparator_hvt_kickback.scs) | Final design: kickback |
| [comparator_hvt_post_layout_ramp.scs](netlist/comparator_hvt_post_layout_ramp.scs) | Final design with extracted wire resistance and capacitance |
| [comparator_svt_ramp.scs](netlist/comparator_svt_ramp.scs) | First version, with standard-threshold transistors |

All netlists are set to typical devices, 1.2 V and 27 °C. To run them, change the `include` line to the location of `gpdk090.scs` on your system.

**Tools:** Cadence Virtuoso IC 6.1.5, Spectre, Assura and the gpdk090 PDK. Some early estimates used ngspice. PDK files are not included because they are licensed. The layout GDS is not included for the same reason. It is available on request.
