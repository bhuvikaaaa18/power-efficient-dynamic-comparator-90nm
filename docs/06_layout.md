# 6. Layout

## Floorplan

```text
              VDD rail
 precharge | latch PMOS pair | precharge
           | latch NMOS pair |
           | input pair      |
           | tail            |
              VSS rail
 inverters on the left and right edges
```

Everything is mirrored about a vertical centre line.

## Checklist for version 1

- [ ] Input pair interleaved as a common centroid, with dummies at the ends
- [x] One shared n-well for all PMOS, connected to VDD
- [ ] Poly used only for short gate connections
- [ ] `vip`/`vin` routes matched
- [ ] Latch nodes routed symmetrically
- [x] Substrate and n-well contacts close to the devices
- [x] Pins match the schematic (checked by LVS)

The unticked items are the changes planned for a second version.

## Version 1

![Layout](../img/layout/layout_v1.png)

DRC clean and LVS matched. The input pair (NM0, NM1) is placed side by side, not interleaved. Long `clk`, `vin`, `vip` and `von` connections use poly.

## Results

| Item | Value |
|---|---|
| Width × height | about 10.9 × 10.9 µm (read from a screenshot) |
| Area | about 119 µm² |
