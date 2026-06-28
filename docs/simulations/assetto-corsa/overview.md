# Assetto Corsa - Simulation Overview

## Purpose

This file collects basic information about Assetto Corsa as setup context. Assetto Corsa is not treated here like a single-vehicle game: setup options, value ranges, and useful target values depend strongly on the vehicle, physics file, and track.

## Source Status

Source: https://steamcommunity.com/sharedfiles/filedetails/?id=2231125504

Evaluated on 2026-06-15. The Steam page shows the guide `Beginner Setup Guide` for Assetto Corsa by `nachedel`; the page also indicates that the community item was removed or marked incompatible. The content is therefore used only as general setup fundamentals and troubleshooting guidance, not as fixed meta.

## Documentation Logic

- Assetto Corsa setups must always name vehicle and track/layout.
- Value ranges are vehicle-specific; do not invent global min/max values.
- Setup options can be missing or named differently depending on vehicle.
- Mod vehicles can have different physics, different setup ranges, and different tyre data.
- Assists, tyre model, track grip, and temperatures are important for comparability.
- General setup physics are documented in [../../shared/vehicle-setup-reference.md](../../shared/vehicle-setup-reference.md); Assetto Corsa-specific interpretation is documented in [setup-reference.md](setup-reference.md). Dedicated ACC documentation lives in [../assetto-corsa-competizione/](../assetto-corsa-competizione/).

## To Document

- game version and content: Kunos original or mod
- vehicle, class, drivetrain concept, and setup-file context
- track and layout
- session type: Hotlap, Qualifying, Race, Drift, or Training
- weather, time of day, track grip, air/track temperature
- tyre compound, cold/hot tyre pressures, and target temperatures if known
- fuel load and damage/tyre-wear multipliers
- input device, assists, and force-feedback anomalies

## File Locations

Assetto Corsa typically stores setups locally under:

```text
Documents/Assetto Corsa/setups/<car>/<track>/
```

This repository documentation stores reproducible setup notes separately under:

```text
docs/setups/assetto-corsa/<track>/<car>/<setup-name>.md
```

## Open Points

- Which Assetto Corsa version and Content Manager / CSP state are used as the reference?
- Which vehicles should be documented first?
- Which track/layout names should be canonical repository names?
- Are there telemetry or Motec data that may be used for temperature and pressure windows?
