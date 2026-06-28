# F1 26 - Simulation Overview

## Purpose

This file collects basic information about F1 26 as setup context. F1 26 is treated here as very closely related to F1 25: same setup logic and largely the same track baseline, but different cars, teams, and early meta values.

## Source Status

Source: https://www.f1laps.com/f1-26/

Evaluation status: 2026-06-05. F1Laps currently lists `25` tracks, `150` shared setups, and `961` logged laps for F1 26. Notable: compared with the existing F1 25 track documentation, `Spain (Madrid) - Madring` is additionally listed.

## Relationship to F1 25

- Track characteristics can generally be carried over from `docs/tracks/f1-25/`.
- F1 26 files should only document differences, new cars, and new setup meta.
- Do not duplicate track files as long as layout or handling is not demonstrably different.
- Madrid is documented as its own F1 26 difference because there is no F1 25 baseline file.

## Vehicle Performance

Alex Gillon's performance index for the F1 25: 2026 Season Pack is documented in `docs/notes/f1-26/car-performance-index.md`. For setups without Equal Performance, Mercedes is the reference; Ferrari, McLaren, and Red Bull form the top group, while Cadillac and Aston Martin are ranked clearly further back.

## To Document

- game version and patch level
- team/vehicle and Equal Performance status
- Controller or Wheel
- assists
- session type: Time Trial, Qualifying, or Race
- weather, track temperature, tyre compound, and fuel load

## Open Points

- Which F1 26 game version serves as the reference?
- Are car differences active in the mode being used, or is Equal Performance enabled?
- Which tracks are finally available in game if F1Laps is updated after release?
