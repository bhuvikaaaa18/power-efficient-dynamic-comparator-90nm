# 3. Design Parameters

All devices use L = 100 nm. These widths are starting values to be tuned by simulation.

| Function | Devices | Variable | Initial | Starting width | Final |
|---|---|---|---|---|---|
| Input pair | NM0, NM1 | `Win` | 120 nm | 4 µm (4 × 1 µm) | **6 µm** (6 × 1 µm) |
| Tail | NM4 | `Wtail` | 120 nm | 1 µm | **1 µm** |
| Latch NMOS | NM2, NM3 | `Wn` | 120 nm | 1 µm | **1 µm** |
| Latch PMOS | PM0, PM1 | `Wp` | 120 nm | 1 µm | **1 µm** |
| Precharge | PM2, PM3, PM4, PM5 | `Wpre` | 120 nm | 0.5 µm | **0.5 µm** |
| Inverter NMOS | NM5, NM6 | `Winvn` | 120 nm | 0.24 µm | **0.24 µm** |
| Inverter PMOS | PM6, PM7 | `Winvp` | 120 nm | 0.48 µm | **0.48 µm** |

Check the device names against the schematic before using this table.

## Device types

| Devices | Type |
|---|---|
| NM0, NM1 (input pair) | `nmos1v` |
| NM2-NM6 | `nmos1v_hvt` |
| PM0-PM7 | `pmos1v_hvt` |

The input pair keeps the standard threshold to preserve speed at the 0.6 V common mode.

## Why not minimum size

Using the gpdk090 value $A_{VT}$ = 4 mV·µm for an NMOS pair:

| Input width | Input-pair σ |
|---|---|
| 0.12 µm | 37 mV |
| 2 µm | 8.9 mV |
| 4 µm | 6.3 mV |
| 8 µm | 4.5 mV |

## Why a 1 µm tail

| Tail width | Delay at 1 mV | Energy | Noise |
|---|---|---|---|
| 2 µm | 106 ps | 66 fJ | 0.72 mV |
| 1.5 µm | 112 ps | 65 fJ | 0.69 mV |
| **1 µm** | **124 ps** | **62 fJ** | **0.64 mV** |
| 0.5 µm | 158 ps | 60 fJ | 0.61 mV |

A narrower tail lowers noise and energy, and delay has margin to spare. These are ngspice comparisons at a 100 MHz clock, so the energy values exclude most of the leakage seen at 10 MHz. Source: [../results/sizing_ngspice.csv](../results/sizing_ngspice.csv).

## Schematic checklist

- [x] Put the comparator in its own cell with pins `clk vip vin vop von vdd vss`
- [x] Move all voltage sources to the testbench
- [ ] Set widths as design variables
- [ ] Check and Save gives no errors or warnings
- [x] Create the symbol
- [ ] Add a NOR-based SR latch in a separate cell to hold the decision during reset

## Sizing log

Record each sweep in [../results/sizing.csv](../results/sizing.csv). Freeze the sizes only when the targets are met.
