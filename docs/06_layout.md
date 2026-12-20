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

The unticked items were left for a second version.

## Version 1

![Layout](../img/layout/layout_v1.png)

DRC clean and LVS matched. The input pair (NM0, NM1) is placed side by side, not interleaved. Long `clk`, `vin`, `vip` and `von` connections use poly.

## Version 2 (final)

![Layout](../img/layout/layout_v2.png)

DRC clean and LVS matched.

- [x] Transistor pairs placed symmetrically about one centre line
- [x] Latch wires mirrored, with two cross-coupling wires of equal length
- [x] `vip` and `vin` routes mirrored, in metal 2
- [x] `clk` routed up the centre in metal 2, with equal branches
- [ ] Input pair interleaved as a common centroid, with dummies at the ends

The extracted wiring of both versions is compared in [08_post_layout.md](08_post_layout.md).

## Results

| Item | Value |
|---|---|
| Width × height | about 10.9 × 10.9 µm (read from a screenshot) |
| Area | about 119 µm² |
