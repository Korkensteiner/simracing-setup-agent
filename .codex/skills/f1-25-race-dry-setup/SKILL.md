---
name: f1-25-race-dry-setup
description: Build dry race setups for F1 25. Use when the user asks "F1 25 dry race setup", "league race setup", "career race setup", "stable dry setup", "tyre saving setup", "long run setup", or "dry race baseline" for any F1 25 track.
---

# F1 25 Race Dry Setup

## Overview

Create a dry F1 25 setup for repeatable race pace. Convert hotlap/meta values into a safer long-run baseline.

## Step 1: Load Context

Read only relevant files:

- `docs/simulations/f1-25/setup-parameters.md`
- `docs/notes/f1-25/setup-meta-analysis.md`
- `docs/notes/f1-25/setup-guide-essences.md`
- `docs/shared/setup-principles.md`
- `docs/tracks/f1-25/<track>.md`
- `docs/templates/f1-25-setup-template.md`

## Step 2: Build Baseline

Start from the dry track meta, then reduce risk: lower on-throttle diff if rear tyres overheat or exits snap, stabilize off-throttle for trail braking, soften extreme suspension/ARB values, avoid scraping with fuel, keep brake pressure high only if lockups are controlled, and validate tyre pressures over a stint.

## Step 3: Output

Use the F1 25 setup template and include a short stint test plan.

## Quality Check

- Session is dry race or long run.
- Fuel load, tyre age, traffic, and controller/wheel behavior are considered.
- Tyre wear and repeatability are prioritized over peak rotation.
- Risky hotlap carryovers are explicitly justified.
