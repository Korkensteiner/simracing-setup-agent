# Assetto Corsa Competizione - Setup Index

## Purpose

This area contains concrete ACC setups. Every setup must clearly name game version, car, class, track, weather, tyre state, fuel load, electronics, brake pads, and hot tyre data.

## Recommended Structure

```text
docs/setups/assetto-corsa-competizione/
  monza/
    ferrari-296-gt3/
      dry-hotlap.md
      dry-race-stable.md
    porsche-992-gt3-r/
      wet-race.md
```

## Setup References

| Track | Car | Setup | Status |
| --- | --- | --- | --- |
| TBD | TBD | TBD | No ACC setup files documented yet |

## Required Context

Every ACC setup needs:

- ACC version and tyre model / physics context if known
- vehicle, class, and year
- track and layout
- session goal: Hotlap, Qualifying, Sprint Race, Endurance Race, Wet Race, or Training
- weather, air temperature, track temperature, grip, and time of day
- tyre compound/state, cold pressure, hot pressure, and stint length
- fuel load and race duration target
- TC1, TC2 if available, ABS, ECU map
- brake pads, brake ducts, brake bias
- setup values and change log with reason and effect

## Setup Targets

- `dry-hotlap.md` for peak one-lap pace.
- `dry-race-stable.md` for repeatable race pace.
- `wet-race.md` for wet tyres/rain.
- `endurance.md` for brake/tyre-life-focused long runs.
- `controller-stable.md` for gamepad-stable handling.

## Comparability

ACC setups are only comparable when game version, car, track, weather, tyre model, hot pressures, fuel load, and stint length are documented.
