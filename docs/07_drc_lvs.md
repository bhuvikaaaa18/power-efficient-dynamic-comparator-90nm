# 7. DRC and LVS

| Check | Tool | Result | Evidence |
|---|---|---|---|
| DRC | Assura, gpdk090 `default` rule set | Pass: no errors | Version 1: [drc_clean.png](../img/verification/drc_clean.png). Version 2: [drc_clean_v2.png](../img/verification/drc_clean_v2.png) |
| LVS | Assura, gpdk090 `default` rule set | Pass: schematic and layout match, with 0 net, device, pin and parameter mismatches | Version 1: [lvs_match.png](../img/verification/lvs_match.png). Version 2: [lvs_match_v2.png](../img/verification/lvs_match_v2.png) |

## Steps

1. Run DRC after each block, then on the full cell.
2. Fix every error. List any waived rule here with the reason.
3. Run LVS against the sized schematic.
4. Confirm there are no net, device, pin or parameter mismatches.
5. Save the summaries to `img/verification/`.

Re-run both checks after any layout change.

The antenna, density and recommended (DFM) rules are separate and were not run.
