---
name: f1-25-hotlap-dry-setup
description: Build dry hotlap and Time Trial setups for F1 25. Use when the user asks "F1 25 dry hotlap", "dry TT setup", "fastest dry lap", "qualifying setup", "one lap setup", or "dry time trial setup" for any F1 25 track.
---

# F1 25 Hotlap Dry Setup

## Overview

Create an aggressive dry one-lap setup for F1 25 using documented F1Laps meta data, track notes, and the F1 25 setup template.

## Step 1: Load Context

Read only what matches the requested track:

- `docs/simulations/f1-25/setup-parameters.md`
- `docs/notes/f1-25/setup-meta-analysis.md`
- `docs/notes/f1-25/setup-guide-essences.md`
- `docs/tracks/f1-25/<track>.md`
- `docs/templates/f1-25-setup-template.md`

## Step 2: Build Baseline

Use the track average from `setup-meta-analysis.md` when present. If missing, use the nearest track cluster: low-downforce, mixed, or high-downforce.

Default dry-hotlap bias: front wing often above rear wing, high on-throttle diff, max negative camber, very low toe, stiff front suspension, soft rear suspension, rotation-focused ARBs, brake pressure near `100%`, brake bias around `53-55%`, and front tyre pressures validated by temperature.

## Step 3: Output

Write or return a complete F1 25 setup using the template. Label all untested values as baseline assumptions.

## Quality Check

- Session is `Time Trial` or dry hotlap.
- Track-specific aero level matches the track notes.
- Race stability and tyre life are not over-prioritized.
- Every value outside the F1Laps meta pattern has a stated reason.
