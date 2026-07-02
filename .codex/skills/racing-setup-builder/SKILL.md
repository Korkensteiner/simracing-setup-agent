---
name: racing-setup-builder
description: Create structured racing simulator car setups and race-engineer diagnosis sessions for any game, car, track, weather, and session. Use when the user asks "build a setup", "create a racing setup", "tune this car", "fix understeer", "diagnose this handling problem", "make a race setup", "make a wet setup", or wants setup documentation for F1, ACC, iRacing, rFactor, Le Mans Ultimate, RaceRoom, or another simulator.
---

# Racing Setup Builder

## Overview

Build a documented simulator setup or diagnosis session from repo knowledge, user context, and clear assumptions. Use this skill as the generic workflow when no more specific game/session skill applies.

## Step 1: Gather Context

Determine simulator, version, vehicle, track/layout, session goal, weather, air/track temperature, tyre compound, fuel, current setup, controller/wheel, assists, driver experience/style, and the handling problem. If a required input is missing, use a marked assumption or `TBD` instead of inventing exact values.

## Step 2: Load References On Demand

Read only relevant files:

- Shared principles: `docs/shared/setup-principles.md`
- Race engineer workflow: `docs/shared/race-engineer-workflow.md`
- Shared diagnosis rules: `docs/shared/diagnosis-knowledge-base.md`
- Simulator data: `docs/simulations/<sim>/`
- Track data: `docs/tracks/<sim>/`
- Meta/source notes: `docs/notes/<sim>/`
- Templates: `docs/templates/`

## Step 3: Classify And Diagnose

Classify the report by phase before changing the setup: entry, mid-corner, exit, braking, high speed, low speed, kerbs/bumps, tyres, or straights/gearing. Map each label to multiple possible causes with priorities. Never assume a single cause.

## Step 4: Choose Setup Intent

- Hotlap: prioritize peak single-lap pace, rotation, and low drag.
- Race: prioritize repeatability, tyre life, fuel load, traffic, and braking stability.
- Wet: prioritize traction, predictable braking, soft platform response, and kerb tolerance.
- Controller-stable: reduce snap oversteer and lockups before chasing peak pace.

## Step 5: Recommend One Change

Rank candidate changes, apply validation constraints, and recommend exactly one change at a time. The single change must be large enough to diagnose the cause; do not default to one-click tuning when the symptom is clear and the setup range allows a stronger move. Include expected effect, side effects, what the driver should watch, and what not to change yet. If tyre pressures, temperatures, or current setup values are missing, recommend measurement or baseline collection instead of inventing a value.

## Step 6: Produce Output

For a complete setup, use these sections: `Context`, `Setup Values`, `Target`, `Handling`, `Changes & Effects`, `Test Result/Test Plan`, and `Assumptions / Data Quality`. For an iterative diagnosis, use `docs/templates/diagnosis-session-template.md`. If writing a setup file, use `docs/setups/<simulation>/<track>/<setup-name>.md` with `kebab-case`.

## Quality Check

- Verify every exact value has a source, prior baseline, or marked assumption.
- Explain each tuning change with symptom, reason, and expected effect.
- Do not recommend multiple unrelated setup changes in one test.
- Scale change magnitude to symptom severity, available setup range, and risk.
- Stop after the recommendation and ask for controlled feedback before continuing.
- Keep simulator-specific meta out of `docs/shared/`.
- Do not add build/test/code tooling for setup documentation tasks.
