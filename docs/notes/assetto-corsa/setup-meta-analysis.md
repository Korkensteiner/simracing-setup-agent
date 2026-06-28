# Assetto Corsa - Setup Meta Analysis

## Source and Method

Source: https://steamcommunity.com/sharedfiles/filedetails/?id=2231125504

Evaluated on 2026-06-15. A single community fundamentals guide was reviewed. The source does not contain a robust database with lap times, vehicles, tracks, and setup values. This file is therefore not a numeric meta, but a structured derivation for setup work.

## Data Quality

| Criterion | Assessment |
| --- | --- |
| Source | Community guide |
| Vehicle Coverage | not systematic |
| Track Coverage | not systematic |
| Value Ranges | not robust |
| Concrete Setup Values | not adopted |
| Usability | good for fundamentals and troubleshooting |

## Global Tendencies

- Assetto Corsa setups must first be guided by symptoms, not by global target values.
- Tyre pressures and temperatures are central control variables, but need vehicle- and compound-specific target ranges.
- Aero changes are strongly track-dependent: high-speed stability and top speed must be evaluated together.
- Differential work is especially important for RWD vehicles, but FWD/AWD reactions differ clearly.
- Suspension and damping must be tested with kerbs, bumps, and load changes; table values alone are not enough.
- Brake bias should be drivable and lockup-stable, not just theoretically short under braking.

## Practical Derivation

For new Assetto Corsa setups, use this order:

1. Document a baseline with the default setup.
2. Calibrate tyres: cold pressure, hot pressure, temperature pattern, stint length.
3. Define brake bias and brake power for stable braking zones.
4. Tune differential for turn-in, coast stability, and corner exit.
5. Check aero and ride height for track character.
6. Fine-tune ARB/springs/dampers for kerbs, load changes, and balance.
7. Finalize gear ratio only once aero and traction are stable.

## Open Data

- Vehicle-specific setup ranges are missing.
- Tyre pressure and temperature windows per vehicle/compound are missing.
- Track-specific aero and gear targets are missing.
- No validated hotlap or race baselines exist.
