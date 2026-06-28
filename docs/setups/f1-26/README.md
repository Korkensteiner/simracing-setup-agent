# F1 26 - Setup Index

## Purpose

This area contains concrete F1 26 setups. Because F1 26 is treated as an F1 25-adjacent baseline with different cars, every setup must clearly name the team/vehicle used.

## Recommended Structure

```text
docs/setups/f1-26/
  generic/
    audi/
      dry-balanced.md
  australia/
    mercedes/
      dry-time-trial.md
      dry-race-stable.md
    ferrari/
      dry-time-trial.md
```

## Required Context

Every setup needs:

- track and layout
- team/vehicle
- Equal Performance: yes/no/unknown
- mode: Time Trial, Qualifying, or Race
- controller/wheel and assists
- weather, tyre compound, track temperature, and fuel load

## Setup Targets

Use clear file names:

- `dry-time-trial.md` for hotlap pace
- `dry-race-stable.md` for reproducible race pace
- `wet-race.md` for wet races
- `controller-stable.md` for controllable handling

## Comparability

F1 25 values are only starting points. In F1 26, wings, differential, ride height, and tyre pressures must be revalidated because the cars are different.
