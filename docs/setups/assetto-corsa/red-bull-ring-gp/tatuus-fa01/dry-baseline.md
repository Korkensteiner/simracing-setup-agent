# Red Bull Ring GP - Tatuus FA01 - Dry Baseline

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
| Mode | Dry Baseline for Practice/kurzen Race-Stint |
| Weather/Time of Day | Dry, time of day TBD |
| Track Grip | TBD; Startannahme: Optimum/Fast |
| Air/Track Temperature | TBD |
| Tyre Compound | `TYRES=1`, adopted from local baseline |
| Fuel Load | `20 L`, assumption for kurzen Stint |
| Input Device | Wheel, assumption |
| Assists | Factory/Server-Default, TBD |

## Source Status

| Source | Status | Usage |
| --- | --- | --- |
| Local AC file `content/cars/tatuusfa1/ui/ui_car.json` | checked | vehicle data: `198bhp`, `230Nm`, `455kg`, `230+km/h`, RWD/Single-Seater-Context |
| Local AC file `Documents/Assetto Corsa/setups/tatuusfa1/generic/last.ini` | adopted | Primaere valuesbasis; keine vorhandene Red-Bull-Ring-Tatuus-Datei gefunden |
| Local AC file `content/tracks/ks_red_bull_ring/ui/layout_gp/ui_track.json` | checked | Trackdaten: GP-Layout, `4326 m`, `12 m`, clockwise |
| `docs/tracks/assetto-corsa/red-bull-ring-gp.md` | adopted | Track focus: top speed, T1/T3/T4 traction, T4 braking stability, sector 3 aero |
| https://steamcommunity.com/sharedfiles/filedetails/?id=2231125504 | adopted | General setup effect logic for aero, diff, brakes, tyres, and suspension |

## Setup Values

| Area | Value |
| --- | --- |
| Aero | Front Wing `5`, Rear Wing `6` |
| Alignment | Camber LF/RF `-3.2`, LR/RR `-2.1`; Toe LF/RF `4`, LR/RR `8` |
| Dampers | Bump HF/LR/RR `23`; Fast Bump HF/LR/RR `31`; Rebound HF/LR/RR `15`; Fast Rebound HF/LR/RR `14` |
| Drivetrain | Diff Power `10`, Diff Coast `90` |
| Gears | 1st `14/33` (`94 km/h`), 2nd `18/35` (`115 km/h`), 3rd `18/28` (`143 km/h`), 4th `21/27` (`173 km/h`), 5th `20/22` (`202 km/h`), 6th `26/24` (`242 km/h`) |
| Suspension | Front ARB `28`, Rear ARB `2`; Spring HF `80`, LR/RR `94`; Rod Length HF `20`, LR/RR `17` |
| Suspension Adv. | Packer Range LF/RF `30`, LR/RR `59` |
| Brakes | Brake Power `100`, Front Bias `54` |
| Tyres | LF/RF/LR/RR Cold Pressure `17`, Tyre Set `1` |
| Fuel | `20 L` |

## In-Game Gears

The gear values here are the visible values from the Assetto Corsa setup screen. The `INTERNAL_GEAR_*` values in the INI block below are only technical selection indices and not intended for manual entry.

| Gear | In-Game Ratio | Max Speed |
| --- | --- | ---: |
| 1st Gear | `14/33` | `94 km/h` |
| 2nd Gear | `18/35` | `115 km/h` |
| 3rd Gear | `18/28` | `143 km/h` |
| 4th Gear | `21/27` | `173 km/h` |
| 5th Gear | `20/22` | `202 km/h` |
| 6th Gear | `26/24` | `242 km/h` |

Practical rule for Red Bull Ring: if you hit the limiter before T3 or T4, lengthen 6th gear first. If the car accelerates too sluggishly out of T1/T3, test 2nd/3rd gear one step shorter. Afterwards, always document the new visible ratio and max-speed display.

## Assetto Corsa INI Values

```ini
[ARB_FRONT]
VALUE=28

[ARB_REAR]
VALUE=2

[BRAKE_POWER_MULT]
VALUE=100

[CAMBER_LF]
VALUE=-32

[CAMBER_LR]
VALUE=-21

[CAMBER_RF]
VALUE=-32

[CAMBER_RR]
VALUE=-21

[CAR]
MODEL=tatuusfa1

[DAMP_BUMP_HF]
VALUE=23

[DAMP_BUMP_LR]
VALUE=23

[DAMP_BUMP_RR]
VALUE=23

[DAMP_FAST_BUMP_HF]
VALUE=31

[DAMP_FAST_BUMP_LR]
VALUE=31

[DAMP_FAST_BUMP_RR]
VALUE=31

[DAMP_FAST_REBOUND_HF]
VALUE=14

[DAMP_FAST_REBOUND_LR]
VALUE=14

[DAMP_FAST_REBOUND_RR]
VALUE=14

[DAMP_REBOUND_HF]
VALUE=15

[DAMP_REBOUND_LR]
VALUE=15

[DAMP_REBOUND_RR]
VALUE=15

[DIFF_COAST]
VALUE=90

[DIFF_POWER]
VALUE=10

[FRONT_BIAS]
VALUE=54

[FUEL]
VALUE=20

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
VALUE=80

[SPRING_RATE_LR]
VALUE=94

[SPRING_RATE_RR]
VALUE=94

[TOE_OUT_LF]
VALUE=4

[TOE_OUT_LR]
VALUE=8

[TOE_OUT_RF]
VALUE=4

[TOE_OUT_RR]
VALUE=8

[TYRES]
VALUE=1

[WING_1]
VALUE=5

[WING_2]
VALUE=6
```

## Target

Stable dry Red Bull Ring baseline for the Tatuus FA01: good top speed on the long straights, clean traction out of T1/T3/T4, and enough rear calm for the fast second half of the lap. The setup is deliberately not maximum-aggressive, but intended as a validatable first baseline.

## Handling

- Turn-in: Slightly less front wing and front toe than the local baseline, making it calmer on the straights and under hard braking.
- Mid-corner: Front ARB slightly softer and rear ARB minimally more active, so the car rotates better in T3/T4 and sector 3.
- Traction: Diff Power `10` is open and safe; rear ARB remains low to avoid provoking wheelspin.
- Braking Stability: Front Bias `54` and Diff Coast `90` provide maximum safety for T3/T4.
- Kerbs/Bodenwellen: Fast Bump minimal weicher als Baseline, damit Exit-Kerbs das Auto weniger versetzen.
- Tyre Wear/Temperature: Cold pressure remains at `17` until hot pressures and temperature pattern are measured.

## Changes & Effects

| Change | Reason | Effect |
| --- | --- | --- |
| Front Wing `6 -> 5`, Rear Wing `6 -> 6` | Red Bull Ring needs top speed, but the Tatuus must not become loose in sector 3. | Less drag and calmer front; if understeer appears in sector 3, test Front Wing `6` again. |
| Front ARB `30 -> 28` | More mechanical front work in T3/T4 and final corners. | Better corner entry, less pushing; can feel minimally softer during fast direction changes. |
| Rear ARB `0 -> 2` | Slightly more rotation without fully sacrificing traction. | Car rotates more willingly in T3/T4; with wheelspin, return to `1` or `0`. |
| Diff Power remains `10` | The Tatuus only allows `10/50/90`; for a stable baseline, the open step is safest. | Well-controlled corner exit; for hotlap, `50` can be tested. |
| Diff Coast remains `90` | T4 is downhill-critical and needs braking stability. | Very stable braking/coasting; less rotation than hotlap. |
| Front Bias `53 -> 54` | T4 is downhill and more unstable than T1/T3. | More braking calm; with front lockups, return to `53`. |
| Front Toe `5 -> 4` | Long straights and the short lap punish unnecessary scrub. | Slightly more top speed and less front temperature; less aggressive initial turn-in. |
| Front Camber `-3.1 -> -3.2`, Rear Camber `-2.2 -> -2.1` | Strengthen the front for sector 3, protect the rear axle for traction. | More front grip, more stable rear tyres on exit; validate with the temperature pattern. |
| Fast Bump `32 -> 31` | Exit kerbs in T1/T3 and sector 3 should unsettle the car less. | Slightly more kerb tolerance; return to `32` if handling becomes vague. |
| Fuel `30 -> 20` | Kurzer Test-/Practice-Stint statt schwerer Race-Baseline. | Vergleichbare 5-8 laps ohne zu schwere Anfangsphase. |

## Fine-Tuning

| Symptom | Adjustment |
| --- | --- |
| Understeer in sector 3 | Front Wing `5 -> 6` or Front ARB `28 -> 27`; test only one change. |
| Too little top speed before T3/T4 | Front Wing `5 -> 4`; if sector 3 becomes unstable, return to `5`. |
| Wheelspin out of T1/T3 | Keep Diff Power at `10`, Rear ARB `2 -> 1`; then check rear pressure/temperatures. |
| Rear steps out under braking in T4 | Front Bias `54 -> 55`; Diff Coast remains `90`. |
| Front-Lockups T3/T4 | Front Bias `54 -> 53` or Brake Power `100 -> 98`. |
| Car feels nervous in fast corners | Rear Wing `6 -> 7` or Rear Camber `-2.1 -> -2.2`. |
| Tyres get too hot | Front toe `4 -> 3`, reduce sliding, correct cold pressure after hot pressures. |

## Test Result

| Lap/Stint | Time | Tyre Age/Fuel | Note |
| --- | --- | --- | --- |
| Baseline Test | TBD | `20 L`, tyres TBD | Drive 5 timed laps; note hot pressures and I/M/O temperatures. |
| Comparison against `generic/last.ini` | TBD | same conditions | Check: top speed before T3/T4, T4 braking calm, T1/T3 exit, sector 3 balance. |

## Assumptions / Data Quality

- Hard vehicle data comes from the local Kunos UI file; exact setup ranges from `data.acd` were not unpacked.
- The values are a documented driving baseline from local `last.ini` plus track derivation, not driven meta.
- Visible setup gear values are adopted from the AC setup screen/screenshot. The `INTERNAL_GEAR_*` lines in the INI block are only technical import values from Assetto Corsa.
- `WING_1` is treated as front wing and `WING_2` as rear wing; check in the setup screen.
- Tyre pressures deliberately remain at baseline until hot pressures are available.
- Input device, assists, track grip, and temperatures are `TBD` and must be added for comparability.
