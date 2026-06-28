# Assetto Corsa - Setup Guide Key Essences

## Sources

- docs/shared/vehicle-setup-reference.md
- docs/simulations/assetto-corsa/setup-reference.md
- https://steamcommunity.com/sharedfiles/filedetails/?id=260129087
- https://driver61.com/wp-content/uploads/2021/04/Driver61-Assetto-Corsa-Competizione-Setup-Guide-V1.pdf
- https://en.wikipedia.org/wiki/Racing_setup
- https://coachdaveacademy.com/tutorials/the-ultimate-acc-car-setup-guide/
- https://traxion.gg/assetto-corsa-competizione-basic-setup-guide/
- https://steamcommunity.com/sharedfiles/filedetails/?id=2231125504
- docs/shared/setup-principles.md

## Core Statement

Assetto Corsa setups should first establish stability, traction, and reproducible handling. Maximum lap time then comes from controlled balance work on aero, differential, tyres, brakes, and suspension.

## Priorities

- Primary: maximize corner-exit grip without making the car slower on the rest of the track.
- Secondary: optimize corner-entry balance without destroying exit traction.
- Driver relation: a theoretically fast setup is worthless if the driver does not trust it.

## Parameter Essences

- Aero: More front downforce reduces medium/high-speed understeer, but costs drag. More rear downforce stabilizes, but costs top speed.
- Camber: More negative camber can improve lateral grip and turn-in, but reduces longitudinal grip under braking/acceleration and can increase temperatures.
- Toe: Toe is effective, but sign-sensitive. Always check how Assetto Corsa or the vehicle displays the value.
- Dampers: Bump/rebound control reaction to load changes and bumps; too hard becomes nervous, too soft becomes sluggish.
- Diff Power: More locking can improve drive, but with too much throttle it can overload both driven wheels.
- Diff Coast: More locking stabilizes while braking/coasting, but can create turn-in understeer.
- Diff Preload: High values can provide stability and traction, but can also make the car tight and reluctant to rotate.
- Gears: Shorter gearing improves acceleration; longer gearing improves top speed and rev reserve.
- Springs/ARB: Stiffer makes the car more direct, softer makes it more forgiving; the effect depends strongly on vehicle geometry and track.
- Ride Height: Only go lower if the car does not bottom out and the aero platform remains stable.
- Brakes: Move brake bias as far rearward as remains stable; rear lockups take priority over theoretical braking distance.
- Tyres: Evaluate cold pressures only through hot pressures, temperatures, and stint length.

## Troubleshooting Derivations

| Problem | First Adjustments |
| --- | --- |
| Loss of control under braking | Move brake bias forward, check damping/rear stability. |
| Front lockups | Move brake bias rearward or reduce brake power. |
| Rear lockups | Move brake bias forward, test more locked diff coast. |
| Understeer on turn-in | Check front pressure, soften front ARB, check front toe/toe-out, open diff coast. |
| Oversteer on turn-in | Check rear pressure, stiffen front ARB, make front toe less aggressive, stabilize rear. |
| Lift-off oversteer | Increase diff coast or preload. |
| Understeer on exit | Stiffen rear ARB, lock diff power more, test stiffer rear springs. |
| Oversteer on exit | Soften rear ARB, open diff power, test softer rear springs. |
| Tyres overheating | Check pressure window, reduce toe, reduce sliding. |
| Tyres stay cold | Lower pressure or test more mechanical load/toe. |
| Too little top speed | Reduce wings, reduce toe, check tyre pressure and gear ratio. |

## Working Rule

Every Assetto Corsa setup note separates `Source`, `Derivation`, `Assumption`, and `Test Result`. Exact values from community guides are not adopted if vehicle, track, conditions, and version are missing.

For detailed option-by-option effects, use [../../shared/vehicle-setup-reference.md](../../shared/vehicle-setup-reference.md). For Assetto Corsa-specific differences and AC/ACC comparison, use [../../simulations/assetto-corsa/setup-reference.md](../../simulations/assetto-corsa/setup-reference.md). For dedicated ACC setup work, use [../../simulations/assetto-corsa-competizione/setup-reference.md](../../simulations/assetto-corsa-competizione/setup-reference.md).
