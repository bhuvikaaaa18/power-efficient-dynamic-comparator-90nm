# 8. Post-Layout

This page covers layout version 1 first, then [version 2](#layout-version-2), which is the final one.

## Layout version 1

Extracted with Assura RCX (R and C) into the view `av_extracted`. The testbenches are the same as before layout and use a config view to select the extracted cell.

![Extracted view](../img/post_layout/av_extracted.png)

## Nominal results

NN, 1.2 V, 27 °C, 10 MHz clock, 10 fF loads.

| Metric | Pre-layout | Post-layout | Change | Target |
|---|---|---|---|---|
| Energy per comparison | 59.8 fJ | 64.1 fJ | +7% | < 100 fJ |
| Average power | 0.55 µW | 0.63 µW | +13% | < 1 µW |
| Delay at -1 mV (`von`) | 206 ps | 199 ps | -3% | < 1 ns |
| Delay at +1 mV (`vop`) | 206 ps | Not measurable | | < 1 ns |
| Systematic offset | About 0 | **20 mV** | | None set |
| Differential kickback, 1 mV input | 0.43 mV | 0.84 mV | | < 2.3 mV |
| Differential kickback, 100 mV input | 5.08 mV | 3.65 mV | | < 2.3 mV (not met) |
| Input-referred noise | 0.61 mV rms | Not measured | | < 0.7 mV rms |

The `vop` delay cannot be measured at +1 mV because the offset makes `von` win there. The `von` delay is lower than before layout for the same reason: the offset adds to the input on that side. It should not be read as a speed improvement.

## PVT results

The same 45 combinations as before layout. Data: [../results/pvt_post_layout_v1.csv](../results/pvt_post_layout_v1.csv).

| Quantity | Worst, pre-layout | Worst, post-layout | Worst condition | Target | Points meeting target |
|---|---|---|---|---|---|
| Energy per comparison | 85.0 fJ | 87.9 fJ | FF, 1.32 V, 125 °C | < 100 fJ | 45 of 45 |
| Power at 10 MHz | 0.78 µW | 0.86 µW | FF, 1.32 V, 125 °C | < 1 µW | 45 of 45 |
| Delay at -1 mV (`von`) | 548.3 ps | 517.5 ps | SS, 1.08 V, 125 °C | < 1 ns | 45 of 45 |

![PVT plots](../img/post_layout/pvt_v1.png)

## Systematic offset

`vip` ramps from -40 to +40 mV around `vin` at 1 mV per clock cycle, without mismatch. The 0.5 mV ramp half-step is removed below. Data: [../results/offset_post_layout_v1.csv](../results/offset_post_layout_v1.csv).

| Condition | Offset |
|---|---|
| NN, 1.2 V, 27 °C | 20 mV |
| Minimum over 45 points | 9 mV |
| Maximum over 45 points | 32 mV |

![Offset over PVT](../img/post_layout/offset_pvt_v1.png)

The offset has the same sign at every point and favours `von`. The schematic has none, so the layout causes it. The wiring of the two halves was not equal (see [the comparison](#wiring-left-against-right)).

## Layout version 2

The same circuit with a new, symmetric layout, extracted in the same way. Differences from version 1 are listed in [06_layout.md](06_layout.md).

![Extracted view, version 2](../img/post_layout/av_extracted_v2.png)

### Wiring, left against right

Values from the extracted netlists. Left is the `vin` side.

| Quantity | Version 1 | Version 2 |
|---|---|---|
| Latch output to inverter gate | 213 / 437 Ω | 113 / 113 Ω |
| Latch output to opposite NMOS gate | 124 / 279 Ω | 105 / 135 Ω |
| Latch output to opposite PMOS gate | 110 / 235 Ω | 109 / 79 Ω |
| `clk` to outer precharge gate | 917 / 1278 Ω | 141 / 141 Ω |
| `clk` to inner precharge gate | 1015 / 1217 Ω | 115 / 115 Ω |
| Wiring capacitance of the latch node | 1.59 / 1.42 fF | 1.43 / 1.43 fF |
| Coupling from `clk` to the input pair drain | 0.14 / 0.24 fF | 0.10 / 0.11 fF |

### Systematic offset

`vip` ramps slowly around `vin`, without mismatch, and half a ramp step is removed. Data: [../results/offset_post_layout_v2.csv](../results/offset_post_layout_v2.csv).

| Ramp step | Points completed | Offset | Nominal |
|---|---|---|---|
| 1 mV per cycle | 45 of 45 | Between 0.5 and 1.5 mV at every point | 1.0 ± 0.5 mV |
| 0.1 mV per cycle | 33 of 45 | 0.7 to 1.0 mV | 0.8 mV |

The 0.1 mV run stopped early. All SS points, and SF at 1.32 V, are missing from it.

Version 1 gave 9 to 32 mV. The offset still favours `von`. Several wires were changed at once, so the share of each one is not known.

### Noise

Transient noise, typical corner, 1.2 V, 27 °C, noise Fmax 50 GHz, 2000 decisions per run. Two inputs are used so that the offset cancels.

| Input | Fraction of `vop` decisions |
|---|---|
| 0.5 mV | 0.325 |
| 1.4 mV | 0.870 |

This gives σ = **0.57 mV rms** (95% range about 0.54 to 0.60 mV) and an offset of 0.76 mV, which agrees with the ramp. The target is 0.7 mV.

### Kickback

| Input difference | Pre-layout | Version 1 | Version 2 | Target | Met |
|---|---|---|---|---|---|
| 1 mV | 0.43 mV | 0.84 mV | 0.94 mV | < 2.3 mV | Yes |
| 100 mV | 5.08 mV | 3.65 mV | 5.55 mV | < 2.3 mV | No |

### Energy, power and delay

All 45 points. `vip` ramps from -20 to +20 mV over 8 µs, so the input is about -15 mV in the measured cycles. Version 1 used a 2 µs ramp, which gives about 1 mV, so the two sets are not a direct comparison. Power is the average over the first 2 µs. Data: [../results/pvt_post_layout_v2.csv](../results/pvt_post_layout_v2.csv).

| Quantity | Nominal | Worst | Worst condition | Target | Points meeting target |
|---|---|---|---|---|---|
| Energy per comparison | 62.6 fJ | 86.3 fJ | FF, 1.32 V, 125 °C | < 100 fJ | 45 of 45 |
| Power at 10 MHz | 0.61 µW | 0.84 µW | FF, 1.32 V, 125 °C | < 1 µW | 45 of 45 |
| Delay (`von`) | 186 ps | 460.1 ps | SS, 1.08 V, 125 °C | < 1 ns | 45 of 45 |

## Limitations and future work

- Noise was not measured on version 1. At the 0.5 mV test input, `von` wins every decision because of the offset, so the method used before layout gives no result. It would need an input near 20 mV.
- The 20 mV systematic offset of version 1 is about 4 LSB, and larger than the random offset (σ = 7.57 mV before layout).
- A constant offset shifts every ADC code equally and does not cause nonlinearity, but it reduces the usable input range. It also changes with corner and temperature, so a single correction would not remove all of it.
- Energy, power and delay of version 2 were measured at about -15 mV input, not at 1 mV as for version 1.
- The 0.1 mV offset ramp of version 2 still has to be completed for 12 of the 45 points.
- The input pair is not interleaved in either version.
