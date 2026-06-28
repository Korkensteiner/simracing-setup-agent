# Assetto Corsa - Sources

## Purpose

This file collects sources and evaluation status for Assetto Corsa.

## Source List

| Source | Topic | Status | Notes |
| --- | --- | --- | --- |
| https://steamcommunity.com/sharedfiles/filedetails/?id=260129087 | Assetto Corsa setup option effects from in-game setup-page text | adopted | Integrated into `docs/shared/vehicle-setup-reference.md` and `docs/simulations/assetto-corsa/setup-reference.md`; used as AC menu explanation, not telemetry proof. |
| https://driver61.com/wp-content/uploads/2021/04/Driver61-Assetto-Corsa-Competizione-Setup-Guide-V1.pdf | ACC symptom-to-setup cheat sheet | adopted | Integrated as diagnosis support; compact matrix, so ambiguous rows are treated as derived rather than hard rules. |
| https://en.wikipedia.org/wiki/Racing_setup | General racing setup definition, setup areas, trade-off method | adopted | Used only for simulator-independent principles in `docs/shared/vehicle-setup-reference.md`. |
| https://coachdaveacademy.com/tutorials/the-ultimate-acc-car-setup-guide/ | ACC tyres, electronics, brakes, differential preload, suspension, dampers, aero | adopted | Detailed ACC-specific setup reference; numeric pressure and temperature windows kept version-specific. |
| https://traxion.gg/assetto-corsa-competizione-basic-setup-guide/ | ACC setup workflow, pressure-first process, baseline setup areas | adopted | Integrated as practical workflow; pressure target differs from newer ACC guidance and is documented as a source conflict. |
| https://steamcommunity.com/sharedfiles/filedetails/?id=2231125504 | Beginner Setup Guide: Aero, Alignment, Dampers, Drivetrain, Gears, Suspension, Brakes, Tyres, Troubleshooting | adopted | Read on 2026-06-15. Steam marks the page as removed/incompatible; therefore used only as general fundamentals, not hard meta. |
| docs/shared/setup-principles.md | Cross-simulator setup fundamentals | adopted | Order and symptom logic adapted for Assetto Corsa. |

## Status Values

- `open`: source was collected but not evaluated yet.
- `checked`: content was read and roughly assessed.
- `adopted`: relevant points were transferred into suitable documents.
- `discarded`: source was unsuitable, outdated, or not robust.

## Source Quality

The Steam source is a community guide, not official physics documentation. It is useful for fundamentals and troubleshooting, but not sufficient for concrete value ranges, optimal tyre pressures, or car-specific setups.

The ACC sources are useful for GT-focused Assetto Corsa Competizione workflows, but their numeric pressure windows, tyre model assumptions, electronics, brake pads, and homologation constraints must not be blindly transferred to original Assetto Corsa cars or mods. Dedicated ACC source tracking lives in `docs/notes/assetto-corsa-competizione/sources.md`.
