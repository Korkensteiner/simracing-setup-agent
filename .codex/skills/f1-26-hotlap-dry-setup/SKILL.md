---
name: f1-26-hotlap-dry-setup
description: Build dry hotlap and Time Trial setups for F1 26. Use when the user asks "F1 26 dry hotlap", "dry TT setup", "fastest dry lap", "qualifying setup", "one lap setup", or "dry time trial setup" for any F1 26 track.
---

# F1 26 Hotlap Dry Setup

## Overview

Create an aggressive dry one-lap setup for F1 26. F1 26 uses the same setup template as F1 25, but cars and early meta values must be validated separately.

## Step 1: Load Context

Read only relevant files:

- `docs/simulations/f1-26/setup-parameters.md`
- `docs/notes/f1-26/setup-meta-analysis.md`
- `docs/notes/f1-26/setup-guide-essences.md`
- `docs/tracks/f1-26/README.md`
- reused `docs/tracks/f1-25/<track>.md` if the F1 26 index points there
- `docs/templates/f1-26-setup-template.md`

## Step 2: Build Baseline

Use F1 26 track data first. If missing, borrow the F1 25 track cluster as lower-confidence carryover. Early F1 26 tendencies: max negative camber, low toe, high brake pressure, brake bias around `55-56%`, stiff front suspension, less extreme rear suspension than F1 25, and slightly safer ride height.

## Step 3: Output

Use the F1 26 template. Mark each major value as F1 26 data, F1 25 carryover, or assumption.

## Quality Check

- Session is F1 26 dry hotlap or Time Trial.
- `Fahrzeug/Team` is documented.
- F1 25 carryovers are not presented as confirmed F1 26 meta.
- Madrid uses `docs/tracks/f1-26/madrid-madring.md` until better data exists.
