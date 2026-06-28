# Assetto Corsa - Track Index

## Purpose

This area contains Assetto Corsa track documentation. Unlike F1, track names here must clearly distinguish layouts and mod versions because the same track name can have multiple variants.

General circuit geometry and reusable layout notes live in [../../shared/tracks/](../../shared/tracks/). Assetto Corsa files should link those shared profiles and then add layout IDs, Kunos/mod details, surface data, car-class notes, and sim-specific setup behaviour.

## Recommended Structure

```text
docs/tracks/assetto-corsa/
  monza.md
  spa-francorchamps.md
  nordschleife-touristenfahrten.md
  <track>-<layout>.md
```

## Track References

| Track/Layout | File | Status |
| --- | --- | --- |
| Red Bull Ring GP | [red-bull-ring-gp.md](red-bull-ring-gp.md) | Kunos track data and setup focus documented |

## Required Context

Every track file needs:

- track name and layout
- Kunos original or mod, including mod version if known
- kerbs, bumps, and critical compression points
- braking zones and overtake/race relevance
- traction zones and tyre load
- aero/top-speed relevance
- special requirements for road cars, GT, Formula, or prototypes

## Working Rule

Only create new track files when concrete track information is available. General Assetto Corsa setup rules stay in `docs/simulations/assetto-corsa/` or `docs/notes/assetto-corsa/`.
