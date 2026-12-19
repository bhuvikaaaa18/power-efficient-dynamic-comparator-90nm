# 1. Specifications

## ADC requirements

These are fixed. The comparator targets below follow from them.

| Parameter | Value |
|---|---|
| Resolution | 8 bit |
| Sampling rate | 1 MS/s |
| Full scale | 1.2 V |
| LSB | 1.2 / 2^8 = 4.69 mV |
| Quantisation noise | LSB / √12 = 1.35 mV rms |
| Comparator clock | (8 + 2) × 1 MS/s = 10 MHz |

## Operating conditions

| Parameter | Value |
|---|---|
| Technology | gpdk090 |
| Supply | 1.2 V ± 10% |
| Temperature | -40, 27, 125 °C |
| Input common mode | 0.6 V |
| Output load | 10 fF per output |
| Clock rise and fall time | 50 ps |

## Targets

| Specification | Target | Reason |
|---|---|---|
| Input-referred noise | < 0.7 mV rms | Costs about 1 dB of SNDR at 8 bits |
| Delay at 1 mV input | < 1 ns | Small part of the 50 ns evaluation phase |
| Energy per comparison | < 100 fJ | Gives 1 µW at 10 MHz |
| Offset σ | < 10 mV | Constant offset shifts the ADC transfer curve |
| Offset change over common mode | < 0.5 LSB (2.3 mV) | Varying offset causes nonlinearity |
| Kickback | < 0.5 LSB (2.3 mV) | Disturbs the DAC voltage |
