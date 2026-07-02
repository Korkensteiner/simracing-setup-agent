# Shared Setup Principles

## Purpose

This file collects setup fundamentals that do not only apply to F1 25. It can be reused for other racing simulators as long as the simulation offers comparable setup options.

Sources:

- https://traxion.gg/f1-25-setup-guide/
- https://simracingsetup.com/ea-sports-f1/f1-25-how-to-create-the-perfect-car-setup/

## Working Method

A good setup comes from controlled testing, not random adjustment. Use a reproducible session, the same tyres, similar track conditions, and short stints. Record lap time, tyre temperatures, tyre age, and handling separately.

Basic rule: make only one relevant change at a time. If several values are changed at once, the effect can no longer be traced cleanly.

Repository workflow: use [race-engineer-workflow.md](race-engineer-workflow.md) for the full engineer-style loop: collect context, classify by driving phase, diagnose multiple possible causes, recommend one change, test, and store feedback. Use [diagnosis-knowledge-base.md](diagnosis-knowledge-base.md) for shared rule structure and starter priorities.

## Setup Order

1. Drive a baseline and note problems.
2. Bring brakes and differential roughly into a stable range.
3. Define aero balance for the track and top speed.
4. Check tyre pressures through temperatures and wear.
5. Tune suspension, anti-roll bars, and ride height for balance, kerbs, and stability.
6. Fine-tune geometry only carefully because small changes can strongly affect tyre wear and straight-line stability.
7. Drive a final stint and check whether the setup also works with tyre age.

## General Cause-Effect Relationships

More downforce improves cornering grip and stability, but costs top speed. More front aero helps against understeer, but can create oversteer. More rear aero stabilizes the car, but is costly especially on long straights.

A more locked on-throttle differential can improve drive, but makes the car more aggressive on corner exit. A more open off-throttle differential helps rotation on corner entry, but can become unstable.

Stiffer suspension makes the car more direct, but can cost grip over bumps and kerbs. Softer suspension is more forgiving, but can feel vague or promote bottoming.

Stiffer anti-roll bars improve direction changes, but can cost grip in long corners. More rear ARB can create rotation; too much leads to oversteer.

Low ride height lowers the centre of gravity and can improve aero, but only works as long as the car does not scrape or bottom out. More rake can increase rotation and front effect, but costs stability and drag.

## Symptom -> Possible Change

| Symptom | Possible Changes |
| --- | --- |
| Understeer on corner entry | Increase front aero, reduce rear aero, open off-throttle diff, make the front more direct |
| Oversteer on corner entry | Increase rear aero, lock off-throttle diff more, move brake bias forward, add rear stability |
| Wheelspin on corner exit | Open on-throttle diff, stabilize the rear, soften rear ARB, smoother throttle application |
| Too slow on straights | Lower aero, reduce toe, check ride height/clearance for scraping |
| Front lockups | Move brake bias rearward or reduce brake pressure |
| Rear lockups | Move brake bias forward |
| Tyres too cold | Lower pressure or increase mechanical grip/load |
| Tyres too hot | Increase pressure, reduce sliding, stabilize setup/driving style |

## Time Trial vs. Race

Time Trial setups prioritize one fast lap and can be unstable, harsh on tyres, or difficult to control. Race setups must work with fuel, tyre age, traffic, and changing grip. For races, therefore weight stability, tyre protection, and reproducible laps more highly than absolute peak rotation.
