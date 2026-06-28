# F1 25 - Setup Guide Key Essences

## Sources

- https://traxion.gg/f1-25-setup-guide/
- https://simracingsetup.com/ea-sports-f1/f1-25-how-to-create-the-perfect-car-setup/

## F1 25-Specific Essence

The guides confirm the F1Laps sample: F1 25 currently rewards rather aggressive Time Trial-adjacent values. This is not necessarily realistic, but it matters for pace.

## Aktuelle F1-25-Meta

- Aero: Usually more front wing than rear wing. Low-drag tracks like Monza and Spa need very little wing; Monaco, Hungary, and Singapore need a lot.
- Differential: For maximum pace, on-throttle is often run very high up to `100%`. If the car snaps or gets wheelspin on exit, lower the value.
- Off-throttle: Low values help rotation on entry; higher values calm the car when lifting and braking.
- Geometry: Maximum negative camber and minimum toe values are very common in F1 25. More toe can add stability/reaction, but costs temperature, wear, and top speed.
- Suspension: F1 25 favours a very stiff front and very soft rear. This matches the F1Laps evaluation, but for races it must be checked against kerbs and tyre age.
- Anti-Roll Bars: Many fast setups use relatively soft front ARB and stiff rear ARB to create rotation. Reduce rear ARB if the rear is unstable.
- Ride Height: Run low, but avoid scraping. As a rough F1 25 baseline, around `20` front and `45` rear fits, then adjust track-specifically.
- Brakes: `100%` brake pressure is fast, but only useful if frequent lockups do not appear. Brake bias around `53-55%` is a stable starting point.
- Tyres: According to the guides, F1 25 often rewards high pressures, although this is not universal for other sims. For races, still check temperatures and wear.

## Setup Creation for F1 25

A useful sequence:

1. Test in Practice instead of Time Trial if building a race setup.
2. Drive with the same tyre compound and comparable conditions.
3. First drive a baseline stint and note temperature/handling.
4. Roughly define aero and tyre pressure.
5. Adjust suspension, ARBs, and ride height for kerbs, rotation, and stability.
6. Change geometry only in small steps.
7. Fine-tune differential and tyre pressures at the end.

## Converting Time Trial to Race Setup

A Time Trial setup is often too aggressive for races. For race use:

- Do not carry aero over blindly; consider top speed, traffic, and DRS racing.
- Lower on-throttle diff if traction or tyre wear is problematic.
- Raise off-throttle diff if the car becomes nervous when lifting or trail-braking.
- Make suspension slightly softer and less extreme if kerbs, tyre age, or fuel load create problems.
- Reduce ride-height rake if the car becomes unstable at top speed or under braking.
- Validate tyre pressures through stint temperatures, not just hotlap pace.

## Diagnosis for F1 25

| Problem | First F1 25 Adjustment |
| --- | --- |
| Understeer in fast corners | Increase front wing or slightly lower rear wing |
| Oversteer on exit | Lower on-throttle diff or soften rear ARB |
| Unstable when lifting | Raise off-throttle diff |
| Too little top speed | Lower rear wing, check scraping, keep toe low |
| Front lockups | Move brake bias slightly rearward or lower pressure |
| Rear tyres die in the race | Lower on-throttle diff, soften rear ARB, check throttle application |
