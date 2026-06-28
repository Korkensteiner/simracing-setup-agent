# Red Bull Ring GP - Tatuus FA01 - Dry Hotlap

## Context

| Field | Value |
| --- | --- |
| Simulation | Assetto Corsa |
| Game Version | TBD |
| Content Manager / CSP | CSP locally present: `0.2.11` according to `last.ini`; usage TBD |
| Vehicle | Tatuus FA01 / `tatuusfa1` |
| Kunos/Mod | Kunos original |
| Drivetrain Concept | RWD, Single Seater, sequential, turbo |
| Track/Layout | Red Bull Ring GP / `ks_red_bull_ring/layout_gp` |
| Mode | Dry Hotlap |
| Weather/Time of Day | Dry, time of day TBD |
| Track Grip | Optimum/Fast, assumption |
| Air/Track Temperature | TBD |
| Tyre Compound | `TYRES=1`, adopted from local baseline |
| Fuel Load | `5 L` |
| Input Device | Wheel, assumption |
| Assists | Factory/Server-Default, TBD |

## Source Status

| Source | Status | Usage |
| --- | --- | --- |
| [dry-baseline.md](dry-baseline.md) | adopted | stability baseline and screenshot gear values |
| [red-bull-ring-gp.md](../../../tracks/assetto-corsa/red-bull-ring-gp.md) | adopted | Track focus: T1/T3/T4 traction, T4 braking stability, sector 3 aero |
| Local AC file `content/cars/tatuusfa1/ui/ui_car.json` | checked | vehicle data: `198bhp`, `230Nm`, `455kg`, `230+km/h` |
| https://steamcommunity.com/sharedfiles/filedetails/?id=2231125504 | adopted | general setup effect logic |

## Setup Values

| Area | Value |
| --- | --- |
| Aero | Front Wing `6`, Rear Wing `5` |
| Alignment | Camber LF/RF `-3.3`, LR/RR `-2.2`; Toe LF/RF `5`, LR/RR `7` |
| Dampers | Bump HF/LR/RR `23`; Fast Bump HF/LR/RR `30`; Rebound HF/LR/RR `16`; Fast Rebound HF/LR/RR `14` |
| Drivetrain | Diff Power `50`, Diff Coast `50` |
| Gears | 1st `14/33` (`94 km/h`), 2nd `18/35` (`115 km/h`), 3rd `18/28` (`143 km/h`), 4th `21/27` (`173 km/h`), 5th `20/22` (`202 km/h`), 6th `26/24` (`242 km/h`) |
| Suspension | Front ARB `27`, Rear ARB `4`; Spring HF `82`, LR/RR `94`; Rod Length HF `20`, LR/RR `17` |
| Suspension Adv. | Packer Range LF/RF `30`, LR/RR `59` |
| Brakes | Brake Power `100`, Front Bias `53` |
| Tyres | LF/RF/LR/RR Cold Pressure `17`, Tyre Set `1` |
| Fuel | `5 L` |

## In-Game Gears

| Gear | In-Game Ratio | Max Speed |
| --- | --- | ---: |
| 1st Gear | `14/33` | `94 km/h` |
| 2nd Gear | `18/35` | `115 km/h` |
| 3rd Gear | `18/28` | `143 km/h` |
| 4th Gear | `21/27` | `173 km/h` |
| 5th Gear | `20/22` | `202 km/h` |
| 6th Gear | `26/24` | `242 km/h` |

If you hit the limiter before T3 or T4, first test 6th gear one step longer. If T1/T3 exit is too sluggish, test 2nd/3rd gear one step shorter.

## Assetto Corsa INI Values

```ini
[ARB_FRONT]
VALUE=27

[ARB_REAR]
VALUE=4

[BRAKE_POWER_MULT]
VALUE=100

[CAMBER_LF]
VALUE=-33

[CAMBER_LR]
VALUE=-22

[CAMBER_RF]
VALUE=-33

[CAMBER_RR]
VALUE=-22

[CAR]
MODEL=tatuusfa1

[DAMP_BUMP_HF]
VALUE=23

[DAMP_BUMP_LR]
VALUE=23

[DAMP_BUMP_RR]
VALUE=23

[DAMP_FAST_BUMP_HF]
VALUE=30

[DAMP_FAST_BUMP_LR]
VALUE=30

[DAMP_FAST_BUMP_RR]
VALUE=30

[DAMP_FAST_REBOUND_HF]
VALUE=14

[DAMP_FAST_REBOUND_LR]
VALUE=14

[DAMP_FAST_REBOUND_RR]
VALUE=14

[DAMP_REBOUND_HF]
VALUE=16

[DAMP_REBOUND_LR]
VALUE=16

[DAMP_REBOUND_RR]
VALUE=16

[DIFF_COAST]
VALUE=50

[DIFF_POWER]
VALUE=50

[FRONT_BIAS]
VALUE=53

[FUEL]
VALUE=5

[INTERNAL_GEAR_2]
VALUE=1

[INTERNAL_GEAR_3]
VALUE=2

[INTERNAL_GEAR_4]
VALUE=4

[INTERNAL_GEAR_5]
VALUE=7

[INTERNAL_GEAR_6]
VALUE=10

[INTERNAL_GEAR_7]
VALUE=14

[PACKER_RANGE_LF]
VALUE=30

[PACKER_RANGE_LR]
VALUE=59

[PACKER_RANGE_RF]
VALUE=30

[PACKER_RANGE_RR]
VALUE=59

[PRESSURE_LF]
VALUE=17

[PRESSURE_LR]
VALUE=17

[PRESSURE_RF]
VALUE=17

[PRESSURE_RR]
VALUE=17

[ROD_LENGTH_HF]
VALUE=20

[ROD_LENGTH_LR]
VALUE=17

[ROD_LENGTH_RR]
VALUE=17

[SPRING_RATE_HF]
VALUE=82

[SPRING_RATE_LR]
VALUE=94

[SPRING_RATE_RR]
VALUE=94

[TOE_OUT_LF]
VALUE=5

[TOE_OUT_LR]
VALUE=7

[TOE_OUT_RF]
VALUE=5

[TOE_OUT_RR]
VALUE=7

[TYRES]
VALUE=1

[WING_1]
VALUE=6

[WING_2]
VALUE=5
```

## Target

A fast dry lap with more rotation than the baseline. Priority: accelerate cleanly out of T1 and T3, hit T4 with controlled rotation, and carry sector 3 without understeer.

## Handling

- Turn-in: Sharper through Front Wing `6`, Front Toe `5`, Front ARB `27`, and Diff Coast `50`.
- Mid-corner: More rotation through Rear ARB `4` and lower rear wing.
- Traction: Diff Power `50` gives significantly more uphill drive, but needs clean throttle out of T1/T3.
- Braking Stability: Bias `53` is hotlap-oriented; T4 can become livelier with it.
- Kerbs/Bumps: Fast Bump `30` lets exit kerbs work better without making the platform completely soft.
- Tyres: pressure remains at `17` until hot values are available; with overheating, check driving style/toe first.

## Changes & Effects

| Change | Reason | Effect |
| --- | --- | --- |
| Fuel `20 -> 5` | Hotlap instead of stint. | Less weight, better braking and turn-in. |
| Front Wing `5 -> 6`, Rear Wing `6 -> 5` | More front and less drag/rear calm for rotation. | Faster in sector 3 and more top speed; rear becomes more sensitive. |
| Diff Coast `90 -> 50` | The Tatuus only allows `10/50/90`; `50` gives significantly more rotation than the stable baseline. | Better turn-in rotation in T3/T4; return to `90` with trail-brake oversteer. |
| Diff Power `10 -> 50` | The Tatuus only allows `10/50/90`; `50` gives more drive from the uphill acceleration zones. | Better traction with clean throttle; with wheelspin, return to `10`. |
| Front ARB `28 -> 27`, Rear ARB `2 -> 4` | Increase rotation without losing front grip. | Less understeer; can become more nervous over kerbs. |
| Front Bias `54 -> 53` | Later braking and more rotation. | More pace in T3/T4, but less safety margin with rear lockups. |
| Front Camber `-3.2 -> -3.3`, Rear Camber `-2.1 -> -2.2` | More grip for fast corners. | Better hold in sector 3; check temperature pattern. |
| Front Toe `4 -> 5`, Rear Toe `8 -> 7` | Sharper turn-in and less rear scrub. | More direct, but less stable on exit. |
| Fast Bump `31 -> 30`, Rebound `15 -> 16` | Tolerate kerbs and settle the platform faster after load changes. | Better exit-kerb usage; if the car hops, return Fast Bump to `31-32`. |

## Fine-Tuning

| Symptom | Adjustment |
| --- | --- |
| Rear steps out under braking in T4 | Front Bias `53 -> 54` or Diff Coast `50 -> 90` |
| Wheelspin out of T1/T3 | Diff Power `50 -> 10`, Rear ARB `4 -> 3`, or smoother throttle application |
| Understeer in sector 3 | Front Wing `6 -> 7` or Front ARB `27 -> 26` |
| Too little top speed | Rear Wing `5 -> 4`; only if sector 3 remains stable |
| Front lockups | Front Bias `53 -> 52` or Brake Power `100 -> 98` |
| Car hops over exit kerbs | Fast Bump `30 -> 29` or Rear ARB `4 -> 3` |
| Tyres drop off after 2 laps | Toe LF/RF `5 -> 4`, Rear Toe `7 -> 8`, correct pressure after hot-pressure data |

## Test Result

| Lap/Stint | Time | Tyre Age/Fuel | Note |
| --- | --- | --- | --- |
| Hotlap Test | TBD | `5 L`, tyres TBD | Outlap + 3 push laps; note best lap and hot pressures. |
| Comparison against `dry-baseline.md` | TBD | same conditions | Check delta in T1/T3 exit, T4 braking, and sector 3. |

## Assumptions / Data Quality

- Hotlap values are a technical derivation from baseline and track character, not driven meta yet.
- Gear values are adopted from your AC setup screen/screenshot.
- Tyre pressures remain at `17` until hot pressures and temperature pattern have been measured.
- `WING_1` is treated as front wing and `WING_2` as rear wing; check in the setup screen.
