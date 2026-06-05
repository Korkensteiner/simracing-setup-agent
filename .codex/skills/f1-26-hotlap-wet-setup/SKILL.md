---
name: f1-26-hotlap-wet-setup
description: Build wet hotlap and Time Trial setups for F1 26. Use when the user asks "F1 26 wet hotlap", "wet TT setup", "fastest wet lap", "rain qualifying setup", "intermediate hotlap", or "wet time trial setup" for any F1 26 track.
---

# F1 26 Hotlap Wet Setup

## Overview

Create a fast wet one-lap setup for F1 26. Use F1 26 data first, then F1 25 wet logic as lower-confidence carryover.

## Step 1: Load Context

Read only relevant files:

- `docs/simulations/f1-26/setup-parameters.md`
- `docs/shared/setup-principles.md`
- `docs/notes/f1-26/setup-guide-essences.md`
- `docs/tracks/f1-26/README.md`
- reused `docs/tracks/f1-25/<track>.md` if applicable
- `docs/templates/f1-26-setup-template.md`

## Step 2: Build Baseline

Start from F1 26 dry hotlap logic if data exists. Add rain stability: more aero, more forgiving diff, softer suspension/ARBs, enough ride height, brake settings that avoid lockups, and tyre pressures guided by wet temperature behavior.

## Step 3: Output

Use the F1 26 template. Separate F1 26 data from F1 25-derived assumptions.

## Quality Check

- Session is F1 26 wet hotlap, not race.
- `Fahrzeug/Team` is documented.
- Wet traction and lockup prevention are explicit.
- Missing F1 26 wet data is clearly marked.
