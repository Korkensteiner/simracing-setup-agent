---
name: f1-26-race-dry-setup
description: Build dry race setups for F1 26. Use when the user asks "F1 26 dry race setup", "league race setup", "career race setup", "stable dry setup", "tyre saving setup", "long run setup", or "dry race baseline" for any F1 26 track.
---

# F1 26 Race Dry Setup

## Overview

Create a dry F1 26 setup for repeatable race pace. Use the F1 25 structure, but validate F1 26 car/team behavior separately.

## Step 1: Load Context

Read only relevant files:

- `docs/simulations/f1-26/setup-parameters.md`
- `docs/notes/f1-26/setup-meta-analysis.md`
- `docs/notes/f1-26/setup-guide-essences.md`
- `docs/shared/setup-principles.md`
- `docs/tracks/f1-26/README.md`
- reused `docs/tracks/f1-25/<track>.md` if applicable
- `docs/templates/f1-26-setup-template.md`

## Step 2: Build Baseline

Use F1 26 data first. If missing, start from F1 25 race logic with lower confidence. De-risk hotlap values: lower diff if traction or rear wear suffers, avoid extreme ARB/suspension values, keep ride height safe under fuel, tune brakes for consistency, and validate tyre pressures over a stint.

## Step 3: Output

Use the F1 26 template and include a dry-race validation checklist.

## Quality Check

- Session is F1 26 dry race or long run.
- `Fahrzeug/Team` is documented.
- Fuel load, tyre age, traffic, and controller/wheel behavior are considered.
- F1 25 carryovers are explicitly labeled.
