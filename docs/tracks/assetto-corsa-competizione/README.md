# Assetto Corsa Competizione - Track Index

## Purpose

This area contains ACC-specific track documentation. General circuit geometry and reusable layout notes live in [../../shared/tracks/](../../shared/tracks/). ACC track files should add simulator-specific kerb behaviour, tyre load, brake temperature, race/stint relevance, and GT car setup focus.

## Recommended Structure

```text
docs/tracks/assetto-corsa-competizione/
  monza.md
  spa-francorchamps.md
  nurburgring.md
  <track>.md
```

## Track References

| Track | File | Status |
| --- | --- | --- |
| TBD | TBD | No ACC-specific track profiles documented yet |

## Required Context

Every ACC track file needs:

- ACC track name and layout if variants exist
- shared track profile link if available
- braking zones and ABS/brake temperature relevance
- kerb usage and bumpstop/damper relevance
- traction zones and TC/preload relevance
- aero/top-speed relevance
- tyre load, pressure sensitivity, and race stint concerns
- wet/rain notes if known

## Working Rule

Only duplicate general circuit facts if they are ACC-specific in effect. Otherwise link the matching shared track profile.
