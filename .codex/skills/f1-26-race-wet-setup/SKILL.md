---
name: f1-26-race-wet-setup
description: Build wet race setups for F1 26. Use when the user asks "F1 26 wet race setup", "rain race setup", "stable wet setup", "intermediate race setup", "full wet race", "wet long run", or "rain baseline" for any F1 26 track.
---

# F1 26 Race Wet Setup

## Overview

Create a stable wet F1 26 race setup. Prioritize traction, braking safety, tyre temperature control, kerb tolerance, and predictable balance with fuel.

## Step 1: Load Context

Read only relevant files:

- `docs/simulations/f1-26/setup-parameters.md`
- `docs/shared/setup-principles.md`
- `docs/notes/f1-26/setup-guide-essences.md`
- `docs/tracks/f1-26/README.md`
- reused `docs/tracks/f1-25/<track>.md` if applicable
- `docs/templates/f1-26-setup-template.md`

## Step 2: Build Baseline

Start from F1 26 dry-race logic if available, then add wet stability. Compared with dry: more aero, more open on-throttle diff, calmer off-throttle behavior, softer suspension/ARBs, higher ride height, less aggressive brakes if lockups appear, and tyre pressures validated over several wet laps.

## Step 3: Output

Use the F1 26 template. Mark missing F1 26 wet data and separate it from F1 25-derived assumptions.

## Quality Check

- Session is F1 26 wet race, not wet hotlap.
- `Fahrzeug/Team` is documented.
- Setup remains predictable with fuel and tyre age.
- Wet-risk notes cover traction, lockups, kerbs, and tyre temperatures.
