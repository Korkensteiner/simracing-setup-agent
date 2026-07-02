# Diagnosis Knowledge Base

## Purpose

This file is the shared, data-driven rule base for race-engineer-style setup diagnosis. It provides reusable rules for simulators that expose comparable setup options. Simulator-specific documents may override priorities, parameter names, value ranges, tyre windows, or availability.

Rules are intentionally probabilistic. A problem should map to multiple possible causes, then validation constraints decide which change is safe to recommend first.

## Rule Schema

Use this structure when adding or moving rules:

```text
Rule ID:
Problem:
Conditions:
Possible Causes:
Priority:
Recommended Change:
Expected Effect:
Side Effects:
Validation:
Do Not Change Yet:
Feedback Keys:
Source Status:
```

Field meanings:

| Field | Meaning |
| --- | --- |
| Rule ID | Stable kebab-case identifier. |
| Problem | One or more labels from `race-engineer-workflow.md`. |
| Conditions | Simulator, car class, drivetrain, weather, session, tyre state, track type, or data requirements. |
| Possible Causes | Weighted list. Percentages are starting weights, not proof. |
| Priority | 0-100 starting priority after validation. |
| Recommended Change | One preferred first change when conditions match. |
| Expected Effect | Driver-facing effect to look for. |
| Side Effects | Likely trade-offs. |
| Validation | Checks that must pass before recommendation. |
| Do Not Change Yet | Lower-priority or high-risk areas to leave fixed. |
| Feedback Keys | What the driver should report after testing. |
| Source Status | `Shared`, `Simulator-specific`, `Derived`, `Assumption`, or `Test Result`. |

## Shared Rules

### entry-understeer-brake-bias-first

| Field | Value |
| --- | --- |
| Problem | `entry-understeer`, `poor-turn-in` |
| Conditions | Current brake bias is known; understeer appears during braking, trail braking, or brake release; rear is stable enough to accept slightly more rotation. |
| Possible Causes | Brake bias too far forward `35%`; front ARB/spring too stiff `20%`; diff coast/preload too locked `20%`; front tyre pressure/temperature issue `15%`; front aero/contact patch issue `10%`. |
| Priority | 85 when tyre data is credible; 55 when tyre data is unknown. |
| Recommended Change | Move brake bias rearward by a calibrated step. Use a small step for mild push or narrow brake windows; use a medium step when entry understeer is clear and repeatable. |
| Expected Effect | More rotation during braking and brake release; easier nose placement on entry. |
| Side Effects | More rear instability or rear locking if moved too far. |
| Validation | Do not use if rear locking, brake instability, or entry oversteer is already the main issue. Check tyres first if pressures or temperatures are outside the known window. |
| Do Not Change Yet | Springs, dampers, toe, ride height. |
| Feedback Keys | Entry rotation, lockups, brake distance, rear movement at release, tyre temperature change. |
| Source Status | Shared / Derived from shared brake and diagnosis references. |

### entry-understeer-diff-coast-or-preload

| Field | Value |
| --- | --- |
| Problem | `entry-understeer`, `poor-turn-in`, `slow-rotation` |
| Conditions | Vehicle exposes coast differential or preload; problem appears after initial braking while coasting or releasing brake. |
| Possible Causes | Coast/preload too locked `35%`; brake bias too forward `25%`; front mechanical grip lacking `20%`; front tyre issue `10%`; driver releases brake too abruptly `10%`. |
| Priority | 75 if diff setting is available; 40 if simulator hides diff coast/power. |
| Recommended Change | Reduce coast locking or preload by a calibrated step that is large enough to change entry rotation without creating obvious lift-off oversteer. |
| Expected Effect | Freer rotation into the apex and less push while off throttle. |
| Side Effects | More lift-off oversteer, brake-release instability, or rear tyre heat. |
| Validation | Do not use for ACC GT3 power/coast unless the setup screen exposes it; use preload only where that is the available diff tool. |
| Do Not Change Yet | Rear wing, rear toe, damper rebound. |
| Feedback Keys | Entry rotation, lift-off stability, rear slides, confidence on trail braking. |
| Source Status | Shared with simulator-specific availability checks. |

### mid-understeer-front-roll-balance

| Field | Value |
| --- | --- |
| Problem | `mid-understeer`, `apex-speed-limited` |
| Conditions | Problem is steady-state near apex, not caused by braking, throttle, or cold/overheated tyres. |
| Possible Causes | Front roll stiffness too high `30%`; rear too soft/planted `20%`; front aero/contact patch lacking `20%`; tyre pressure/temperature issue `20%`; excessive steering/sliding `10%`. |
| Priority | 80 when tyres are in range; 45 when tyre state is unknown. |
| Recommended Change | Soften front ARB by a meaningful step. If the ARB range is broad and mid-corner push is severe, use more than one click/value step rather than a token change. |
| Expected Effect | More front mechanical grip and less scrub at apex. |
| Side Effects | Slower response, more body roll, possible high-speed platform loss. |
| Validation | Do not use if the car is already lazy in direction changes because of excessive softness or if bottoming is present. |
| Do Not Change Yet | Dampers, toe, major aero balance. |
| Feedback Keys | Apex minimum speed, steering angle, front tyre temperature, response in fast changes. |
| Source Status | Shared / Derived. |

### exit-wheelspin-power-diff

| Field | Value |
| --- | --- |
| Problem | `exit-wheelspin`, `exit-snap-oversteer`, `traction-limited` |
| Conditions | Driven wheels spin during throttle application; tyre pressure/temperature and throttle input are credible; vehicle exposes power differential or preload. |
| Possible Causes | Power diff too locked/aggressive `35%`; rear ARB/spring too stiff `20%`; rear pressure/temperature wrong `20%`; TC too low or inconsistent `15%`; gearing too short `10%`. |
| Priority | 80 if diff is available; 65 if electronics are the primary exposed tool. |
| Recommended Change | Reduce power locking by a calibrated step, or reduce preload if preload is the relevant exposed diff tool. Make the change large enough to clearly alter exit traction behaviour. |
| Expected Effect | Smoother torque delivery and less combined-wheel snap on exit. |
| Side Effects | More inside-wheel spin, softer acceleration, less direct drive. |
| Validation | If tyres are clearly outside their window, correct pressures first. If the simulator uses TC as the main traction tool, rank TC before mechanical changes. |
| Do Not Change Yet | Rear dampers, toe, ride height unless kerbs/bottoming are the trigger. |
| Feedback Keys | Wheelspin timing, TC lights, exit yaw, throttle percentage, rear tyre heat. |
| Source Status | Shared with simulator-specific drivetrain checks. |

### braking-front-locking-bias

| Field | Value |
| --- | --- |
| Problem | `front-locking`, `long-braking-distance` |
| Conditions | Front tyres lock before the rear under representative braking; brake temperatures and tyre state are not obviously invalid. |
| Possible Causes | Brake bias too far forward `45%`; brake pressure too high `20%`; front tyre pressure/temperature issue `20%`; ABS too low `10%`; bump/track surface issue `5%`. |
| Priority | 90 if brake bias is adjustable. |
| Recommended Change | Move brake bias rearward by a calibrated step, respecting the simulator's brake-bias sensitivity and rear-lock risk. |
| Expected Effect | Less front locking and better use of rear braking force. |
| Side Effects | Rear instability or rear locking if moved too far. |
| Validation | Do not move rearward if rear lockups or brake-entry oversteer are already present. |
| Do Not Change Yet | Springs, ARBs, dampers, aero. |
| Feedback Keys | Lockup axle, braking distance, stability, ABS activity, front tyre surface temperature. |
| Source Status | Shared. |

### braking-rear-locking-bias

| Field | Value |
| --- | --- |
| Problem | `rear-locking`, `braking-instability` |
| Conditions | Rear locks or rotates first under braking. |
| Possible Causes | Brake bias too rearward `45%`; coast/preload too open `20%`; rear toe/stability too low `15%`; rear damping too aggressive `10%`; tyre pressure/temperature issue `10%`. |
| Priority | 90 if brake bias is adjustable. |
| Recommended Change | Move brake bias forward by a calibrated step, respecting the simulator's brake-bias sensitivity and front-lock risk. |
| Expected Effect | More rear stability during braking and less rear lock. |
| Side Effects | More entry understeer or front locking. |
| Validation | Do not use if front locking is already the primary blocker. |
| Do Not Change Yet | Rear toe, dampers, springs unless bias change fails. |
| Feedback Keys | Rear lockups, yaw under braking, entry push, front lockups. |
| Source Status | Shared. |

### high-speed-instability-rear-aero

| Field | Value |
| --- | --- |
| Problem | `high-speed-nervous`, `high-speed-oversteer` |
| Conditions | Instability happens in medium/high-speed corners or braking zones where aero is active; not primarily a kerb strike or bottoming event. |
| Possible Causes | Rear aero too low `35%`; ride-height/rake platform unstable `25%`; rear toe/stability too low `15%`; rear damping too free/aggressive `15%`; tyre pressure/temperature issue `10%`. |
| Priority | 80 if top-speed loss is acceptable; 60 on very long-straight tracks. |
| Recommended Change | Add rear wing by a meaningful step. If no rear-wing adjustment exists, reduce front aero by a meaningful step. For severe high-speed instability, do not hide behind a one-click change unless the aero range is very narrow. |
| Expected Effect | More rear support and confidence at speed. |
| Side Effects | More drag, more high-speed understeer, lower terminal speed. |
| Validation | Check bottoming first if the report mentions scraping, sparks, compression loss, or kerb hits. |
| Do Not Change Yet | Springs/dampers until aero and ride platform are understood. |
| Feedback Keys | High-speed confidence, top speed, understeer increase, bottoming signs, tyre heat. |
| Source Status | Shared / Derived. |

### kerb-bouncing-fast-bump

| Field | Value |
| --- | --- |
| Problem | `kerb-bouncing`, `kerb-instability`, `repeated-bump-oscillation` |
| Conditions | Symptom occurs when striking kerbs, bumps, or surface edges; smooth-track balance is otherwise acceptable. |
| Possible Causes | Fast bump too stiff `30%`; ride height too low or bottoming `25%`; bumpstop engages too early/harshly `20%`; spring/ARB too stiff `15%`; fast rebound recovery issue `10%`. |
| Priority | 85 when the trigger is clearly impact-related. |
| Recommended Change | Reduce fast bump by a meaningful step on the affected axle if available. Kerb problems need a visible compliance change, not a barely detectable click. |
| Expected Effect | Better kerb absorption and more tyre contact after impact. |
| Side Effects | Less platform precision and possible extra movement after kerbs. |
| Validation | If bottoming is present, raise ride height or adjust travel before damper tuning. |
| Do Not Change Yet | General aero, brake bias, toe. |
| Feedback Keys | Kerb strike stability, bounce count, steering correction, bottoming, next-corner traction. |
| Source Status | Shared / Derived. |

### pressure-out-of-window-before-balance

| Field | Value |
| --- | --- |
| Problem | `pressure-out-of-window`, `tyres-too-cold`, `tyres-too-hot`, `uneven-tyre-spread` |
| Conditions | Simulator-specific tyre window is known and measured hot pressure/temperature is outside it, or tyre data is unknown for a tyre-sensitive complaint. |
| Possible Causes | Pressure incorrect `35%`; sliding from balance or driving `25%`; brake duct/heat transfer issue `15%`; camber/toe issue `15%`; weather/stint mismatch `10%`. |
| Priority | 95 before deeper balance changes. |
| Recommended Change | Correct hot pressure toward the simulator-specific target, or run a measurement stint if target/current values are missing. |
| Expected Effect | Makes later balance diagnosis trustworthy and may solve grip/temperature symptoms directly. |
| Side Effects | Pressure correction can change response, traction, and top speed. |
| Validation | Never apply ACC pressure windows to other simulators without source support. Use inside/middle/outside temperatures to interpret pressure direction. |
| Do Not Change Yet | ARBs, springs, dampers, aero balance unless the tyre issue is caused by obvious sliding from instability. |
| Feedback Keys | Hot pressure, inside/middle/outside temperatures, lap count, track temperature, grip trend. |
| Source Status | Shared principle with simulator-specific numeric targets. |

## Priority Adjustment From Feedback

Use these adjustments only for matching simulator, car/class, problem label, and comparable conditions:

| Feedback | Priority Adjustment |
| --- | --- |
| Better, no major side effect | Increase the rule priority by `+5` for matching future cases. |
| Better, but unacceptable side effect | Keep priority, add side-effect warning, and rank the safer alternative higher for similar drivers. |
| Same | Decrease priority by `-5`; next diagnosis should test the next distinct cause. |
| Worse | Decrease priority by `-10`; mark the rule risky for the matching condition. |
| Data invalid | Do not adjust priority; repeat test with valid conditions. |

Do not rewrite shared priorities from one isolated result. Move repeated evidence into simulator-specific notes or setup files with context.
