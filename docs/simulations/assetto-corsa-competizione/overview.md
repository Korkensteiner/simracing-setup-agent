# Assetto Corsa Competizione - Simulation Overview

## Purpose

This file collects Assetto Corsa Competizione-specific setup context. ACC is documented separately from Assetto Corsa because it focuses on GT racing, exposes a more standardized setup menu, uses ACC-specific tyre/electronics/brake systems, and has version-dependent tyre pressure windows.

## Documentation Logic

- General setup physics live in [../../shared/vehicle-setup-reference.md](../../shared/vehicle-setup-reference.md).
- ACC-specific setup interpretation lives in [setup-reference.md](setup-reference.md).
- AC/ACC source comparison is also documented in [../assetto-corsa/setup-reference.md](../assetto-corsa/setup-reference.md).
- General circuit geometry belongs in [../../shared/tracks/](../../shared/tracks/).
- ACC track files should add simulator-specific kerb behaviour, tyre load, braking zones, pit strategy relevance, and race/stint considerations.

## Scope

ACC setup documents must always include:

- ACC game version and, if known, tyre model / physics update context
- vehicle class: GT3, GT4, TCX, or other ACC class
- exact car model and year where relevant
- track and layout
- session type: Hotlap, Qualifying, Sprint Race, Endurance Race, Wet Race, or Training
- track grip, weather, air temperature, track temperature, time of day
- tyre compound/state, cold pressures, hot pressures, and stint length
- fuel load and race duration target
- TC1, TC2 if available, ABS, ECU map, brake pads, and brake ducts
- input device and assists if relevant

## ACC-Specific Priorities

1. Bring tyres and brakes into the correct working windows before interpreting balance.
2. Set electronics and brake bias for repeatable braking and traction.
3. Tune aero and ride height for track type, bottoming risk, drag, and high-speed confidence.
4. Tune wheel rate, anti-roll bars, bump stops, and alignment by corner phase.
5. Treat dampers as fine tuning unless telemetry or a clear transition/kerb symptom exists.
6. Validate setups over the target session length, not only over one fast lap.

## File Locations

Repository setup notes live under:

```text
docs/setups/assetto-corsa-competizione/<track>/<car>/<setup-name>.md
```

Track notes live under:

```text
docs/tracks/assetto-corsa-competizione/<track>.md
```

## Open Points

- Which ACC version and tyre model should be treated as the active reference?
- Which car class should be documented first: GT3, GT4, or both?
- Which cars and tracks should receive first baseline setups?
- Will MoTeC data be available for damper, suspension travel, brake, and tyre validation?
