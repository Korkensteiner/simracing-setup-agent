# Setup Agent

![Simracing Setup Agent logo](docs/assets/logo.png)

This repository collects knowledge and documentation for creating, understanding, and comparing racing setups for racing simulators.

It is not a software or coding project. The goal is to make setup work reproducible: which simulation is being driven, which track is relevant, which vehicle is used, which conditions applied, and why a setup was changed in a specific direction.

## Scope

Racing setups consist of many connected areas: tyre pressure, suspension, anti-roll bars, aero balance, differential, brake bias, ride height, dampers, and other parameters. This repository helps document those decisions so they can be reused later in a targeted way.

The documentation should not only collect values, but also explain which problem a setup solves. For example:

- more stability under braking
- better rotation on corner entry
- more traction on corner exit
- more stable behaviour over kerbs
- adaptation to high or low track temperatures

## Structure

All content lives in the `docs/` folder.

Current structure:

- `docs/assets/` - repository images and other documentation assets, including the project logo.
- `.agents/` - agent guides, for example the generic Setup Agent.
- `.codex/skills/` - repository-local Codex skills for repeatable setup workflows.
- `docs/simulations/` - information about individual simulators, physics models, tyre behaviour, and setup menus.
- `docs/tracks/` - simulator-specific track profiles, important corners, kerbs, braking points, and setup-relevant characteristics.
- `docs/setups/` - concrete setups by simulator, vehicle, track, and conditions.
- `docs/shared/` - general setup principles and reusable track profiles that apply across multiple simulators.
- `docs/notes/` - test notes, comparisons, open questions, and stint findings.
- `docs/templates/` - setup and track templates for repeatable documentation.

Documentation areas currently exist for `f1-25`, `f1-26`, `assetto-corsa`, and `assetto-corsa-competizione`.

Example setup file:

```text
docs/setups/assetto-corsa/red-bull-ring-gp/tatuus-fa01/dry-hotlap.md
docs/setups/assetto-corsa-competizione/monza/ferrari-296-gt3/dry-race-stable.md
```

## Documentation Principle

A good setup document always describes the context:

- simulator and version
- vehicle and class
- track and layout
- weather, track temperature, and grip level
- fuel load and tyre age
- setup goal, for example qualifying, race, endurance, or beginner stability

Changes should be described with effect and reason. Instead of only noting values, the document should make clear why a value was changed and how the car behaves afterwards.

General circuit information belongs in `docs/shared/tracks/` first. Simulator-specific track files should link to the shared profile and only add game-specific behaviour, setup focus, calendar context, or vehicle-class interpretation.

General vehicle setup physics belong in `docs/shared/vehicle-setup-reference.md`. Simulator-specific setup menus, value ranges, tyre windows, and source conflicts belong in `docs/simulations/<simulation>/`.

## Contributing

New documents should be clearly named and reproducibly structured. File names use `kebab-case`, for example `nuerburgring-gp.md` or `dry-baseline.md`.

If information is uncertain, mark it as an assumption. Setup values, lap times, and subjective handling feel should be documented separately so later comparisons are easier.
