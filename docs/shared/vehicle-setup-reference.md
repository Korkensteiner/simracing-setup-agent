# Vehicle Setup Reference

## Purpose

This document is the simulator-independent setup knowledge base. It describes vehicle balance, tyres, alignment, suspension, dampers, differential, brakes, aero, gearing, and setup diagnosis in a way that can be reused by Assetto Corsa, Assetto Corsa Competizione, F1 games, iRacing, RaceRoom, rFactor, Le Mans Ultimate, and other simulators.

Simulation-specific value ranges, menu names, tyre windows, available parameters, homologation limits, and car-specific exceptions must stay in the relevant `docs/simulations/<sim>/` and `docs/setups/<sim>/` files.

For the engineer-style diagnosis loop, use [race-engineer-workflow.md](race-engineer-workflow.md). For data-driven shared diagnosis rules and starting priorities, use [diagnosis-knowledge-base.md](diagnosis-knowledge-base.md).

## Source Basis

| Source | Scope Used Here | Quality Notes |
| --- | --- | --- |
| [Steam Community - Assetto Corsa Setup Guide](https://steamcommunity.com/sharedfiles/filedetails/?id=260129087) | AC setup-menu effects for tyres, aero, camber, toe, dampers, suspension, brakes, differential | The guide states that its content was taken from the in-game Assetto Corsa setup page. Treat as AC menu explanation, not telemetry validation. |
| [Driver61 - Assetto Corsa Competizione Setup Guide PDF](https://driver61.com/wp-content/uploads/2021/04/Driver61-Assetto-Corsa-Competizione-Setup-Guide-V1.pdf) | Diagnosis cheat sheet for corner entry, mid-corner, exit, straight-line, braking, tyres, aero, mechanical grip | Very compact one-page matrix; useful for symptom-to-change mapping, but not a full physics explanation. Some rows are visually compressed, so ambiguous entries must be marked as derived. |
| [Wikipedia - Racing setup](https://en.wikipedia.org/wiki/Racing_setup) | General definition, adjustable setup areas, one-change-at-a-time and trade-off principle | High-level motorsport overview; useful for general principles, not sim-specific values. |
| [Coach Dave Academy - Ultimate ACC Setup Guide](https://coachdaveacademy.com/tutorials/the-ultimate-acc-car-setup-guide/) | ACC tyre windows, toe/camber/caster, TC/ABS, brake pads, brake bias, diff preload, wheel rate, bump stops, dampers, aero, brake ducts | Detailed ACC-oriented source. Some numeric windows are version- and tyre-generation-specific. |
| [Traxion - ACC Basic Setup Guide](https://traxion.gg/assetto-corsa-competizione-basic-setup-guide/) | Practical setup workflow, tyre pressure priority, one-change testing, aero/ride-height example, suspension driveability example | Practical beginner workflow. Numeric pressure target differs from newer ACC guidance, likely due older game/tyre version. |

## Agreement Level

- High agreement: make controlled tests, use consistent track/weather/fuel, change one relevant area at a time, and evaluate hot tyres after several laps.
- High agreement: setup changes are trade-offs. A change that improves one phase of the corner often costs grip, stability, tyre life, top speed, or confidence somewhere else.
- High agreement: tyre pressure and tyre temperature are foundational. If tyres are outside their working window, other setup changes are difficult to judge.
- High agreement: front/rear balance must be diagnosed by corner phase: entry, mid-corner, exit, braking, acceleration, and high-speed sections.
- High agreement: lower ride height can improve centre of gravity and aero efficiency, but bottoming over bumps/kerbs destroys grip and consistency.
- Difference: Assetto Corsa can expose diff power, coast, and preload depending on car; ACC GT3 rules generally fix power/coast behaviour and expose preload as the main adjustable differential parameter.
- Difference: older ACC tyre-pressure advice targets hotter pressures around 27.3-27.9 psi, while newer ACC V1.9/DHF guidance targets 26.0-27.0 psi dry and 30.0-31.0 psi wet. Treat ACC pressure targets as version-specific.
- Difference: Steam/AC says higher tyre pressure may lower tyre temperature, while some diagnosis matrices suggest increasing pressure for overheating. Treat pressure/temperature interaction as tyre-model- and condition-dependent; validate with inside/middle/outside temperatures and lap behaviour.

## Fundamentals

### Vehicle Balance

Vehicle balance is the distribution of grip and stability between the front and rear axles through a corner. A balanced car accepts steering input, rotates at the intended rate, and can apply throttle without sudden loss of grip.

Balance is not one static property. Always diagnose by phase:

- Entry: braking, trail braking, steering initiation, brake release.
- Mid-corner: steady lateral load near apex.
- Exit: throttle application and steering unwind.
- Low speed: dominated by mechanical grip, differential, tyre temperature, brake balance, and traction.
- High speed: increasingly dominated by aero platform, ride height, rake, wing/splitter balance, suspension control, and confidence.

Understeer means the front axle lacks relative grip or response. Oversteer means the rear axle lacks relative grip or stability. Both can be useful in small amounts, but excessive understeer costs rotation and apex speed, while excessive oversteer costs confidence, tyre life, and throttle application.

### Grip

Grip comes from tyre load, tyre compound, contact patch behaviour, temperature, pressure, surface condition, aero load, and driver input. Grip is finite: braking, cornering, and accelerating all draw from the same tyre capacity.

More load usually increases grip, but not perfectly linearly. Too much load transfer can overload one tyre while the unloaded tyre contributes too little. Setup work often tries to control how quickly load moves and how evenly the tyres are used.

### Load Transfer

Load transfer happens under braking, acceleration, steering, bumps, and elevation changes.

- Braking transfers load forward. This can improve front bite, but unloads the rear and can cause rear instability.
- Acceleration transfers load rearward. This can improve rear traction in RWD cars, but can reduce front authority and produce power understeer.
- Cornering transfers load to the outside tyres. Roll stiffness, spring rate, damping, anti-roll bars, ride height, and centre of gravity affect how quickly and how much load transfer is handled by each axle.

Setup changes do not remove load transfer; they shape the timing, distribution, and platform behaviour.

### Tyres

Tyres are the final connection to the track. Pressure, temperature, camber, toe, slip angle, surface condition, and wear determine how much grip the car can use. Tyre data must be read after representative laps, not only at pit exit.

Inside/middle/outside temperatures are diagnostic:

- Hot inside edge: often too much negative camber, too much toe, or excessive sliding/load on the inside shoulder.
- Hot outside edge: often too little negative camber, excessive roll, or front/rear sliding.
- Hot middle: often too much pressure.
- Cold middle or vague response: often pressure too low or tyre not in the window.

These are diagnostic tendencies, not absolute rules. Validate with pressure, track temperature, tyre model, and stint length.

### Temperature

Tyre and brake temperatures must be inside their working windows before setup conclusions are trusted. Cold tyres can grain, slide, and underperform. Overheated tyres can blister, lose structural grip, and degrade quickly.

Temperature is affected by:

- pressure
- camber
- toe
- brake ducts and brake heat transfer
- sliding and wheelspin
- aero load
- driving style
- ambient and track temperature
- stint length and fuel load

### Vehicle Dynamics

The same setup change can feel different depending on drivetrain, weight distribution, aero dependency, tyre model, and suspension geometry.

Examples:

- More rear anti-roll bar often helps rotation, but on some cars it can only make traction worse.
- More negative camber can improve lateral grip, but can reduce braking/drive grip and overheat the inner shoulder.
- More rear wing stabilizes high speed, but costs drag and may increase understeer.
- A stiffer setup can sharpen response on smooth tracks, but can lose grip over bumps, kerbs, and old surfaces.

## Tyres

### Pressure

Purpose: pressure changes the tyre shape, contact patch behaviour, carcass stiffness, heat generation, rolling resistance, steering precision, and top speed.

Physical background: higher pressure supports the tyre more firmly and reduces deformation. Lower pressure allows more deformation and can increase the contact patch under some conditions, but also increases flex and heat.

Effects:

| Change | Low-Speed Corners | High-Speed Corners | Braking | Acceleration | Tyres | Advantages | Disadvantages | Typical Use | Common Mistakes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Increase pressure | Sharper response, less carcass delay; may reduce mechanical grip if contact patch becomes too small | More precise platform; may reduce total grip if over target | More stable feel but can lock or slide sooner if grip falls | Less squirm, less traction if contact patch is compromised | Often lower flex heat and rolling resistance; can overheat centre if too high | Steering precision, top speed, reduced sluggishness | Easier loss of grip, smaller effective contact patch, centre overheating | Tyre too cold/slow, vague steering, too much drag | Chasing top speed while losing corner grip; judging cold pressures instead of hot pressures |
| Lower pressure | More mechanical grip and traction if not too low; slower response | More tyre movement; may feel vague under load | More bite until tyre folds or overheats | Better traction until excess flex causes heat | More flex heat; possible shoulder stress | Grip, compliance, kerb tolerance | Lower top speed, less precision, overheating from flex | Low grip, cold tyres, traction-limited exits | Going so low that the tyre overheats, rolls onto the shoulder, or makes the car imprecise |

Source synthesis:

- High agreement: set pressure from hot running data after representative laps.
- ACC-specific pressure windows differ by game version and tyre generation; do not apply ACC numbers globally to AC cars.
- If pressure advice conflicts, use hot pressure plus inside/middle/outside temperature and lap behaviour as the deciding evidence.

### Temperature

Purpose: keep the tyre compound inside its operating window so it generates grip without graining, blistering, or excessive wear.

Physical background: rubber grip depends on temperature. Too cold causes sliding and surface tearing; too hot breaks down the rubber and reduces grip/life.

Effects:

| Condition | Likely Behaviour | Setup/Driving Checks | Why It Helps | Side Effects |
| --- | --- | --- | --- | --- |
| Too cold | Low grip, sliding, graining risk, poor confidence | Lower pressure if appropriate, close brake ducts if brake heat influences tyres, increase load carefully, reduce over-cooling, drive harder only if safe | More carcass/brake heat and better tyre activation | Can overheat later in stint or increase drag if ducts are closed too far |
| Too hot | Greasy feel, blistering risk, rapid degradation | Reduce sliding, reduce toe, correct pressure, open brake ducts if brake heat is excessive, add stability | Less scrub and heat generation | Can reduce rotation or top speed depending on change |
| Uneven inside/middle/outside | Contact patch not used evenly | Adjust camber, pressure, toe, roll stiffness, driving line | More even tyre loading | May trade peak lateral grip for tyre life |

### Wear

Purpose: preserve grip and consistency over the required stint.

Physical background: sliding, wheelspin, lockups, overheating, excessive toe, and extreme camber damage tyres faster.

Effects:

- Qualifying/hotlap setups can accept more wear for peak grip.
- Race setups must keep temperatures, pressures, and balance repeatable with fuel burn and tyre age.
- Excessive oversteer is often fast for one lap but burns rear tyres.
- Excessive understeer overheats front tyres through scrub and can make the driver add more steering, worsening the problem.

### Contact Patch

Purpose: maintain usable tyre contact with the road under braking, cornering, acceleration, bumps, and aero load.

Physical background: camber, pressure, toe, load transfer, body roll, suspension travel, and tyre construction determine how the tyre meets the surface.

Effects:

- More negative camber can improve loaded outside-tyre contact in corners.
- Too much negative camber can reduce braking and drive contact, especially in straight-line phases.
- Too much pressure can crown the tyre; too little pressure can over-flex it.
- Too stiff suspension can make the tyre skip over bumps; too soft can let the platform roll, pitch, or bottom.

## Alignment

### Camber

Purpose: tune the tyre angle so the outside tyre maintains contact during cornering.

Physical background: body roll and suspension geometry change tyre angle under load. Negative camber leans the top of the tyre inward; in cornering this can place the outside tyre more squarely on the track.

Effects:

| Change | Low-Speed | High-Speed | Braking | Acceleration | Tyres | Advantages | Disadvantages | Typical Use | Common Mistakes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| More negative camber | Better turn-in and lateral grip if tyre is loaded correctly | Better support in loaded high-speed corners | Less straight-line braking contact if excessive | Less drive contact if excessive | More inner-edge heat; uneven temperature if too much | More lateral grip, sharper front/rear response | Worse braking/traction, inner wear, instability | High-load corners, front push, outer shoulder overheating | Using maximum camber without checking tyre temperature spread |
| Less negative camber | More longitudinal contact | More stable but less peak lateral grip | Better braking contact | Better traction contact | Lower inner-edge temperature, more even spread | Braking/drive grip, tyre life | Less lateral grip and turn-in | Straight-heavy tracks, overheating inner edge, traction-limited cars | Removing camber to fix tyre heat while ignoring toe/sliding |

### Toe

Purpose: tune wheel direction relative to the car centreline for initial response and stability.

Physical background: toe changes slip angle at rest. It can preload the tyre into a responsive or stable state, but adds scrub and heat.

Effects:

| Change | Low-Speed | High-Speed | Braking | Acceleration | Tyres | Advantages | Disadvantages | Typical Use | Common Mistakes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| More front toe-out | Faster initial steering, more rotation | Can become nervous | Less stable under braking if excessive | Little direct effect, but can unsettle exit if steering remains loaded | More temperature and wear | Turn-in response | Drag, heat, instability | Lazy front end, tight hairpins | Too much toe for one-lap response, causing tyre degradation |
| More front toe-in | Slower response, more calm | More stable | Better braking stability | More stable steering | More heat/wear than zero | Stability, confidence | Understeer, slow turn-in | Nervous entry, heavy braking zones | Masking brake/diff issues with too much toe-in |
| More rear toe-in | Calmer rear, more exit confidence | More high-speed stability | More stable under trail braking | Better straight-line traction confidence | More heat and drag | Rear stability | Slower rotation, top-speed loss | Rear instability, snap oversteer | Adding so much rear toe that the car refuses to rotate |
| Rear toe-out | More rotation but unstable | Dangerous instability risk | Rear can wander or snap | Poor traction confidence | Heat/wear | Rarely useful, sometimes special drift/rotation cases | Oversteer, instability | Only with explicit vehicle/testing reason | Using rear toe-out as a generic rotation fix |
| Zero toe | Neutral, efficient | Top-speed efficient | Less scrub | Less scrub | Lower heat | Speed, tyre life | Less response/stability aid | Long straights, tyre-saving | Assuming zero toe always gives best lap time |

Source note: toe sign conventions differ by simulator and setup screen. Always document whether the game shows positive as toe-in or toe-out.

### Caster

Purpose: tune steering-axis inclination, self-aligning feel, dynamic camber gain, braking stability, and mid-corner behaviour.

Physical background: caster tilts the steering axis. More caster can add camber when steering is applied and can increase steering weight/self-aligning torque.

Effects:

| Change | Low-Speed | High-Speed | Braking | Acceleration | Tyres | Advantages | Disadvantages | Typical Use | Common Mistakes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| More caster | More camber gain while steering, stronger steering feel | Can support high-speed loaded corners | Can improve braking feel/stability depending on car | Indirect; steering unwind may feel heavier | Can increase shoulder temperature under steering | Stability, feedback, loaded-corner grip | Too much can create mid-corner understeer | Run high until high-speed understeer or excessive tyre spread appears | Treating caster as only a steering-weight setting |
| Less caster | Lighter steering, less dynamic camber | Less support in loaded corners | May reduce stability/feel | Easier steering unwind | Less dynamic camber heat | Calm steering effort | Less feedback and grip support | Excessive high-speed understeer from too much caster, controller comfort | Removing caster when camber/toe is the real issue |

### Ackermann

Purpose: control the steering angle difference between inside and outside front wheels during cornering.

Physical background: the inside and outside tyres follow different radii. Ackermann changes how much extra angle the inside wheel receives relative to the outside wheel.

Source status: the listed sources do not explain Ackermann setup effects in detail. Do not invent a tuning rule from these sources.

Repository rule:

- If a simulator exposes Ackermann, document the exact car, setup range, and telemetry/driver symptom before changing it.
- Treat Ackermann as `TBD` until a dedicated source or test note exists.

## Suspension

### Spring Rate / Wheel Rate

Purpose: control how much force is required to compress the suspension and how the car supports load, aero platform, ride height, pitch, roll, and bumps.

Physical background: springs carry vehicle load and interact with dampers, anti-roll bars, bump stops, tyres, and aero. Wheel rate is the effective spring stiffness at the wheel, including geometry.

Effects:

| Change | Low-Speed | High-Speed | Braking | Acceleration | Tyres | Advantages | Disadvantages | Typical Use | Common Mistakes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Stiffer front | Sharper response, can reduce front grip if too stiff | Better aero/platform control | Less dive, more stable platform; can lock/push if grip falls | More front support, possible exit understeer | More load variation, possible temperature rise | Precision, pitch control | Understeer, kerb harshness | Smooth tracks, aero cars, excessive dive | Stiffening front to fix instability that is actually rear-related |
| Softer front | More front mechanical grip, more compliance | Less platform control | More dive, more bite but can bottom | Better front compliance | More heat if rolling/sliding | Grip, kerb compliance | Slower response, bottoming | Bumpy tracks, entry understeer, kerbs | Going so soft aero becomes unstable |
| Stiffer rear | More rotation, less squat | Better platform support | Can make rear nervous on entry | Can reduce traction if too stiff | More rear heat/wear | Rotation, pitch control | Exit oversteer, kerb instability | Smooth tracks, understeer correction | Using rear spring stiffness to force rotation at the cost of traction |
| Softer rear | More traction, more compliance | Less rear platform support | More rear stability | Better power-down traction | Less peak load spikes | Driveability, tyre life | Lazy rotation, possible aero/rake loss | Exit oversteer, bumps, kerb traction | Softening rear until the car squats/bottoms |

High agreement: stiffer is not automatically faster; smoother tracks tolerate stiffness, bumpy tracks usually need compliance.

### Ride Height

Purpose: control centre of gravity, suspension travel, ground clearance, aero floor/diffuser behaviour, drag, and bottoming risk.

Physical background: lower ride height reduces centre of gravity and can increase floor-generated downforce on aero cars. Too low causes ground contact or aero stall/instability.

Effects:

| Change | Low-Speed | High-Speed | Braking | Acceleration | Tyres | Advantages | Disadvantages | Typical Use | Common Mistakes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Lower ride height | More agility from lower centre of gravity if not bottoming | More aero efficiency on many cars | More risk of bottoming under dive | More risk of bottoming under squat | Tyres lose contact if bottoming | Speed, downforce, drag reduction | Kerb/bump instability, scraping, aero stall | Smooth tracks, high-speed aero cars | Lowering until the car bottoms and calling it lack of grip |
| Raise ride height | More clearance and travel | Less aero efficiency, more drag | More stable over heavy compression | Better over bumps/kerbs | More consistent contact on rough tracks | Compliance, race stability | Higher centre of gravity, less downforce | Bumpy tracks, high fuel, kerbs | Raising without rechecking aero balance/rake |

### Rake

Purpose: set front-to-rear ride-height attitude and aero/mechanical balance.

Physical background: a lower front and higher rear can increase front aero effect and diffuser behaviour on many cars, but also affects drag, pitch sensitivity, and stability.

Effects:

- More rake often helps rotation and front authority.
- Too much rake can make the rear unstable, increase drag, or create aero inconsistency.
- Less rake calms the car but can reduce rotation and front grip.
- Always recheck bottoming, high-speed stability, and kerb behaviour after rake changes.

### Anti-Roll Bars

Purpose: control roll stiffness distribution and the relative lateral load transfer between front and rear axles.

Physical background: anti-roll bars resist body roll by linking left and right suspension movement. Stiffer bars sharpen response but can reduce independent wheel compliance and grip.

Effects:

| Change | Low-Speed | High-Speed | Braking | Acceleration | Tyres | Advantages | Disadvantages | Typical Use | Common Mistakes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Stiffer front ARB | Faster initial response, more front support; may add mid-corner understeer | Stable platform | More stable, less roll | Can reduce front compliance | More front load spikes | Precision, stability | Less front grip, kerb harshness | Fast direction changes, too much roll | Stiffening front when the car already lacks front grip |
| Softer front ARB | More front grip and compliance | Less platform precision | More roll/dive interaction | More compliance | Can reduce scrub if front was sliding | Mid-corner grip, kerbs | Slower response | Entry/mid understeer, bumpy tracks | Going too soft and losing response |
| Stiffer rear ARB | More rotation and agility | More oversteer risk | Rear can become nervous | Less traction | More rear temperature/wear | Rotation | Exit oversteer, snap, poor kerbs | Understeer correction on smooth tracks | Using rear ARB to fix all understeer and burning rears |
| Softer rear ARB | More traction and rear compliance | More rear stability | Calmer rear | Better power-down | Better rear life if sliding reduces | Driveability | Less rotation | Exit oversteer, bumpy tracks | Softening until car will not rotate |

### Bump Stops / Packers / Travel Range

Purpose: control what happens when suspension approaches the end of travel.

Physical background: bump stops add progressive stiffness after a defined travel point. Packers or bumpstop range determine how soon the bump stop is engaged.

Effects:

| Change | Low-Speed | High-Speed | Braking | Acceleration | Tyres | Advantages | Disadvantages | Typical Use | Common Mistakes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Stiffer bump stop rate | More abrupt support when travel is used | Strong platform control | Less dive after stop engaged | Less squat after stop engaged | Can create grip spikes | Aero/ride-height control | Harshness, sudden grip loss | Smooth aero tracks, bottoming control | Using bump stops as primary springs |
| Softer bump stop rate | Smoother compression limit | Less abrupt | More forgiving under dive | More forgiving under squat | More consistent contact | Compliance | More travel, possible bottoming | Bumpy tracks, kerbs | Too soft and car rides on travel limit |
| More bumpstop range/travel before stop | More suspension movement | Less immediate support | More dive before stop | More squat before stop | Better compliance | Kerb/bump absorption | Platform variation | Rough tracks, unstable kerbs | Allowing too much travel for aero cars |
| Less range / more packer | Earlier stop engagement | Platform support | Less dive | Less squat | More abrupt load | Aero consistency | Harsh, sudden under/oversteer | Bottoming, pitch control | Removing travel and causing tyre hop |

## Dampers

### Core Concepts

Dampers control the speed of suspension movement. They do not hold the car up statically like springs; they control transitions.

- Bump/compression: wheel moves upward into the body.
- Rebound/extension: wheel moves downward away from the body.
- Slow damping: chassis movement from braking, acceleration, steering, roll, pitch, and weight transfer.
- Fast damping: sudden wheel movement from kerbs, bumps, surface edges, and short impacts.

Source status: Coach Dave explicitly says damper understanding is best validated with telemetry such as MoTeC. Without telemetry, damper changes should be small and symptom-specific.

### Bump

Purpose: control compression speed during load application.

Effects:

| Change | Low-Speed | High-Speed | Braking | Acceleration | Tyres | Advantages | Disadvantages | Typical Use | Common Mistakes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| More front bump | More immediate front support, sharper response | More platform precision | More stable/controlled front dive | Can resist front compression during weight return | More heat/wear if harsh | Precision, brake platform | Harshness, less grip | Excessive dive, vague front | Adding too much and making front skate |
| Less front bump | More compliant front | Less platform control | More dive, more bite if not bottoming | More forgiving | Lower harshness | Predictability | Less precision | Bumpy braking zones | Confusing softness with grip if it bottoms |
| More rear bump | Rear reacts faster, can rotate | More platform support | Can create oversteer at brake release/entry | Can create power oversteer | More rear load spikes | Agility | Nervous rear | Lazy rotation | Stiffening rear bump when traction is already weak |
| Less rear bump | Calmer rear | More compliance | More stable on brake release | Better traction response | Less rear wear if sliding reduces | Predictability, traction | Less precision | Exit snap, bumpy entries | Too soft and rear floats |

### Fast Bump

Purpose: control compression over kerbs and sharp bumps.

Effects:

- Higher fast bump limits compression energy but can make the car nervous over kerbs/bumps.
- Lower fast bump lets suspension absorb impacts but can bounce back or use too much travel if too low.
- Change fast bump when the problem is impact-related, not when the car is generally understeering or oversteering on smooth track.

### Rebound

Purpose: control how quickly the suspension extends after being compressed.

Effects:

| Change | Low-Speed | High-Speed | Braking | Acceleration | Tyres | Advantages | Disadvantages | Typical Use | Common Mistakes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| More front rebound | Slower front extension; can stabilize fast direction changes | Better platform support | Holds front after braking load | Can increase understeer on acceleration | Can keep tyre loaded but risk packing | Stability | Understeer, poor bump recovery | Chicanes, fast transitions | Too much rebound so suspension cannot recover |
| Less front rebound | Front extends faster | More movement | Less held front load | Can reduce acceleration understeer | More compliance | Rotation/exit relief | Sluggish or bouncy direction changes | Exit understeer | Too little causing oscillation |
| More rear rebound | More rear rotation on slow turn-in | Can support rear platform | Less stable under initial turn-in/braking | May reduce traction if rear cannot recover | Rear heat if sliding | Agility | Entry instability | Lazy rear | Using it to force rotation beyond driver confidence |
| Less rear rebound | Calmer entry | More rear movement | More stable initial turn-in | More recovery after squat/bumps | Better compliance | Stability | Can provoke rear inertia in fast changes if too low | Entry oversteer | Too little causing rear oscillation |

### Fast Rebound

Purpose: control suspension extension after kerbs and bumps.

Effects:

- Higher fast rebound slows extension and can help aero stability, but if too high the suspension may not extend before the next bump.
- Lower fast rebound lets the wheel return faster, but can create bouncing and reduce tyre contact over repeated bumps.
- Use fast rebound for repeated kerb/bump recovery, not general corner-balance issues.

## Differential

### Power

Purpose: tune differential locking under throttle.

Physical background: a more locked differential reduces speed difference between driven wheels and can send more torque to the wheel with grip, but if too locked can make both tyres slide.

Effects:

| Change | Low-Speed | High-Speed | Braking | Acceleration | Tyres | Advantages | Disadvantages | Typical Use | Common Mistakes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| More power lock | More drive if both tyres can accept torque; RWD may oversteer, FWD may understeer | More stable drive but can push | No direct coast effect | More traction until both wheels spin | More rear/front driven tyre heat if overdone | Drive, traction | Wheelspin, power understeer/oversteer | Traction exits, stable throttle | Locking diff to fix wheelspin that is actually caused by throttle or rear stiffness |
| Less power lock | More differentiation; inside wheel may spin | More forgiving | No direct coast effect | Less combined-wheel snap, but less drive | One tyre can overheat from spinning | Stability, smoother exit | Lost traction/time | Snap oversteer on throttle | Opening so far that inside wheel burns |

### Coast

Purpose: tune differential locking while braking or coasting.

Effects:

| Change | Low-Speed | High-Speed | Braking | Acceleration | Tyres | Advantages | Disadvantages | Typical Use | Common Mistakes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| More coast lock | Less rotation, more stability | More stable entry | More stable rear under braking | No direct power effect | Less rear scrub if stable | Brake stability | Entry understeer | Rear instability, lift-off oversteer | Locking coast so much the car will not turn |
| Less coast lock | More rotation | More agile but risk | Less stable under braking | No direct power effect | Can heat tyres through sliding | Turn-in | Entry oversteer | Entry understeer | Opening coast to fix mid-corner understeer and causing brake instability |

### Preload

Purpose: set initial differential locking before power/coast torque differences overcome the preload.

Effects:

| Change | Low-Speed | High-Speed | Braking | Acceleration | Tyres | Advantages | Disadvantages | Typical Use | Common Mistakes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| More preload | Tighter initial rotation, stable | More stable transitions | Stable on brake release | Less linear acceleration; can reduce traction and add power understeer | More tyre scrub if too high | Stability, traction confidence | Resistant to rotate, less linear | Nervous entry, abrupt driver inputs | Setting so high it overrides power/coast character |
| Less preload | More agile initial turn-in | More rotation risk | More oversteer on brake release | More linear acceleration, potentially less understeer | More sliding if abrupt | Rotation, linearity | Nervousness, traction loss if abrupt | Tight corners, entry understeer | Reducing preload when rear is already unstable |

ACC-specific note: GT3 power/coast ramps are generally fixed by homologation; preload is the practical differential setup tool.

## Brakes

### Brake Bias

Purpose: distribute braking force between front and rear axles.

Physical background: braking transfers load forward. More front bias matches forward load transfer and increases stability; more rear bias can rotate the car but risks rear locking.

Effects:

| Change | Low-Speed | High-Speed | Braking | Acceleration | Tyres | Advantages | Disadvantages | Typical Use | Common Mistakes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Move bias forward | More stable, less rotation | Safer in fast braking | Less rear lock, more front lock risk | Indirect | Front tyre/brake heat increases | Stability | Entry understeer, front lockups | Rear locking, unstable braking | Moving too far forward and losing turn-in |
| Move bias rearward | More rotation | Higher instability risk | Shorter-feeling rotation if controlled; rear lock risk | Indirect | Rear tyre/brake heat increases | Agility, trail braking rotation | Spins, rear lockups | Entry understeer, too stable | Using rearward bias beyond driver control |

### Braking Stability

Braking stability depends on brake bias, ABS, diff coast/preload, rear toe, front/rear damping, tyre pressure, aero balance, and track surface.

Symptoms:

- Front lockups: move bias rearward, reduce brake pressure if available, check front pressure/temperature.
- Rear lockups: move bias forward, increase coast stability/preload if available, calm rear damping/toe.
- Car rotates too much at brake release: check coast/preload, rear rebound/bump, rear toe, brake bias.

### ABS

Purpose: prevent wheel lock by reducing brake pressure at the locking wheel.

Source status:

- ACC sources explain ABS as a stability aid that prevents tyre locking, but does not magically shorten braking distance.
- Driver61 diagnosis suggests increasing ABS for locking and decreasing ABS when seeking more braking performance, but excessive reduction can make the car unstable or lock tyres.

Effects:

- More ABS: safer, less locking, better consistency, less tyre damage; can lengthen braking if overused.
- Less ABS: more direct braking potential if the driver can control it; higher lockup and tyre damage risk.

## Aerodynamics

### Downforce and Drag

Purpose: create grip from air pressure and airflow. More downforce increases grip at speed but usually increases drag.

Physical background: wings, splitters, floors, diffusers, ride height, rake, brake ducts, and bodywork shape pressure above and below the car.

Effects:

- More front aero reduces high-speed understeer and increases front authority.
- More rear aero increases rear stability and can reduce oversteer, but adds drag.
- Lower ride height can increase floor downforce if the car does not bottom or stall.
- Brake ducts can affect drag and aero balance while also controlling brake and tyre temperatures.

### Front Wing / Splitter

| Change | Low-Speed | High-Speed | Braking | Acceleration | Tyres | Advantages | Disadvantages | Typical Use | Common Mistakes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| More front aero | Limited effect at very low speed | More front grip, less understeer | More front confidence at speed | Can make rear feel loose as speed rises | More front load/temperature | Rotation, high-speed bite | Oversteer, drag if wing | Fast-corner understeer | Adding front without rear/platform check |
| Less front aero | More stable front/rear balance if rear-limited | Less front grip | Less nervous | More stable | Less front load | Stability, speed | Understeer | High-speed oversteer | Removing front to fix low-speed oversteer |

### Rear Wing

| Change | Low-Speed | High-Speed | Braking | Acceleration | Tyres | Advantages | Disadvantages | Typical Use | Common Mistakes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| More rear wing | Little low-speed effect except confidence | More rear grip, less oversteer | More high-speed stability | Better stability on power at speed | More rear load | Confidence, consistency | Drag, lower top speed, more understeer | High-speed oversteer, wet/race stability | Solving mechanical traction with wing |
| Less rear wing | Little low-speed effect | More top speed, less rear support | Less stability | More lively rear | Less rear load | Speed | High-speed oversteer, tyre wear | Long straights | Cutting wing until driver cannot attack corners |

### Diffuser / Floor / Ride-Height Platform

Purpose: produce underbody downforce efficiently.

Source status: the sources discuss floor/ride height and diffuser pitch sensitivity, but not detailed diffuser maps. Do not invent exact stall thresholds.

Practical rule:

- Lower can be faster only if the car keeps tyre contact and aero stability.
- Excessive scraping/bottoming requires more ride height, more spring support, bumpstop changes, or less aggressive kerb use.

## Gearing

### Gear Ratios

Purpose: match engine speed and torque delivery to corner exits, acceleration zones, and top speed.

Effects:

| Change | Low-Speed | High-Speed | Braking | Acceleration | Tyres | Advantages | Disadvantages | Typical Use | Common Mistakes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Shorter gearing | Stronger acceleration, more shifts | May hit limiter | More engine braking depending sim/car | More wheelspin risk | More driven-tyre stress | Exit punch | Lower top speed, instability | Tight tracks | Shortening until traction and limiter cost time |
| Longer gearing | Softer exits | More top speed reserve | Less engine braking effect | Less wheelspin, slower pickup | Less driven-tyre stress | Top speed, traction control | Poor acceleration | Long straights, traction-limited cars | Over-lengthening and losing exit speed |

### Final Drive

Purpose: shift the whole gear stack shorter or longer.

Rule:

- Set top gear so the car reaches near optimal revs at the end of the longest relevant straight without sitting on the limiter too early.
- Preserve usable ratios for critical exits.
- Recheck after aero changes because drag changes top speed.

## Setup Diagnosis

Use this table as a starting point, not as a blind recipe. Apply one right-sized change, test several representative laps, and log side effects. The change should be large enough to prove or disprove the diagnosis, while still isolating one setup cause.

| Problem | Probable Cause | Possible Setup Changes | Why This Helps | Possible Side Effects |
| --- | --- | --- | --- | --- |
| Understeer on turn-in | Front lacks bite; brake bias too far forward; diff coast/preload too locked; front toe/camber not supporting response | More front toe-out, more front negative camber, lower front pressure if hot data allows, move brake bias rearward, reduce diff coast/preload, soften front ARB/spring | Adds front response or frees rotation during brake release | Entry oversteer, braking instability, tyre heat |
| Understeer mid-corner | Front overloaded; front roll stiffness too high; rear too soft; aero balance rearward | Soften front ARB, stiffen rear ARB carefully, more front aero/splitter, reduce rear wing if safe, adjust camber | Shifts balance toward front grip/rotation | Rear instability, tyre wear, top-speed loss |
| Understeer on exit | Diff too locked/open depending drivetrain; rear too planted relative to front; early throttle pushes car wide | Reduce power lock for power understeer, stiffen rear ARB cautiously, adjust preload, reduce TC only if excessive intervention | Frees car on throttle or changes driven-wheel behaviour | Wheelspin, exit oversteer, rear tyre heat |
| Oversteer under braking | Rear unloaded; brake bias too rearward; diff coast/preload too open; rear damping/toe too aggressive | Move bias forward, increase coast/preload, add rear toe-in, soften rear rebound/bump if harsh, increase rear aero for high-speed braking | Stabilizes rear and reduces yaw at brake release | Entry understeer, longer braking, tyre heat |
| Snap oversteer | Abrupt rear load change; stiff rear ARB/spring/damper; too little rear aero; too much throttle diff lock; kerb/bump impact | Soften rear ARB/spring, reduce rear bump/fast bump, add rear wing, reduce power lock, increase rear toe-in, raise ride height if bottoming | Reduces sudden rear grip loss | Slower rotation, drag, lazy response |
| Poor traction | Diff/power delivery too aggressive; rear too stiff; pressure/temperature wrong; TC too low; rear ride platform unstable | Reduce power lock, soften rear ARB/spring, lower rear pressure if data supports, increase TC, increase rear bumpstop range, raise rear if bottoming | Lets rear tyres accept torque more progressively | Understeer, slower response, higher tyre temps |
| High-speed instability | Rear aero/platform insufficient; ride height too low/high imbalance; rear toe too low; dampers too free | Add rear wing, reduce front aero, raise ride height if bottoming, increase rear toe-in, increase platform support | Adds rear support at speed | Drag, understeer, lower top speed |
| Tyres overheating | Sliding, wrong pressure, excessive toe/camber, brake ducts too closed, setup too loose/tight | Reduce sliding cause, reduce toe, correct pressure, open ducts, add stability, adjust camber | Reduces heat generation and surface damage | Less response, more drag, lower peak grip |
| Car jumps over kerbs | Fast bump too stiff; ride too low; bumpstop engaged abruptly; spring/ARB too stiff | Lower fast bump, increase travel/range, soften relevant spring/ARB, raise ride height, softer bumpstop rate | Lets wheel absorb impact and stay in contact | Slower response, aero platform movement |
| Car bottoms out | Ride height too low; springs/bump stops too soft; too little travel; fuel load too high for ride | Raise ride height, increase spring/wheel rate, increase bumpstop support, increase travel/range depending symptom | Restores clearance and tyre contact | Higher centre of gravity, drag, less downforce |
| Too little top speed | Too much wing/drag, brake ducts too open, toe too high, gearing too short, tyre pressure too low | Reduce wing if stable, close ducts if temperatures allow, reduce toe, lengthen gearing/final drive, correct pressure | Reduces drag/rolling loss or limiter time | Less corner grip, overheating brakes, poorer acceleration |
| Excessive brake wear/temp | Brake ducts too closed, brake pad choice wrong, ABS/lockups, too much sliding | Open ducts, use endurance pads where applicable, adjust ABS/bias, reduce lockups | Lowers brake thermal stress and wear | More drag, cooler brakes may underperform |
| Poor acceleration but no wheelspin | Gearing too long, engine map too soft, too much drag, TC too restrictive | Shorten gearing/final drive, use stronger engine map if available, reduce drag, reduce TC if safe | More torque at wheels and less intervention | Wheelspin, fuel use, instability |

## Knowledge Gaps

- Ackermann is not explained by the listed sources.
- Detailed damper histograms, packer strategy, and platform frequency tuning require telemetry or a dedicated engineering source.
- Exact tyre pressure and temperature windows are simulator-, tyre-, version-, car-, and weather-specific.
- Exact optimal camber/toe values are car- and tyre-specific.
- Diffuser stall thresholds and aero maps are not provided by the listed sources.
- Assetto Corsa car setup ranges are vehicle-specific and must be documented per car.

