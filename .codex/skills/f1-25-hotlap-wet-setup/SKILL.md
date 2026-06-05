---
name: f1-25-hotlap-wet-setup
description: Build wet hotlap and Time Trial setups for F1 25. Use when the user asks "F1 25 wet hotlap", "wet TT setup", "fastest wet lap", "rain qualifying setup", "intermediate hotlap", or "wet time trial setup" for any F1 25 track.
---

# F1 25 Hotlap Wet Setup

## Overview

Create a fast wet one-lap setup for F1 25. Use dry-track knowledge as a starting point, then add rain stability and traction.

## Step 1: Load Context

Read only relevant files:

- `docs/simulations/f1-25/setup-parameters.md`
- `docs/shared/setup-principles.md`
- `docs/notes/f1-25/setup-guide-essences.md`
- `docs/tracks/f1-25/<track>.md`
- `docs/templates/f1-25-setup-template.md`

## Step 2: Build Baseline

Start from the dry hotlap concept for the same track. Increase aero if confidence or traction is weak, open on-throttle diff versus dry, calm off-throttle if entry is nervous, soften suspension and ARBs, raise ride height if kerbs or bottoming are unstable, and reduce brake aggression if lockups appear.

## Step 3: Output

Use the F1 25 setup template. Mark wet-specific values and any missing wet data clearly.

## Quality Check

- Session is wet/intermediate hotlap, not race.
- Setup favors confidence and traction enough to attack one lap.
- Brake and diff choices reduce wet lockups and wheelspin.
- Tyre pressure notes reference wet temperature behavior, not dry meta only.
