# Assetto Corsa Competizione - Sources

## Purpose

This file collects ACC-specific sources and evaluation status.

## Source List

| Source | Topic | Status | Notes |
| --- | --- | --- | --- |
| https://driver61.com/wp-content/uploads/2021/04/Driver61-Assetto-Corsa-Competizione-Setup-Guide-V1.pdf | ACC symptom-to-setup cheat sheet | adopted | Used as compact diagnosis support in `docs/simulations/assetto-corsa-competizione/setup-reference.md`. |
| https://coachdaveacademy.com/tutorials/the-ultimate-acc-car-setup-guide/ | ACC tyres, electronics, brake pads, ducts, differential preload, suspension, dampers, aero | adopted | Primary ACC-specific source; numeric windows kept version-specific. |
| https://traxion.gg/assetto-corsa-competizione-basic-setup-guide/ | ACC setup workflow, pressure-first baseline, practical setup order | adopted | Used for workflow; pressure target differs from Coach Dave and is documented as a source conflict. |
| docs/shared/vehicle-setup-reference.md | Simulator-independent setup physics and diagnosis | adopted | General physics are reused rather than duplicated. |
| docs/simulations/assetto-corsa-competizione/setup-reference.md | ACC-specific setup synthesis | adopted | Main ACC setup knowledge document. |

## Status Values

- `open`: source was collected but not evaluated yet.
- `checked`: content was read and roughly assessed.
- `adopted`: relevant points were transferred into suitable documents.
- `discarded`: source was unsuitable, outdated, or not robust.

## Source Quality

ACC setup values and tyre windows are sensitive to game version, tyre model, car class, car year, weather, and track conditions. Numeric values from guides must be marked with source/version context and validated against current in-game data before becoming a concrete setup.
