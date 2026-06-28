# Assetto Corsa - Setup Parameters

## Purpose

This file describes the setup areas for Assetto Corsa. Unlike F1 25/F1 26, there are no globally uniform value ranges here. Every exact value must come from the concrete vehicle setup screen, a setup file, telemetry, or a documented source.

Sources:

- docs/shared/vehicle-setup-reference.md
- docs/simulations/assetto-corsa/setup-reference.md
- https://steamcommunity.com/sharedfiles/filedetails/?id=2231125504
- docs/shared/setup-principles.md

## Parameter Areas

| Area | Parameter | Value Range | Documentation Rule |
| --- | --- | --- | --- |
| Aero | Front Wing / Splitter | vehicle-specific | Document effect on front downforce, drag, and high-speed understeer. |
| Aero | Rear Wing | vehicle-specific | Document effect on rear stability, top speed, and high-speed oversteer. |
| Alignment | Front/rear camber | vehicle-specific | Separate cold value, hot pattern, and inside/middle/outside temperatures. |
| Alignment | Front/rear toe | vehicle-specific | Check sign in the setup screen; note source or screenshot context. |
| Dampers | Bump / Rebound | vehicle-specific | Document slow/fast only if the vehicle offers this split. |
| Drivetrain | Diff Power | vehicle-specific | Consider drivetrain concept: RWD, FWD, and AWD react differently. |
| Drivetrain | Diff Coast | vehicle-specific | Test braking/turn-in stability and rotation separately. |
| Drivetrain | Diff Preload | vehicle-specific | Carry over influence on initial rotation and traction only with a test note. |
| Gears | Final Drive / individual gears | vehicle-specific | Document top speed at the end of the longest straight and rev reserve. |
| Suspension | Spring Rate | vehicle-specific | Note mechanical grip, kerb behaviour, pitch/roll, and bottoming. |
| Suspension | Ride Height | vehicle-specific | Check static value plus behaviour with fuel load, tyres, and bumps. |
| Suspension | Anti-Roll Bars | vehicle-specific | Document front/rear balance, turn-in, mid-corner, and traction. |
| Suspension Adv. | Travel Range / Bumpstop / Packers | vehicle-specific | Change only with ground-contact/kerb/bottoming observations. |
| Brakes | Brake Power | vehicle-specific | Weigh lockup risk against braking distance. |
| Brakes | Brake Bias | vehicle-specific | Document front and rear lockups separately. |
| Tyres | Cold Pressure | vehicle-/tyre-/track-dependent | Document cold, hot, and stint length; no target values without a source. |
| Tyres | Compound | vehicle-specific | Evaluate hotlap/race and temperature window separately. |

## Basic Effects

| Symptom | First Possible Check | Typical Setup Direction |
| --- | --- | --- |
| Understeer on turn-in | Brake bias, front pressure, front toe, diff coast | More rotation via rearward brake bias, more direct front, or more open diff coast. |
| Oversteer on turn-in | Brake bias, rear toe, diff coast, rear damping | Bias forward, stabilize rear, or lock diff coast more. |
| Understeer in fast corners | Aero balance and ride height | More front aero or less rear aero if the rear remains stable. |
| Oversteer in fast corners | Aero balance and rear platform | More rear aero or less front aero. |
| Wheelspin on exit | Diff power, rear ARB, rear pressure, throttle application | Reduce diff power, soften/stabilize rear, check pressure window. |
| Front lockups | Brake bias, brake power, front pressure | Move bias rearward or reduce brake power. |
| Rear lockups | Brake bias, diff coast, rear stability | Move bias forward or lock diff coast more. |
| Tyres overheating | Pressure, toe, sliding, camber | Reduce sliding, reduce toe, validate pressure window. |
| Too little top speed | Aero, toe, gear ratio, pressure | Lower wings, check toe, test longer gearing. |

## Working Rule

Assetto Corsa values are documented only vehicle- and track-specifically. If a source only describes a general direction, it is marked as `Derived`; concrete numbers remain `TBD` until they have been validated in the vehicle.

Use [setup-reference.md](setup-reference.md) for detailed AC/ACC source synthesis and [../../shared/vehicle-setup-reference.md](../../shared/vehicle-setup-reference.md) for simulator-independent setup physics.
