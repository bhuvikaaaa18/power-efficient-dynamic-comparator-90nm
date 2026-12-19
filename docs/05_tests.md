# 5. Tests

| ID | Test | Pass condition | Result |
|---|---|---|---|
| T01 | Reset | `vop = von = 0` while `clk = 0` | Pass (Spectre, typical) |
| T02 | Polarity, `vip > vin` | `vop = 1`, `von = 0` | Pass (Spectre, typical) |
| T03 | Polarity, `vip < vin` | `vop = 0`, `von = 1` | Pass (Spectre, typical) |
| T04 | Overdrive recovery: +100 mV, then -1 mV | Second decision correct | Not run |
| T05 | Delay at 1 mV | < 1 ns | Pass: 206 ps (Spectre, final design) |
| T06 | Energy per comparison | < 100 fJ | Pass: 59.8 fJ (Spectre, final design) |
| T07 | Precharge time | < 1 ns | Not run |
| T08 | Offset, 200-sample Monte Carlo | σ < 10 mV | Pass: 7.57 mV (Spectre, final design) |
| T09 | Offset change over common mode | < 2.3 mV | Not run |
| T10 | Input-referred noise | < 0.7 mV rms | Pass: 0.61 mV at 27 °C (Spectre, final design) |
| T11 | Kickback with DAC capacitance | < 2.3 mV | Partly met: 0.43 mV at 1 mV input, 5.08 mV at 100 mV input (Spectre, final design) |
| T12 | PVT, 45 combinations | Correct decisions, delay < 1 ns | Pass: worst delay 548.3 ps (Spectre, final design) |
| T13 | SR latch holds during reset | Output unchanged | Not run |
| T14 | Energy over PVT | < 100 fJ | Pass: worst 85.0 fJ (Spectre, final design) |

Results above are before layout. Post-layout results are in [08_post_layout.md](08_post_layout.md).

## Comparison

The low-power claim compares three versions of this design under the same conditions. See the [README](../README.md). It was not compared with another comparator topology.
