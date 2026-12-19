# 8. Post-Layout

Layout version 1, extracted with Assura RCX (R and C) into the view `av_extracted`. The testbenches are the same as before layout and use a config view to select the extracted cell.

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

The offset has the same sign at every point and favours `von`. The schematic has none, so the layout causes it. The likely reason is unequal wiring on the left and right halves of the latch. This has not been confirmed net by net.

## Limitations and future work

- Noise was not measured after layout. At the 0.5 mV test input, `von` wins every decision because of the offset, so the method used before layout gives no result. It would need an input near 20 mV.
- The 20 mV systematic offset is about 4 LSB, and larger than the random offset (σ = 7.57 mV before layout).
- A constant offset shifts every ADC code equally and does not cause nonlinearity, but it reduces the usable input range. It also changes with corner and temperature, so a single correction would not remove all of it.
- A second layout should use matched left and right routing on the latch nodes, an interleaved input pair, and metal 2 instead of long poly for `clk`, `vin` and `vip`.
