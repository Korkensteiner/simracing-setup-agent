---
name: f1-25-race-wet-setup
description: Build wet race setups for F1 25. Use when the user asks "F1 25 wet race setup", "rain race setup", "stable wet setup", "intermediate race setup", "full wet race", "wet long run", or "rain baseline" for any F1 25 track.
---

# F1 25 Race Wet Setup

## Overview

Create a stable wet F1 25 race setup. Prioritize traction, braking confidence, tyre temperature control, and predictable balance over single-lap rotation.

## Step 1: Load Context

Read only relevant files:

- `docs/simulations/f1-25/setup-parameters.md`
- `docs/shared/setup-principles.md`
- `docs/notes/f1-25/setup-guide-essences.md`
- `docs/tracks/f1-25/<track>.md`
- `docs/templates/f1-25-setup-template.md`

## Step 2: Build Baseline

Compared with dry race, usually add downforce, open on-throttle diff, stabilize off-throttle diff, soften suspension and ARBs, raise ride height, reduce brake pressure if lockups appear, and choose brake bias for rear stability. Validate tyre pressures over multiple wet laps.

## Step 3: Output

Use the F1 25 setup template and include wet-risk notes for kerbs, rear traction, lockups, and tyre temperature drift.

## Quality Check

- Session is wet race, not wet hotlap.
- Setup remains predictable with fuel and tyre age.
- Brake, diff, and suspension choices reduce wet race mistakes.
- Missing wet data is marked as assumption.
