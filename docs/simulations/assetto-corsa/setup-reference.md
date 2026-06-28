# Assetto Corsa / ACC Setup Knowledge Base

## Purpose

This document applies the shared setup reference to Assetto Corsa and compares it with Assetto Corsa Competizione where the evaluated sources overlap. General physics and diagnosis live in [../../shared/vehicle-setup-reference.md](../../shared/vehicle-setup-reference.md). Dedicated ACC setup documentation lives in [../assetto-corsa-competizione/setup-reference.md](../assetto-corsa-competizione/setup-reference.md).

## Source Evaluation

| Source | Adopted Use | Limits |
| --- | --- | --- |
| [Steam Community - Assetto Corsa Setup Guide](https://steamcommunity.com/sharedfiles/filedetails/?id=260129087) | AC setup-option effects: pressure, splitter, rear wing, camber, toe, dampers, ARB, wheel rate, packers, travel range, brake bias, diff power/coast/preload | The guide says it copies AC setup-page text and that not every car has every option. Treat as broad AC menu explanation, not car-specific setup proof. |
| [Driver61 ACC PDF](https://driver61.com/wp-content/uploads/2021/04/Driver61-Assetto-Corsa-Competizione-Setup-Guide-V1.pdf) | Symptom-to-change cheat sheet, especially corner phase diagnosis and race-condition issues | Single-page matrix; some visual mapping is ambiguous. Use as diagnosis reinforcement, not a standalone explanation. |
| [Wikipedia - Racing setup](https://en.wikipedia.org/wiki/Racing_setup) | General setup definition and trade-off method | Not AC-specific. |
| [Coach Dave ACC Guide](https://coachdaveacademy.com/tutorials/the-ultimate-acc-car-setup-guide/) | ACC tyre windows, temperatures, brake pads, TC/ABS, brake bias, diff preload, wheel rate, bump stops, dampers, aero, brake ducts | ACC-specific, especially GT3/GT4. Do not apply ACC numeric values directly to AC cars. |
| [Traxion ACC Basic Guide](https://traxion.gg/assetto-corsa-competizione-basic-setup-guide/) | Practical setup process: baseline, constant conditions, pressure first, then TC/ABS/bias, aero/ride height, suspension/ARB | Older pressure target than Coach Dave; keep version context visible. |

## Assetto Corsa vs ACC

| Topic | Assetto Corsa | Assetto Corsa Competizione |
| --- | --- | --- |
| Vehicle scope | Many car types: road, GT, formula, prototypes, mods | GT-focused with homologated race cars |
| Setup ranges | Vehicle-specific; many cars expose different options | Structured ACC menu, but car/class/version still matters |
| Tyre targets | Must come from car/tyre data, telemetry, or validated test | Coach Dave lists ACC V1.9/DHF dry 26.0-27.0 psi and wet 30.0-31.0 psi; Traxion older guide uses 27.3-27.9 psi hot |
| Differential | Some AC cars expose power, coast, preload; some expose fewer options | GT3 power/coast locking generally fixed by homologation; preload is adjustable |
| Electronics | Depends on car and server/session | TC1, sometimes TC2, ABS, engine map are central setup tools |
| Brake pads | Car/mod dependent | ACC has pad types with sprint/endurance/wet/practice use cases |
| Telemetry | External tools/mods depending workflow | MoTeC export is explicitly supported and useful for dampers/suspension |

## Assetto Corsa Documentation Rules

- Always name car, track/layout, session type, weather, grip, temperature, tyre compound, fuel, assists, input device, and source.
- Never invent global AC value ranges. AC setup values are car-specific.
- If a setting is missing from a car setup screen, mark it `not available for this car`, not `0` or `default`.
- Separate source types:
  - `Source`: directly stated by a source.
  - `Derived`: combined from multiple sources and setup physics.
  - `Assumption`: plausible but not verified.
  - `Test Result`: confirmed in this repo through driving or telemetry.
- Do not transfer ACC tyre pressure windows to AC road/formula/mod cars unless the tyre model and source justify it.
- For ACC, always record game version/tyre generation because target pressure and meta setup behaviour can change after physics updates.

## ACC Tyres

| Area | Source-Derived Knowledge | Repo Rule |
| --- | --- | --- |
| Dry pressure | Coach Dave lists ACC V1.9/DHF target pressure around 26.0-27.0 psi for GT3/GT4/TCX. Traxion older beginner guide targets 27.3-27.9 psi hot. | Mark ACC pressure target with source date/version. Prefer current-game telemetry over older generic values. |
| Wet pressure | Coach Dave lists wet pressure around 30.0-31.0 psi for GT3/GT4/TCX. | Use only for ACC wet tyres, not AC. |
| Temperature | Coach Dave lists 80-90 C as optimal and 70-100 C as working range for ACC V1.9; under 70 C risks graining and above 100 C risks blistering. | Record hot tyre temp after representative laps and note inside/middle/outside spread. |
| Temperature spread | Coach Dave says outside-to-inside spread should stay below 9 C front and 5 C rear when adjusting camber. | Use as ACC diagnostic target unless a newer tyre model changes it. |
| Pressure workflow | Traxion emphasizes pressure first and judging hot pressure after 3-4 competitive laps. | All AC/ACC setup notes must include cold pressure, hot pressure, lap count, and track temperature where known. |

## ACC Electronics

| Setting | Purpose | Effects | Typical Use | Common Errors |
| --- | --- | --- | --- | --- |
| TC1 | Controls allowed wheel slip before power cut | Higher values reduce slip and tyre abuse; lower values allow more direct drive and potential lap time if controlled | Increase for consistency, worn tyres, wet, traction exits; reduce for hotlap if intervention costs time | Running too low and overheating tyres through wheelspin |
| TC2 | Controls intensity of power cut after TC1 engages | Higher cut can stabilize, but may blunt acceleration | Keep near TC1 as Coach Dave recommends plus/minus one as a starting rule | Setting TC1/TC2 far apart without car-specific reason |
| ABS | Prevents wheel lock and improves braking stability | Higher ABS reduces lockups and tyre damage; lower ABS can improve feel/performance only if controlled | Increase for lockups, wet, endurance; reduce carefully when braking is too assisted | Expecting ABS to automatically shorten braking distance |
| ECU/engine map | Controls power delivery/fuel depending car | Higher map can improve acceleration but may increase fuel use or wheelspin | Track/session dependent | Using aggressive map when traction/fuel is already a problem |

## ACC Brake Pads

| Pad | Source-Derived Use | Notes |
| --- | --- | --- |
| GT3 Pad 1 | Hotlap, qualifying, sprint races under roughly 2 hours | Best braking performance, shorter useful life. |
| GT3 Pad 2 | Endurance, dry races over roughly 3 hours, damp/wet in Coach Dave table | Good performance and much longer life. |
| GT3 Pad 3 | Very wet/cold-focused use | Moderate performance, very good life, works better in colder conditions. |
| GT3 Pad 4 | Extreme wear simulation/practice | Not recommended for racing except practice wear simulation. |
| GT4 Pad 1 | Very short life; hotlap/qualifying or wear simulation depending source table | Not for normal race conditions. |
| GT4 Pad 2 | General race pad | Best all-condition race choice in Coach Dave guide. |

## ACC Brake Ducts

Purpose: manage brake temperature, tyre carcass heat influence, drag, and aero balance.

Source-derived ACC targets:

- Coach Dave lists front brakes around 600-650 C and rear brakes around 450 C as optimal visual/temperature targets.
- Open ducts cool brakes faster but add drag.
- Closed ducts reduce drag but can overheat brakes and tyres.

Setup rule:

- High-speed tracks: close ducts as much as brake/tyre temperatures allow.
- Handling/braking-heavy tracks: open ducts enough to keep brakes green/within temperature.
- If tyres overheat because brake heat is excessive, open ducts before changing unrelated suspension.

## AC Setup Option Reference

This table is the Assetto Corsa-specific quick reference. Detailed physics are in the shared document.

| Option | Purpose | AC/ACC-Specific Note |
| --- | --- | --- |
| Tyre Pressure | Set tyre shape, temperature behaviour, precision, traction, top speed | Steam/AC: higher pressure improves precision/top speed but can reduce grip; lower pressure increases grip/traction but can reduce precision/top speed and raise temperature. ACC values are version-specific. |
| Front Splitter / Front Wing | Add front aero load | Steam/AC and Coach Dave agree: more front aero reduces medium/high-speed understeer and can make the car more oversteer-biased. |
| Rear Wing | Add rear aero stability | High agreement: more rear wing stabilizes medium/high-speed corners and improves confidence/traction at speed but costs top speed. |
| Camber | Improve loaded-corner contact patch | High agreement: more negative camber improves lateral grip/turn-in but reduces longitudinal braking/traction if excessive and increases inner tyre heat. |
| Toe | Tune response/stability | Steam and Coach Dave agree toe affects response, stability, heat, and drag. Always check sign convention in the sim. |
| Caster | Steering-axis angle, feedback, dynamic camber | Coach Dave covers ACC caster; AC availability depends on car. High caster can help until high-speed understeer appears. |
| Bump | Compression damping | Use for load application and platform response, not as a first-order fix for every balance issue. |
| Fast Bump | Kerb/bump compression damping | Steam/AC: higher fast bump limits compression but makes kerbs/bumps nervous; lower absorbs more but can bounce if too low. |
| Rebound | Extension damping | Controls recovery after load; too high can stop suspension extending, too low can make the car float/bounce. |
| Fast Rebound | Recovery after kerbs/bumps | Use for repeated bump/kerb recovery and aero-platform stability. |
| Front ARB | Front roll stiffness | More precision/stability and faster response; can cost front grip. |
| Rear ARB | Rear roll stiffness | More rotation/reactivity; can cost traction and rear grip. |
| Wheel Rate | Effective spring stiffness at wheel | ACC aero cars need enough rate to support platform; bumpy tracks need compliance. |
| Ride Height | Ground clearance, centre of gravity, floor/aero | Lower can reduce drag/raise downforce if not bottoming. Traxion example lowered Bentley ride heights on smooth Donington while preserving aero balance. |
| Bumpstop Rate | Stiffness at suspension travel limit | Softer gives smoother full-compression reaction; stiffer gives sharper support. |
| Bumpstop Range / Packers | Travel before bumpstop engagement | More range delays bumpstop; less range/packers engages sooner. Use with ride height and wheel rate. |
| Travel Range | Suspension travel before bumpstop | More travel improves compliance; less travel supports platform but can harshly limit movement. |
| Brake Bias | Front/rear brake force distribution | Front bias stabilizes but can understeer/lock fronts; rear bias rotates but can lock rears. |
| Brake Power | Overall braking force if available | More can shorten braking only if tyres/ABS can handle it; less can reduce lockups. |
| Diff Power | Locking under throttle | AC car-dependent; RWD can oversteer when too high, FWD can understeer. |
| Diff Coast | Locking while braking/coasting | More stable but less willing to turn; less agile but less stable. |
| Diff Preload | Initial diff locking threshold | More stable/traction-biased but can make car tight; less agile but nervous if abrupt. |
| Gear Ratios | Match acceleration/top speed | AC vehicle-specific. Check limiter at longest straight and traction at critical exits. |
| Final Drive | Shift all ratios shorter/longer | Recheck after aero changes because drag changes terminal speed. |
| Engine Limit | Power/reliability if available | Steam/AC notes higher engine limit gives more power/acceleration but less reliability; over-rev damage can still occur on downshifts. |

## Assetto Corsa / ACC Setup Workflow

1. Select a stable baseline: default safe/aggressive preset, known car setup, or previous repo setup.
2. Lock test conditions: same track state, weather, fuel, tyre set, assists, and lap count.
3. Drive enough laps to heat tyres and brakes; for ACC pressure checks use at least 3-4 competitive laps as a minimum.
4. Fix tyres first: hot pressures, temperatures, inside/middle/outside spread, obvious wear/overheat.
5. Set electronics/brake bias for stability and confidence.
6. Tune aero/ride height for track type: top speed vs high-speed grip, bottoming, kerbs, brake ducts.
7. Tune mechanical balance by corner phase: ARB, wheel rate, bump stops, diff, camber/toe.
8. Use dampers only with a clear transition/kerb/braking/acceleration symptom; use MoTeC if possible.
9. Validate over the target session length: one-lap pace for qualifying, repeatability and tyre life for race.
10. Log every change as `value -> value: reason; expected effect; observed side effect`.

## Problem Diagnosis for AC/ACC

| Problem | Probable Cause | Possible Setup Changes | Why It Helps | Possible Side Effects |
| --- | --- | --- | --- | --- |
| Understeer on entry | Brake bias too forward, front lacks response, diff coast/preload too locked | Move bias rearward, more front toe-out, more front negative camber, lower front pressure if hot data supports, lower coast/preload | Frees front and allows rotation during brake release | Rear lock, entry oversteer, tyre heat |
| Understeer at apex | Front roll/aero/contact patch insufficient, rear too planted | Soften front ARB, stiffen rear ARB carefully, add front splitter, reduce rear wing if safe, adjust camber | Gives front more relative grip or shifts balance forward | Rear instability, drag/top-speed loss |
| Understeer on exit | Power diff/preload too tight, TC too intrusive, front unloaded under throttle | Reduce power lock/preload, reduce TC only if intervention is excessive, adjust rear ARB/wheel rate for rotation | Frees car on throttle | Wheelspin, oversteer |
| Oversteer under braking | Rear unloading, brake bias too rearward, coast/preload too open | Move bias forward, increase coast/preload, add rear toe-in, calm rear damping | Stabilizes rear axle | Entry understeer, front lockups |
| Snap oversteer | Rear too stiff or too abrupt over bumps/kerbs; aero rear weak | Soften rear ARB/wheel rate, reduce rear bump/fast bump, add rear wing, increase rear toe-in, raise ride height if bottoming | Reduces sudden rear load spikes | Slower rotation, more drag |
| Poor traction | Rear pressure/temp wrong, rear too stiff, diff/TC wrong, bumpstop hit | Correct rear pressure, soften rear ARB/wheel rate, reduce power lock, increase TC, increase bumpstop range | Lets rear tyre stay in contact and accept torque | Understeer, slower response |
| High-speed instability | Rear wing too low, ride height/rake too aggressive, rear toe low, bottoming | Add rear wing, reduce front splitter, raise ride height, add rear toe-in, support platform | Adds rear stability and prevents aero/ground contact loss | Drag, understeer |
| Tyres overheat | Sliding, toe/camber extreme, pressure wrong, brake ducts closed | Reduce sliding setup cause, reduce toe, adjust camber, correct pressure, open ducts | Reduces heat generation | Less response, more drag |
| Auto springt ueber Curbs | Fast bump too stiff, ride too low, bumpstop engaged too early, ARB/spring too stiff | Lower fast bump, raise ride height, increase bumpstop range, soften ARB/spring | Lets suspension absorb kerb | Less precision, aero movement |
| Fahrzeug setzt auf | Ride too low, springs/bumpstops too soft, fuel load compresses car | Raise ride height, increase wheel rate, increase bumpstop support, adjust range | Restores travel/clearance | Higher CG, drag, less aero |
| Zu wenig Topspeed | Too much wing/splitter, ducts open, toe high, gearing short | Reduce wing/splitter if stable, close ducts if temps allow, reduce toe, lengthen gearing | Reduces drag/scrub/limiter time | Less grip, brake overheating, slower exits |

## Source Conflicts and Handling

### Tyre Pressure Targets

- Traxion targets 27.3-27.9 psi hot in its ACC beginner guide.
- Coach Dave targets 26.0-27.0 psi dry for ACC V1.9/DHF and 30.0-31.0 psi wet.
- Resolution: record source date/version. Use current ACC tyre generation and actual telemetry. Do not mix old and new pressure targets.

### Pressure and Temperature Direction

- Steam/AC says increasing pressure may lower tyre temperature and lowering pressure may raise it.
- Driver61 diagnosis includes both pressure reductions and increases depending on symptom region/temperature condition.
- Resolution: pressure changes affect carcass flex, contact patch, centre temperature, and sliding differently by tyre model. Use inside/middle/outside readings and stint trend instead of a universal rule.

### Differential Scope

- Steam/AC explains power, coast, and preload as separate adjustable parameters.
- Coach Dave explains ACC GT3 preload as the practical adjustable value because power/coast locking is homologation-fixed.
- Resolution: document differential options per car. Do not assume ACC preload-only logic applies to AC vehicles.

### Damping

- Steam/AC gives directional effects for bump, rebound, fast bump, and fast rebound.
- Coach Dave states dampers are difficult to understand properly without MoTeC.
- Resolution: use Steam effects as first principles, but mark damper changes as `Derived` unless supported by telemetry or clear driver symptom.

## Knowledge Gaps for AC/ACC

- Ackermann is not explained in the provided sources.
- Exact AC pressure targets are not provided by the listed AC Steam guide.
- Exact AC car setup ranges are not global and must be extracted per car.
- Diffuser stall maps, damper histograms, and aero maps are not provided by these sources.
- ACC meta claims about extreme camber/toe, rake, wing, and low TC/ABS are source-level statements; exact values require current car/track/version data.

