# Assetto Corsa Competizione - Setup Reference

## Purpose

This document is the ACC-specific setup reference. It points to the shared physics document for general setup effects and keeps ACC-specific rules, source conflicts, tyre windows, electronics, brake pads, brake ducts, and workflow separate from original Assetto Corsa.

General physics: [../../shared/vehicle-setup-reference.md](../../shared/vehicle-setup-reference.md).

## Source Basis

| Source | Adopted Use | Limits |
| --- | --- | --- |
| [Driver61 ACC PDF](https://driver61.com/wp-content/uploads/2021/04/Driver61-Assetto-Corsa-Competizione-Setup-Guide-V1.pdf) | Compact symptom-to-setup diagnosis for ACC | Matrix is compact and sometimes ambiguous; use as diagnosis support. |
| [Coach Dave ACC Guide](https://coachdaveacademy.com/tutorials/the-ultimate-acc-car-setup-guide/) | ACC tyre windows, electronics, brake pads, brake ducts, differential preload, wheel rate, bump stops, dampers, aero | Detailed ACC-specific guide; numeric values are version-sensitive. |
| [Traxion ACC Basic Guide](https://traxion.gg/assetto-corsa-competizione-basic-setup-guide/) | Practical pressure-first setup workflow and baseline setup areas | Older pressure target differs from Coach Dave; keep as documented source conflict. |
| [Wikipedia - Racing setup](https://en.wikipedia.org/wiki/Racing_setup) | General setup trade-off principle | Not ACC-specific. |

## Core ACC Differences

- ACC focuses on GT classes rather than the broad vehicle range of original Assetto Corsa.
- GT3 differential power/coast behaviour is generally homologation-fixed; differential preload is the main exposed diff tuning option.
- Electronics are setup-critical: TC1, TC2 if available, ABS, and ECU map can change traction, tyre wear, braking confidence, and fuel use.
- Brake pad and brake duct choices are part of setup, not only strategy.
- Tyre pressure windows are version- and tyre-model-dependent; never apply a pressure target without source/version context.
- MoTeC is highly useful for dampers, suspension travel, brake temperatures, and tyre validation.

## ACC Tyres

| Topic | ACC Rule |
| --- | --- |
| Dry pressure | Coach Dave lists ACC V1.9/DHF dry target around 26.0-27.0 psi for GT3/GT4/TCX. Traxion's older guide lists 27.3-27.9 psi hot. Mark which source/version is used. |
| Wet pressure | Coach Dave lists wet target around 30.0-31.0 psi for GT3/GT4/TCX. Use only for ACC wet tyres. |
| Temperature | Coach Dave lists 80-90 C as optimal and 70-100 C as working range for ACC V1.9; under-window tyres risk graining, over-window tyres risk blistering. |
| Temperature spread | Coach Dave gives an outside-to-inside spread target below 9 C front and 5 C rear when evaluating camber. |
| Workflow | Judge hot pressures only after representative laps. Traxion suggests at least 3-4 competitive laps before pressure judgement. |

## ACC Electronics

| Setting | Purpose | Increase | Decrease | Side Effects |
| --- | --- | --- | --- | --- |
| TC1 | Wheel-slip threshold | More consistency, less wheelspin, less rear tyre abuse | More direct drive and potentially better exit if controlled | Too high can blunt acceleration; too low can overheat tyres |
| TC2 | Power-cut intensity after TC engagement | More intervention and stability | Less cut and more drive | Mismatch with TC1 can feel inconsistent |
| ABS | Lock prevention | Fewer lockups and less tyre damage | More direct brake feel and possible performance if controlled | Too high can extend braking; too low can lock tyres |
| ECU map | Power delivery and fuel behavior | More power depending car/map | Smoother or fuel-saving depending car/map | Can change traction, fuel use, and stint planning |

## ACC Brake Pads

| Pad | Use Case | Notes |
| --- | --- | --- |
| GT3 Pad 1 | Hotlap, qualifying, sprint races up to roughly 2 hours | Highest braking performance, shorter life. |
| GT3 Pad 2 | Longer dry races, endurance, many race conditions | Strong race choice with much longer life. |
| GT3 Pad 3 | Very wet/cold-focused use | Lower performance, long life, useful when temperatures are low. |
| GT3 Pad 4 | Practice / wear simulation | Not a normal racing choice. |
| GT4 Pad 1 | Very short performance use | Not a normal race pad. |
| GT4 Pad 2 | General GT4 race use | Best all-condition GT4 race pad in the evaluated source. |

## ACC Brake Ducts

Purpose: balance brake cooling, tyre heat transfer, drag, and braking confidence.

- More open ducts cool brakes and can help tyres if brake heat is excessive.
- More closed ducts reduce drag and can improve top speed if temperatures remain safe.
- Coach Dave lists front brakes around 600-650 C and rear brakes around 450 C as useful ACC targets.
- Brake duct changes should be checked with brake temperature, tyre temperature, straight-line speed, and weather.

## ACC Differential

ACC GT3 tuning focuses on preload.

| Preload Change | Entry / Brake Release | Mid-Corner | Exit | Side Effects |
| --- | --- | --- | --- | --- |
| More preload | More stability, less initial rotation | Tighter car | More locked initial drive | Can create understeer and reduce rotation |
| Less preload | More rotation, more agile brake release | Freer car | More linear initial drive | Can become nervous or unstable |

Do not document power/coast changes in ACC GT3 unless the specific car/setup screen exposes them.

## ACC Setup Workflow

1. Start from Safe, Aggressive, or a documented baseline.
2. Lock weather, track state, fuel load, tyres, and session type.
3. Drive enough laps to stabilize hot pressures and brake temperatures.
4. Correct tyre pressures and obvious temperature problems first.
5. Set brake pads, ducts, brake bias, ABS, TC, and ECU map for the target stint.
6. Tune aero and ride height for top speed, high-speed balance, and bottoming.
7. Tune wheel rate, ARB, bump stops, camber, toe, caster, and preload by corner phase.
8. Use dampers for transitions, braking/acceleration platform, kerbs, and bumps; prefer MoTeC support.
9. Validate over the target use: hotlap, sprint, endurance, wet, or controller-stable.

## ACC Diagnosis

| Problem | Probable Cause | Possible Setup Changes | Why It Helps | Possible Side Effects |
| --- | --- | --- | --- | --- |
| Understeer on entry | Brake bias too far forward, preload too high, front lacks response | Move bias rearward carefully, lower preload, adjust front toe/camber, soften front ARB | Frees rotation during brake release | Rear lockup, entry oversteer, tyre heat |
| Understeer at apex | Front aero/mechanical grip insufficient, rear too planted | More front splitter, softer front ARB, more rear ARB if traction allows, adjust camber | Gives front more relative grip | Rear instability, drag, tyre wear |
| Understeer on exit | TC intervention, preload too high, rear too stable relative to front | Lower TC if intervention is excessive, lower preload, adjust rear ARB/wheel rate | Frees car while applying throttle | Wheelspin, rear tyre overheat |
| Oversteer under braking | Bias too rearward, preload too low, rear aero/platform weak | Move bias forward, increase preload, add rear wing, calm rear damping | Stabilizes rear axle | Entry understeer, drag |
| Poor traction | Rear tyres out of window, TC too low/high, rear too stiff, preload wrong | Correct pressure/temp, increase TC for consistency, soften rear ARB/wheel rate, adjust preload | Lets rear tyres accept torque | Slower exits, understeer |
| High-speed instability | Rear wing too low, ride height/rake too aggressive, bottoming | Add rear wing, reduce front splitter, raise ride height, add platform support | More rear aero and floor stability | Lower top speed, high-speed understeer |
| Tyres overheat | Sliding, pressure wrong, brake ducts too closed, toe/camber extreme | Correct pressure, reduce sliding setup cause, open ducts, reduce toe, adjust camber | Reduces heat generation | More drag, less response |
| Car harsh over kerbs | Fast bump too stiff, bumpstop engages too soon, ride too low | Lower fast bump, increase bumpstop range, raise ride height, soften ARB/wheel rate | Allows suspension to absorb kerbs | Less platform precision |
| Too little top speed | Wing/splitter/ducts/toe too high, gearing if adjustable unsuitable | Reduce wing/splitter if stable, close ducts if temperatures allow, reduce toe | Reduces drag and scrub | Less grip, brake overheating |

## Knowledge Gaps

- Exact current ACC tyre targets must be refreshed against the active game version before creating meta setups.
- Exact damper and bumpstop tuning should ideally use MoTeC data.
- Car-specific setup ranges and default values must be recorded from the actual ACC setup screen or setup file.
- The evaluated sources do not provide diffuser stall maps or full aero maps.
