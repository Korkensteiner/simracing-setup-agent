# Australia - Dry Time Trial Hotlap

## Context

| Field | Value |
| --- | --- |
| Simulation | F1 26 |
| Game Version | TBD |
| Track | Australia - Albert Park |
| Vehicle/Team | Mercedes |
| Equal Performance | Unknown |
| Mode | Time Trial / Hotlap |
| Weather | Dry |
| Track Temperature | TBD |
| Tyre Compound | Soft / Time Trial default, assumption |
| Fuel Load | Time Trial default, assumption |
| Assists/Controller | Controller according to F1Laps top entry; assists TBD |

## Source Status

| Source | Status | Usage |
| --- | --- | --- |
| F1Laps top entry Australia, Mercedes, Time Trial, `1:16.433` (`https://www.f1laps.com/f1-26/setups/australia/408e29bd-e3e2-48a6-bb74-1d905bc65148/`) | Live checked on 2026-06-05 | Primary hotlap baseline |
| F1Laps Australia meta setup (`https://www.f1laps.com/f1-26/setups/australia/meta/`) | Live checked on 2026-06-05 | More stable comparison baseline |
| `docs/tracks/f1-25/australia-albert-park.md` | F1 25 track carryover | Track focus for aero, brakes, and traction |
| `docs/notes/f1-26/setup-meta-analysis.md` | Early F1 26 sample | Plausibility check |

## Setup Values

| Area | Value |
| --- | --- |
| Aerodynamics | Front Wing `42`, Rear Wing `12` |
| Transmission | On-throttle Differential `85%`, Off-throttle Differential `30%` |
| Suspension Geometry | Front Camber `-3.50`, Rear Camber `-2.00`, Front Toe `0.00`, Rear Toe `0.10` |
| Suspension | Front Suspension `39`, Rear Suspension `3`, Front Anti-Roll Bar `3`, Rear Anti-Roll Bar `11`, Front Ride Height `20`, Rear Ride Height `45` |
| Brakes | Brake Pressure `100%`, Front Brake Bias `56%` |
| Tyres | Front Right `28.5 psi`, Front Left `28.5 psi`, Rear Right `21.0 psi`, Rear Left `21.0 psi` |

## Target

Aggressive dry hotlap baseline for Albert Park with strong front bite, high rotation, and minimal rear drag. The setup prioritizes the T1/T2 run, T3 braking zone, fast direction changes T6-T10, and traction out of T11/T12 plus the final corner sequence. It is not intended as a race setup.

## Handling

- Turn-in: Very direct through `42` front wing, `0.00` front toe, and stiff front suspension.
- Mid-corner: High rotation through low rear wing, open off-throttle diff, and high rear-ARB relation.
- Traction: On-throttle diff `85%` gives strong drive, but can create wheelspin out of T3, T11/T12, and sector 3.
- Braking Stability: `100%` brake pressure with `56%` bias is optimized for lap time; with front lockups, lower bias to `55%` or pressure to `99%`.
- Tyre Wear: Secondary for Time Trial; high front pressures and strong front axle can build temperature over several attempts.

## Changes & Effects

| Change | Reason | Effect |
| --- | --- | --- |
| Front Wing `25` Meta -> `42` Hotlap | More front load for T1, T6-T8, and T9/T10. | Faster turn-in and more confidence in fast passages; rear becomes more sensitive. |
| Rear Wing `25` Meta -> `12` Hotlap | Prioritize top speed and rotation for the long full-throttle sections. | Less drag and freer car; less safety margin under acceleration. |
| On-throttle-Diff `60%` Meta -> `85%` Hotlap | Maximum traction/drive with clean throttle foot. | Better acceleration, but higher wheelspin risk with controller or too early full throttle. |
| Off-throttle-Diff `40%` Meta -> `30%` Hotlap | More rotation under braking and turn-in. | Helps T3 and sector 3; can become nervous when trail braking. |
| Front Suspension `37` Meta -> `39`, Rear Suspension `13.5` Meta -> `3` | Direct front with soft rear for traction and kerb absorption. | Strong direction change, but the rear can move during load changes. |
| Front ARB `12.5` Meta -> `3`, Rear ARB `8` Meta -> `11` | More mechanical rotation without further rear-wing loss. | Better corner rotation; too much steering angle or kerb attack can trigger oversteer. |
| Front Ride Height `24` Meta -> `20`, Rear Ride Height `50` Meta -> `45` | Lower centre of gravity and less drag for TT. | More pace, but check bottoming/scraping on kerbs. |
| Front Pressure `24.2 psi` Meta -> `28.5 psi`, Rear Pressure `21.3 psi` Meta -> `21.0 psi` | Prioritize front response and rolling resistance for a fast lap, secure rear traction. | Sharp front axle; if the front overheats, lower front pressure in `0.2` steps. |

## Fine-Tuning

| Symptom | Adjustment |
| --- | --- |
| Rear steps out in T9/T10 or sector 3 | Rear Wing `12 -> 14` or On-throttle-Diff `85 -> 80` |
| Wheelspin on corner exit | On-throttle-Diff `85 -> 80`, Rear ARB `11 -> 9`, or Rear Pressure `21.0 -> 20.8` |
| Front lockups in T1/T3 | Brake Bias `56 -> 55` or Brake Pressure `100 -> 99` |
| Understeer in T6-T8 | Front Wing `42 -> 43` or Front ARB `3 -> 4` |
| Too slow on the straights | Front Wing `42 -> 40`; only test if T9/T10 remains stable |
| Car bottoms on kerbs | Front Ride Height `20 -> 21`, Rear Ride Height `45 -> 46` |

## Test Result

| Lap/Stint | Time | Tyre Age | Note |
| --- | --- | --- | --- |
| F1Laps top entry | `1:16.433` | TBD | Mercedes, Time Trial, Controller; Equal Performance and assists unknown |
| Own Test | TBD | TBD | Validate setup in the same session, weather, tyres, and input device |
