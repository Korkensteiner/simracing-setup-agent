# Red Bull Ring - GP

## Context

| Field | Value |
| --- | --- |
| Simulation | Assetto Corsa |
| Track/Layout | Red Bull Ring GP / `ks_red_bull_ring/layout_gp` |
| Kunos/Mod | Kunos, Red Pack DLC |
| Mod Version | Kunos original, local installation |
| Reference Vehicles | Tatuus FA01, Formula/Single Seater |

## Character

- Shared circuit profile: [Red Bull Ring](../../shared/tracks/austria-red-bull-ring.md).
- Downforce Level: medium to low; long full-throttle passages force a drag compromise, but sector 3 needs front confidence.
- Tyre Load: medium; short lap, many hard braking/acceleration phases, left-side load from several right-handers.
- Top-Speed Relevance: high; start/finish, T1-T3, and T3-T4 are decisive.
- Traction Relevance: high; T1, T3, and T4 strongly determine lap time.
- Kerb Usage: important, but do not overdrive track limits and exit kerbs aggressively.
- Bumps/Compressions: elevation changes and hard braking zones load pitch stability.

## Braking Zones

T1 is uphill and tempts late braking; exit is more important than the final metre on entry. T3 is the most important overtaking and braking zone, also uphill, but with a strong traction focus on exit. T4 is downhill and therefore easier to overdrive; here the car needs more braking stability than maximum rotation.

## Kerbs & Bumps

Exit kerbs in T1, T3, and sector 3 are useful for lap time, but can unsettle the light formula car during acceleration. The setup should tolerate fast kerb contacts without making the platform so soft that sector 3 becomes vague.

## Traction

The critical traction points are T1, T3, and T4. Too much diff locking or too stiff a rear axle creates wheelspin; too little locking costs uphill drive. Throttle application and rear ARB are more important here than pure peak rotation.

## Aero-Balance

The Red Bull Ring rewards low drag, but the Tatuus FA01 needs enough rear calm for fast direction changes and the final corners. A slightly top-speed-oriented front with a stable rear is more useful for a first baseline than an aggressive low-downforce setup.

## Tyres & Temperatures

Treat cold pressures only as starting values. Check hot pressures and inside/middle/outside temperatures after at least three flying laps. If the front pushes in sector 3, check front pressure/front wing first, instead of immediately making the rear nervous.

## Setup Notes

- Hotlap: make front wing and diff coast progressively more aggressive if T4 remains stable.
- Race: make brake bias more stable, keep rear ARB low, and validate tyre pressures through stint data.
- Road Cars: more kerb and braking stability, less aggressive toe/camber values.
- GT: weigh top speed against traction out of T1/T3; check ABS lockup balance separately.
- Formula/Prototype: prioritize platform stability and aero confidence for sector 3.
- Controller/Wheel: controller needs a less aggressive front and more diff/rear calm on exit.

## Sources

- Local Assetto Corsa installation: `content/tracks/ks_red_bull_ring/ui/layout_gp/ui_track.json`, length `4326`, width `12`, direction `clockwise`, pit boxes `24`.
- Local Assetto Corsa installation: `content/tracks/ks_red_bull_ring/layout_gp/data/surfaces.ini`, main asphalt friction `0.995`, kerbs `0.95`.
- https://en.wikipedia.org/wiki/Red_Bull_Ring
- https://de.wikipedia.org/wiki/Red_Bull_Ring
- docs/tracks/f1-25/austria-red-bull-ring.md
