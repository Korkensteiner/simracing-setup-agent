# Audi - Dry Balanced Race/Hotlap Baseline

## Context

| Field | Value |
| --- | --- |
| Simulation | F1 26 |
| Game Version | TBD |
| Track | Generic mixed-track baseline, assumption |
| Vehicle/Team | Audi |
| Equal Performance | No / Realistic Performance, assumption |
| Mode | Race/hotlap compromise |
| Weather | Dry |
| Track Temperature | TBD |
| Tyre Compound | Soft for hotlap check, Medium for race check, assumption |
| Fuel Load | Low to medium race fuel, assumption |
| Assists/Controller | TBD |

## Source Status

| Source | Status | Usage |
| --- | --- | --- |
| `docs/notes/f1-26/setup-meta-analysis.md` | F1Laps dry meta, 25 track meta pages, status 2026-06-25 | Primary value basis for global dry median |
| `docs/notes/f1-26/car-performance-index.md` | Alex Gillon performance index, community/creator source | Classify Audi as upper midfield; do not derive setup values |
| `docs/simulations/f1-26/setup-parameters.md` | Value ranges and setup structure | Plausibility check |

## Setup Values

| Area | Value |
| --- | --- |
| Aerodynamics | Front Wing `39`, Rear Wing `28` |
| Transmission | On-throttle Differential `85%`, Off-throttle Differential `40%`, Engine Braking `50%` |
| Suspension Geometry | Front Camber `-3.50`, Rear Camber `-2.00`, Front Toe `0.00`, Rear Toe `0.10` |
| Suspension | Front Suspension `38`, Rear Suspension `14`, Front Anti-Roll Bar `7`, Rear Anti-Roll Bar `8`, Front Ride Height `23`, Rear Ride Height `48` |
| Brakes | Brake Pressure `99%`, Front Brake Bias `56%` |
| Tyres | Front Right `25.6 psi`, Front Left `25.6 psi`, Rear Right `21.4 psi`, Rear Left `21.4 psi` |

## Target

Balanced dry Audi baseline for players who want to switch between race pace and a fast single lap. The setup should be more stable than a pure Time Trial setup, while retaining the direct front and low rolling resistance of the F1 26 dry meta.

## Handling

- Turn-in: Direct, but not quite as sharp as the global median with front suspension `39`; `38` removes some nervousness from kerbs and fast load changes.
- Mid-corner: Rear wing `28` and rear ARB `8` provide more rear reserve than an aggressive hotlap baseline.
- Traction: On-throttle diff `85%` is more open than the dry median `90%`; this means less wheelspin out of slow corners and better tyre stability.
- Braking Stability: Brake pressure `99%` instead of `100%` reduces lockup risk in races without sacrificing much hotlap pace.
- Tyre Wear: Front pressure `25.6 psi` is below the global dry median `26.0 psi` to better absorb several push laps and race stints.

## Changes & Effects

| Change | Reason | Effect |
| --- | --- | --- |
| Rear Wing `27 -> 28` | Audi as upper midfield needs reproducible rear stability for non-Equal-Performance comparisons. | More confidence under acceleration and in fast corners; small top-speed cost. |
| On-throttle-Diff `90% -> 85%` | Race/hotlap compromise instead of pure dry Time Trial median. | Reduces wheelspin and rear-tyre stress; minimally less aggressive drive with perfect throttle foot. |
| Off-throttle-Diff `37.5% -> 40%` | More stability under braking and trail braking. | Calmer rear in long braking phases; slightly less free rotation on turn-in. |
| Front Suspension `39 -> 38`, Rear Suspension `13 -> 14` | Better tolerate kerbs and medium fuel. | Less nervous car over bumps; loses a little maximum direction-change sharpness. |
| Rear ARB `9 -> 8` | Slightly calm rotation so the Audi remains controllable over several laps. | Less snap on corner exit; if understeer appears, `8 -> 9` can go back. |
| Ride Height `22/46 -> 23/48` | Generic baseline must be more fuel- and kerb-friendly than pure TT. | Less bottoming; slightly more drag and higher centre of gravity. |
| Brake Pressure `100% -> 99%` | Improve race stability and controller tolerance. | Fewer front lockups; test `100%` again for pure hotlap. |
| Front Pressure `26.0 -> 25.6 psi`, Rear Pressure `21.3 -> 21.4 psi` | Calm front temperature and slightly stabilize rear axle. | Better repeatability in stint; if front becomes too sluggish, raise in `0.2 psi` steps. |

## Fine-Tuning

| Symptom | Adjustment |
| --- | --- |
| Too little top speed | Rear Wing `28 -> 26`, Front Wing `39 -> 37`; only if the rear remains stable |
| Understeer in medium-speed corners | Front Wing `39 -> 40` or Rear ARB `8 -> 9` |
| Rear steps out on corner exit | On-throttle-Diff `85 -> 80` or Rear ARB `8 -> 7` |
| Front lockups | Brake Bias `56 -> 55` or Brake Pressure `99 -> 98` |
| Car bottoms with race fuel | Front Ride Height `23 -> 24`, Rear Ride Height `48 -> 49` |
| Make more aggressive for short hotlap | Brake Pressure `99 -> 100`, Front Suspension `38 -> 39`, Ride Height `23/48 -> 22/46` |

## Test Result

| Lap/Stint | Time | Tyre Age | Note |
| --- | --- | --- | --- |
| Hotlap Check | TBD | Soft, lap 1-3 | Check DRS/Overtake usage and track top speed |
| Race Check | TBD | Medium, 5-8 laps | Validate front temperature, wheelspin, and bottoming with fuel |

## Assumptions / Data Quality

- Keine Track genannt: Setup ist eine generische Dry-Baseline, kein finaler Track-Spezialist.
- Audi-specific setup raw data is missing; Audi classification comes from the performance index, not telemetry.
- Exact values are derived from the global F1Laps dry median and deliberately shifted conservatively for race/hotlap balance.
- For High-Downforce-Trackn wie Monaco, Singapore, Madrid or Imola braucht das Setup mehr Aero; for Monza, Las Vegas, Spa or Azerbaijan deutlich weniger Aero.
