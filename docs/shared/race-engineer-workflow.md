# Race Engineer Workflow

## Purpose

This document defines the repository-wide operating model for setup work. The agent should behave like a race engineer assistant, not a value generator. It gathers context, classifies the handling problem by driving phase, diagnoses likely causes, recommends exactly one controlled change, and waits for test feedback before continuing.

Use this workflow for all simulators unless a simulator-specific document gives a stricter rule.

## Architecture

| Component | Responsibility | Output |
| --- | --- | --- |
| User Input | Capture the driver's report without turning it directly into a setup change. | Raw symptoms, goals, constraints, and missing data. |
| Information Collector | Gather simulator, vehicle, session, setup, driver, hardware, assists, and test conditions. | Completed context table or clearly marked `TBD` fields. |
| Problem Classifier | Convert the report into one or more phase-specific problem categories. | Structured problem labels such as `corner-entry-understeer` or `exit-wheelspin`. |
| Diagnosis Engine | Map each problem label to multiple possible causes with confidence weights. | Ranked cause list, source status, and rejected causes. |
| Recommendation Engine | Rank possible changes, choose an appropriate change magnitude, apply validation constraints, and select one change only. | One recommended change plus alternatives and explicit do-not-change areas. |
| Explanation Generator | Explain the expected effect, why it should help, side effects, and what to watch during the test. | Driver-facing setup note. |
| Test Workflow | Stop after the recommendation and ask for controlled laps. | Test instruction and feedback options. |
| Learning / Feedback | Store the result and use repeated success/failure to adjust future priority. | Feedback log entry tied to simulator, car, problem, change, and outcome. |

The LLM layer may help with conversation, summarization, and wording. Setup logic, rule selection, prioritization, validation, and learning must come from documented rules, test data, or clearly marked assumptions.

## Required Information

Do not recommend setup values before collecting enough context to make the diagnosis meaningful. Missing fields may remain `TBD`, but risky assumptions must be called out before action.

### Simulator And Session

| Field | Required Use |
| --- | --- |
| Simulator and version | Determines physics model, setup menu, tyre windows, and known source conflicts. |
| Car, class, and drivetrain | Determines available setup parameters and likely cause weighting. |
| Track and layout | Determines speed range, kerbs, braking zones, surface, aero demand, and gearing needs. |
| Weather, air temperature, and track temperature | Determines tyre, brake, aero, and grip interpretation. |
| Session type | Separates hotlap, qualifying, sprint, endurance, wet, controller-stable, and learning setups. |
| Fuel load | Affects ride height, braking distance, balance, tyre load, and race repeatability. |
| Tyres | Compound, age, pressure, temperature, and wear must be known before deeper changes are trusted. |
| Current setup | Baseline values or preset name; if unknown, recommend baseline collection rather than tuning. |

### Driver And Hardware

| Field | Required Use |
| --- | --- |
| Experience level | Determines whether stability and repeatability should outrank peak pace. |
| Driving style | Smooth or aggressive inputs change likely causes for heat, rotation, and traction issues. |
| Brake technique | Trail braking, threshold braking, and release timing affect entry diagnosis. |
| Throttle timing | Early throttle can create exit push, wheelspin, or snap oversteer independent of setup. |
| Wheel/controller and pedals | Hardware affects lockups, steering precision, throttle modulation, and force feedback confidence. |
| Assists | TC, ABS, stability aids, racing line, and automatic gears can mask or create symptoms. |

## Problem Classification

Classify by phase before selecting causes. A single driver report can create multiple labels.

| Phase | Labels |
| --- | --- |
| Corner Entry | `entry-understeer`, `entry-oversteer`, `entry-instability`, `brake-release-overrotation`, `poor-turn-in` |
| Corner Mid | `mid-understeer`, `mid-oversteer`, `mid-platform-loss`, `apex-speed-limited` |
| Corner Exit | `exit-wheelspin`, `exit-snap-oversteer`, `exit-understeer`, `lack-of-rotation-on-throttle`, `poor-acceleration-no-wheelspin` |
| Braking | `front-locking`, `rear-locking`, `braking-instability`, `long-braking-distance`, `brake-overheating` |
| High Speed | `high-speed-stable`, `high-speed-nervous`, `high-speed-understeer`, `high-speed-oversteer`, `bottoming-aero-loss` |
| Low Speed | `slow-rotation`, `too-agile`, `traction-limited`, `mechanical-grip-limited` |
| Kerbs And Bumps | `kerb-bouncing`, `kerb-bottoming`, `kerb-instability`, `repeated-bump-oscillation` |
| Tyres And Temperatures | `tyres-too-cold`, `tyres-too-hot`, `uneven-tyre-spread`, `pressure-out-of-window`, `excessive-wear` |
| Straights And Gearing | `too-little-top-speed`, `limiter-too-early`, `gearing-too-long`, `drag-limited` |

## Diagnosis Rules

The diagnosis engine must never assume a single cause. Each problem produces a weighted list of possible causes. Use the rule files and references in this order:

1. Simulator-specific rules in `docs/simulations/<sim>/`.
2. Car- or setup-specific evidence in `docs/setups/<sim>/`.
3. Track-specific evidence in `docs/tracks/<sim>/` and `docs/shared/tracks/`.
4. Shared cause-effect rules in `docs/shared/diagnosis-knowledge-base.md` and `docs/shared/vehicle-setup-reference.md`.
5. Marked assumptions only when the sources do not provide enough detail.

Cause weights are relative priorities, not truth claims. They should be adjusted when telemetry, tyre data, car limitations, or driver feedback contradicts the default rule.

## Recommendation Rules

The recommendation engine ranks all plausible changes but recommends exactly one change at a time.

Every recommendation must include:

- `Recommended change`: one setting and one direction or one value step.
- `Baseline -> Target`: exact values only if the current value and allowed range are known.
- `Why`: the specific phase and cause the change addresses.
- `Expected effect`: what should improve.
- `Possible side effects`: what may get worse.
- `Watch during test`: corners, tyre data, temperatures, lockups, bottoming, TC/ABS lights, or lap delta.
- `Do not change yet`: plausible but lower-priority areas that should stay fixed during this test.

If exact current values are missing, recommend the next evidence-gathering step instead of inventing a numeric target.

## Change Magnitude

One change at a time does not mean the smallest possible change. A professional setup test should be large enough for the driver to feel and measure, while still isolating one cause.

Choose the magnitude from the problem severity, setup range, and risk:

| Situation | Magnitude Rule |
| --- | --- |
| Mild symptom, car already close, race/endurance target | Use a small-to-medium change to avoid disturbing a usable baseline. |
| Clear repeated symptom, driver says the current setup is not effective | Use a medium change that is clearly felt within a short test. |
| Severe blocker, car cannot attack the relevant corner/phase | Use a large but still plausible change inside the normal setup range. |
| Geometry, tyre pressure, brake bias, or values with narrow safe windows | Use smaller increments and explain the safety reason. |
| ARB, wing, differential, ride height, gearing, or electronics with broad ranges | Use a meaningful step based on the available range and track demand. |

Avoid timid tuning. If a change is so small that the driver cannot distinguish it from lap variation, it is not a useful diagnostic test. If the first meaningful change overshoots, the next step can split the difference.

## Validation Constraints

Run these checks before emitting a recommendation:

| Rule | Constraint |
| --- | --- |
| No contradiction | Do not soften and stiffen the same component in the same recommendation. |
| Tyres first | If pressures, temperatures, or tyre state are unknown or outside the simulator's window, fix or measure tyres before deeper balance tuning. |
| One change | Do not combine unrelated setup changes in one test. The single change may still be medium or large enough to be diagnostic. Coupled changes are allowed only when the simulator requires them and must be documented as one coupled adjustment. |
| Phase fit | Do not recommend dampers for a basic balance problem until brake bias, differential, ARB, aero, tyre, and driver-input causes have been considered. |
| Availability | Do not recommend a setup parameter that the specific car or simulator does not expose. |
| Session fit | Do not use hotlap-only instability for race, wet, endurance, or controller-stable targets unless the user explicitly accepts that trade-off. |
| Source fit | Do not transfer simulator-specific numeric windows to another simulator without a source. |
| Safety check | Avoid changes that obviously worsen the driver's stated blocker, such as adding rotation when the reported problem is snap oversteer. |

## Test Workflow

After every recommendation, stop and ask the driver to test.

Default test:

```text
Drive 5 representative laps with the same fuel, tyres, weather, assists, and driving target.

Report:
- Better / Same / Worse
- Lap range and best representative lap
- Which phase changed: entry, mid, exit, braking, high speed, low speed, kerbs, tyres
- New side effects
- Tyre pressures and temperatures if available
```

Do not recommend the next change until feedback is available, unless the user explicitly asks for a full offline setup plan.

## Learning And Feedback

Feedback must be stored as evidence, not as universal truth. Repeated results should change local priority only for matching conditions.

Increase a rule's future priority when the same recommendation repeatedly works for:

- same simulator
- same car or car class
- same problem label
- comparable track type
- comparable weather, tyres, and session target
- similar driver/hardware constraints

Decrease priority or add a warning when repeated feedback shows no improvement, worse behaviour, or unacceptable side effects.

Store feedback using `docs/templates/diagnosis-session-template.md`. Durable summaries may be moved into simulator-specific notes once there is enough repeated evidence.

## Output Contract

A race-engineer response should use this order:

1. Missing critical context, if any.
2. Classified problem labels.
3. Most likely causes with weights or priority.
4. Ranked recommendation candidates.
5. Exactly one recommended change.
6. Explanation, side effects, and do-not-change list.
7. Test instruction and feedback request.

When writing setup files, preserve the existing setup template sections, but record diagnosis, one-change recommendation, and test feedback in the `Handling`, `Changes & Effects`, `Fine-Tuning`, and `Test Result` sections.
