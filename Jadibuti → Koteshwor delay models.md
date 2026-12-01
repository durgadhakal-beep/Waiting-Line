# Jadibuti Bridge → Koteshwor: PCU-free delay models

Segment on Araniko Highway. Volumes are raw vehicle counts (no PCU conversion); capacity is an empirical mixed-traffic veh/h. **All defaults are placeholders, not measured data** — replace them with your Google travel times and counts.

**Segment inputs**\
Length (km) Free-flow speed (km/h) Capacity C (veh/h, raw) Cycle (s) g/C

**Periods (edit observed Google time and volume)**

| Period | Time | Volume (veh/h) | Google time (min) | v/C | Observed delay (min) |
| --- | --- | --- | --- | --- | --- |

**Model parameters (editable; check against the source paper)**\
BPR α β BPR-2023\* α β \
IndoHCM k hetero. factor Akçelik JA \
Nepali regression\* a b New model h ε

\* I could not verify the exact BPR-2023 or the Nepali regression coefficients. These are stand-in forms; enter the published values.

## Sensitivity graph (calibrated delay vs. v/C)

Navigate: v/C = **0.90** hover the chart or drag the slider

## Calibration results

Each model’s raw delay is scaled by one factor k (least squares across the four periods) so it matches the observed delays. k far from 1 means the formula’s native form fits this corridor poorly. Webster/HCM/IndoHCM/Akçelik describe signal or node delay only, so they need large k.