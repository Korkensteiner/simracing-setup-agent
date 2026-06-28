# Assetto Corsa Competizione - Setup Parameters

## Purpose

This file lists ACC setup areas and documentation rules. General cause-effect relationships are documented in [../../shared/vehicle-setup-reference.md](../../shared/vehicle-setup-reference.md). ACC-specific interpretation and source conflicts are documented in [setup-reference.md](setup-reference.md).

## Sources

- docs/shared/vehicle-setup-reference.md
- docs/simulations/assetto-corsa-competizione/setup-reference.md
- docs/simulations/assetto-corsa/setup-reference.md
- https://driver61.com/wp-content/uploads/2021/04/Driver61-Assetto-Corsa-Competizione-Setup-Guide-V1.pdf
- https://coachdaveacademy.com/tutorials/the-ultimate-acc-car-setup-guide/
- https://traxion.gg/assetto-corsa-competizione-basic-setup-guide/

## Parameter Areas

| Area | Parameter | Documentation Rule |
| --- | --- | --- |
| Tyres | Cold pressure | Record cold value, hot pressure after representative laps, air/track temperature, stint length, and tyre set state. |
| Tyres | Hot pressure | Mark source/version for any target range; Coach Dave and Traxion targets differ, so current ACC version matters. |
| Tyres | Temperature spread | Record inside/middle/outside temperatures if available; note graining/blistering symptoms separately. |
| Electronics | TC1 | Document traction symptom, intervention feel, tyre wear, and wet/dry context. |
| Electronics | TC2 | Document cut intensity and relation to TC1; do not change without traction symptom. |
| Electronics | ABS | Document lockup tendency, brake confidence, tyre wear, and wet/dry context. |
| Electronics | ECU map | Document power delivery, fuel use, traction, and race strategy effect. |
| Brakes | Brake bias | Separate front lockup, rear lockup, entry rotation, and trail-braking stability. |
| Brakes | Brake pads | Document pad choice for hotlap, sprint, endurance, wet/cold, or practice wear simulation. |
| Brakes | Brake ducts | Record brake temperature, tyre heat influence, drag/top-speed effect, and weather. |
| Alignment | Camber | Document tyre temperature spread and lateral grip; avoid copying extreme meta values without version/car context. |
| Alignment | Toe | Document sign convention, tyre heat, drag, straight stability, and rotation effect. |
| Alignment | Caster | Document steering feel, dynamic camber effect, and high-speed understeer/stability. |
| Aero | Front splitter | Document high-speed front grip, drag, and rear stability side effects. |
| Aero | Rear wing | Document high-speed rear stability, drag, top speed, and race consistency. |
| Aero | Ride height / rake | Document bottoming, pitch sensitivity, diffuser/floor confidence, kerb behaviour, and top speed. |
| Suspension | Wheel rate | Document platform support, mechanical grip, bumps, kerbs, and tyre load. |
| Suspension | Anti-roll bars | Document turn-in, mid-corner balance, traction, and tyre wear. |
| Suspension | Bumpstop rate | Document support at travel limit, bottoming, kerb harshness, and aero platform. |
| Suspension | Bumpstop range | Document when bumpstop engages and whether travel is sufficient. |
| Dampers | Bump / slow bump | Document load application under braking, steering, and throttle. |
| Dampers | Rebound / slow rebound | Document recovery and chassis control after load transfer. |
| Dampers | Fast bump | Document kerb and bump absorption. |
| Dampers | Fast rebound | Document recovery after kerbs and repeated bumps. |
| Differential | Preload | Document entry rotation, brake release, traction, and initial throttle behaviour. |
| Fuel / Strategy | Fuel load | Document target race length, balance change, tyre load, and ride-height effect. |

## Working Rule

ACC setup values are only reusable when game version, car, track, session, weather, tyre state, fuel load, and hot tyre data are documented. If any of those are missing, mark the value as `Source missing`, `Assumption`, or `Derived`.
