# Assetto Corsa - Setup Index

## Purpose

This area contains concrete Assetto Corsa setups. Every setup must clearly name the vehicle and track/layout because value ranges and useful changes are not global.

## Recommended Structure

```text
docs/setups/assetto-corsa/
  monza/
    bmw-m3-e30/
      dry-hotlap.md
      dry-race-stable.md
    ferrari-458-gt2/
      dry-race-stable.md
```

## Setup References

| Track | Vehicle | Setup | Status |
| --- | --- | --- | --- |
| Red Bull Ring GP | Tatuus FA01 | [dry-baseline.md](red-bull-ring-gp/tatuus-fa01/dry-baseline.md) | First dry driving baseline from local Tatuus baseline plus track-derived tuning |
| Red Bull Ring GP | Tatuus FA01 | [dry-hotlap.md](red-bull-ring-gp/tatuus-fa01/dry-hotlap.md) | Aggressive dry hotlap derivative from baseline and screenshot gears |

## Required Context

Every setup needs:

- Assetto Corsa version, Content Manager / CSP if relevant
- vehicle, class, drivetrain concept, and Kunos/mod status
- track and layout
- mode: Hotlap, Qualifying, Race, Drift, or Training
- weather, time of day, track grip, air/track temperature
- tyre compound, cold pressures, hot pressures, and stint length
- fuel load
- input device, assists, and ABS/TC status

## Setup Targets

Use clear file names:

- `dry-hotlap.md` for a fast lap
- `dry-race-stable.md` for reproducible race pace
- `wet-race.md` for rain or wet mod/CSP conditions, if used
- `controller-stable.md` for controllable handling with a gamepad
- `drift.md` for drift setups

## Comparability

Assetto Corsa setups are only comparable when vehicle, tyres, grip level, temperature, fuel load, and track/layout are identical or clearly marked. Community values without this context remain `Source missing` or `Assumption`.
