---
name: racing-setup-builder
description: Create structured racing simulator car setups for any game, car, track, weather, and session. Use when the user asks "build a setup", "create a racing setup", "tune this car", "fix understeer", "make a race setup", "make a wet setup", or wants setup documentation for F1, ACC, iRacing, rFactor, Le Mans Ultimate, RaceRoom, or another simulator.
---

# Racing Setup Builder

## Overview

Build a documented simulator setup from repo knowledge, user context, and clear assumptions. Use this skill as the generic workflow when no more specific game/session skill applies.

## Step 1: Gather Context

Determine simulator, version, vehicle, track/layout, session goal, weather, tyre compound, fuel, controller/wheel, assists, and the handling problem. If a required input is missing, use a marked assumption or `TBD` instead of inventing exact values.

## Step 2: Load References On Demand

Read only relevant files:

- Shared principles: `docs/shared/setup-principles.md`
- Simulator data: `docs/simulations/<sim>/`
- Track data: `docs/tracks/<sim>/`
- Meta/source notes: `docs/notes/<sim>/`
- Templates: `docs/templates/`

## Step 3: Choose Setup Intent

- Hotlap: prioritize peak single-lap pace, rotation, and low drag.
- Race: prioritize repeatability, tyre life, fuel load, traffic, and braking stability.
- Wet: prioritize traction, predictable braking, soft platform response, and kerb tolerance.
- Controller-stable: reduce snap oversteer and lockups before chasing peak pace.

## Step 4: Produce Output

Use these sections: `Kontext`, `Setup-Werte`, `Ziel`, `Verhalten`, `Aenderungen & Wirkung`, `Testergebnis/Testplan`, and `Annahmen / Datenqualitaet`. If writing a file, use `docs/setups/<simulation>/<track>/<setup-name>.md` with `kebab-case`.

## Quality Check

- Verify every exact value has a source, prior baseline, or marked assumption.
- Explain each tuning change with symptom, reason, and expected effect.
- Keep simulator-specific meta out of `docs/shared/`.
- Do not add build/test/code tooling for setup documentation tasks.
