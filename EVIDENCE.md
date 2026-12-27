# How to check the decision

Open **data.json** in a text editor or JSON viewer. The same data are embedded in **index.html** under `demo-data`. These values reproduce the ranking from the per-building results. The raw weather archive and Python simulation source are outside this demonstration package.

## Read the portfolio codes

Codes always list the **health centre, dispensary, school**, in that order. Each position is 0 for no backup, S for standard or M for reinforced. For example, MSS upgrades the health centre. SMS upgrades the dispensary. Each building has its own kit sizes in `buildings`.

For the relevant duration in `results`, add the three selected entries for `kwh_non_servis` (unmet priority electricity), `degres_heures` (overheating) and `cout_fcfa` (modelled cost). Discard plans over budget. Rank the rest by the first objective, then the second in a tie, then by cost. Reversing the objectives changes the ranking.

## One budget, three outage lengths

Look up `decisions["48"]["20000000"].kwh_puis_degres.admissibles`. The first item has rank 1. Change the duration key for the other rows. Of 27 possible plans, 22 fit this hypothetical cap.

| Outage | Upgrade | Unmet priority electricity (kWh) | Overheating (°C·h) | Rank |
|---|---|---:|---:|---:|
| 24 h | Centre | 0 | 329.56 | 1 |
| 24 h | Dispensary | 0 | 334.79 | 2 |
| 48 h | Dispensary | 0.119157 | 844.65 | 1 |
| 48 h | Centre | 0.739684 | 825.69 | 2 |
| 72 h | Dispensary | 0.261349 | 1,317.15 | 1 |
| 72 h | Centre | 1.488006 | 1,283.50 | 2 |

At 24 h, four feasible plans meet all priority demand. The centre upgrade gives 5.23 fewer degree-hours than the runner-up and costs about FCFA 3.96 million more under the pricing assumptions. The two plans cost FCFA 19,779,411.76 and FCFA 15,823,529.40.

At 48 h, the dispensary upgrade reduces unmet priority demand by **620.527 Wh** while increasing overheating by **18.96 °C·h**. Change the order key to `degres_puis_kwh` to see the cost of prioritising temperature. MM0 leaves the school without backup and gives 782.96 °C·h and 10.14 kWh of unmet priority demand.

## What changes the result?

Only the health centre’s priority load varies in `sensitivity.lignes`. These are four separate 48-hour trials at FCFA 20 million, electricity first. The base hourly chart stays fixed.

| Increase | MSS unmet (Wh) | SMS unmet (Wh) | Smallest deficit |
|---|---:|---:|---|
| Reference | 739.684 | 119.157 | Dispensary upgrade |
| +8% | 739.684 | 679.157 | Dispensary upgrade by 60.527 Wh |
| +9% | 739.684 | 749.157 | Centre upgrade by 9.473 Wh |
| +10% | 739.684 | 819.157 | Centre upgrade by 79.473 Wh |

The two middle trials bracket a change in ranking. They do not establish an exact switching point or how accurately a real facility’s demand is known.

## What happens at the health centre?

In `curves.centre_sante.options`, index 0 is the first hour. Stored charge is a fraction of usable capacity.

- **H+32**. `S.soc[31]` is 0 and `M.soc[31]` is 0.5183. During the preceding hour, `S.charge_kw[31]` gives 0.7000 kW of priority demand. The corresponding `pv_pri_kw`, `batt_pri_kw` and `non_servie_kw` values are 0.2358, 0.3450 and 0.1192 kW. Power during an hour and charge at its end describe different things.
- **H+40**. Compare `["0"].t_a[39]` at 50.329°C with `M.t_a[39]` at 44.183°C. The same-hour difference is 6.146°C. The reinforced kit’s peak comes later, at H+42, with `M.t_a[41]` at 45.677°C.

## Scope of the simulation

The retrospective weather window begins on 21 May 2025 at 23:00 local solar time (`meta.fenetre`). Each outage starts with a full battery where installed. The thermal model tracks air and building mass at 15-minute intervals. For each building and step, add the degrees above 35°C multiplied by 0.25 hours. A constant 38°C for an hour adds 3 °C·h. This indicator compares scenarios and has no medical interpretation.

The battery serves priority loads. Only solar energy left after those loads and battery charging can power cooling. This rule explains why a building may still be hot while its battery holds energy. See **TRACE_CONTRIBUTIONS_IA.md** for sources and assumptions.
