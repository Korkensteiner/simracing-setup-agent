# F1 25 - F1Laps Setup Meta Analysis

## Source and Method

Source: https://www.f1laps.com/f1-25/setups/

Evaluated on 2026-06-05. The first 5 dry setups per normal calendar track on F1Laps were reviewed, 120 setups in total. Reverse tracks were excluded. The values are a sample of publicly listed top setups, not a guaranteed optimal race setup.

## Basic Setup Structure

F1 25 setups consist of aerodynamics, transmission, suspension geometry, suspension, brakes, and tyre pressure. The value ranges are documented in `docs/simulations/f1-25/setup-parameters.md`.

## General Meta from the Sample

- Aerodynamics: Front wing is almost always above rear wing. Global average: front `29.62`, rear `23.97`.
- Differential: On-throttle is strongly locked. Average `92.25%`; many top setups use `100%`. Off-throttle is much more open, average `27.46%`.
- Geometry: Very strong correlation. Front camber is almost always `-3.50`, rear camber almost always `-2.00`, front toe almost always `0.00`, rear toe usually `0.10`.
- Suspension: Very stiff front and soft rear axle. Average front suspension `39.43`, rear suspension `4.89`.
- Anti-Roll Bars: Rear ARB is significantly higher on average than front ARB (`14.78` vs. `6.46`), likely for rotation.
- Ride Height: Top setups remain near `20-22` at the front, usually `40-46` at the rear. Monaco, Imola, and Australia are higher at the rear.
- Brakes: Brake pressure is practically always `100%`. Front brake bias sits tightly around `53-55%`.
- Tyres: Front pressure is often high, average `27.47 psi`. Rear pressure is usually low to medium, average `22.07 psi`; Monza, Spa, and Silverstone use noticeably high rear pressures.

## Track-Cluster

Low-downforce tracks: Monza, Las Vegas, Baku, and Spa sit at very low wing values. Monza is the extreme case with front `2.4`, rear `0.0`.

High-downforce tracks: Monaco, Singapore, and Hungary are close to maximum wing. Monaco and Singapore are also clear examples of high rear stability and low rear pressures.

Mixed tracks: Spain, COTA, Qatar, Netherlands, Imola, and China use high to medium-high wings. Canada, Mexico, Bahrain, Brazil, and Abu Dhabi sit in the medium range, but with a strong focus on traction and braking stability.

## Average of the First 5 Dry Setups per Track

| Track | FW | RW | Diff On | Diff Off | FS | RS | FARB | RARB | FRH | RRH | Bias | F Tyre | R Tyre |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Australia | 27.0 | 22.0 | 58 | 42 | 36.0 | 12.0 | 10.0 | 9.8 | 22.2 | 49.2 | 56.6 | 24.66 | 21.94 |
| China | 39.0 | 32.0 | 94 | 10 | 37.0 | 1.0 | 1.0 | 7.0 | 22.0 | 45.0 | 53.2 | 26.00 | 22.00 |
| Japan | 28.8 | 22.2 | 86 | 37 | 40.2 | 7.4 | 7.8 | 14.6 | 22.2 | 44.0 | 52.2 | 28.44 | 21.06 |
| Bahrain | 27.6 | 24.0 | 96 | 37 | 36.8 | 8.2 | 6.2 | 13.6 | 20.8 | 43.6 | 53.4 | 27.00 | 20.70 |
| Saudi Arabia | 15.2 | 7.6 | 83 | 27 | 36.6 | 11.4 | 10.8 | 10.6 | 20.2 | 44.6 | 53.8 | 26.84 | 22.06 |
| Miami | 17.6 | 9.0 | 94 | 24 | 36.4 | 3.2 | 6.8 | 17.2 | 21.6 | 43.8 | 54.4 | 28.34 | 21.96 |
| Imola | 42.0 | 35.0 | 100 | 44 | 41.0 | 1.0 | 7.4 | 17.0 | 22.8 | 50.0 | 52.8 | 23.70 | 20.50 |
| Monaco | 49.2 | 49.2 | 71 | 28 | 38.0 | 21.4 | 13.2 | 11.4 | 22.0 | 50.6 | 55.0 | 22.58 | 20.50 |
| Spain | 39.0 | 31.6 | 98 | 24 | 38.4 | 1.6 | 4.4 | 15.0 | 20.2 | 45.0 | 52.6 | 29.50 | 20.80 |
| Canada | 32.4 | 26.0 | 100 | 27 | 39.4 | 4.2 | 4.4 | 16.4 | 20.0 | 43.2 | 53.2 | 29.50 | 22.90 |
| Austria | 44.0 | 33.6 | 100 | 25 | 40.8 | 1.0 | 2.8 | 12.0 | 20.0 | 44.2 | 54.2 | 29.50 | 23.90 |
| Silverstone | 15.2 | 9.2 | 100 | 25 | 40.6 | 4.6 | 5.8 | 19.0 | 21.0 | 43.2 | 53.6 | 28.70 | 25.70 |
| Spa | 8.0 | 3.6 | 94 | 33 | 39.8 | 3.4 | 6.2 | 18.4 | 22.6 | 41.4 | 53.2 | 28.96 | 24.76 |
| Hungary | 48.6 | 47.2 | 92 | 27 | 39.8 | 3.4 | 7.2 | 18.8 | 21.0 | 44.6 | 53.2 | 26.64 | 21.92 |
| Netherlands | 43.8 | 38.0 | 100 | 21 | 40.6 | 2.0 | 6.0 | 17.0 | 21.2 | 41.4 | 51.0 | 29.24 | 20.80 |
| Monza | 2.4 | 0.0 | 93 | 13 | 41.0 | 1.0 | 7.0 | 21.0 | 20.8 | 41.8 | 54.0 | 29.50 | 26.10 |
| Azerbaijan | 5.4 | 2.6 | 100 | 25 | 41.0 | 7.6 | 8.4 | 15.8 | 20.4 | 43.4 | 53.6 | 26.66 | 21.90 |
| Singapore | 50.0 | 47.4 | 95 | 18 | 41.0 | 2.0 | 10.6 | 18.2 | 20.2 | 46.4 | 53.4 | 24.70 | 20.50 |
| COTA | 41.0 | 33.8 | 75 | 25 | 41.0 | 2.2 | 10.4 | 18.8 | 20.8 | 44.0 | 52.8 | 29.30 | 21.70 |
| Mexico | 34.2 | 31.8 | 87 | 30 | 38.4 | 5.6 | 5.4 | 13.2 | 21.6 | 45.8 | 54.4 | 27.28 | 21.18 |
| Brazil | 27.2 | 17.2 | 98 | 27 | 40.0 | 3.0 | 4.4 | 14.6 | 21.4 | 42.2 | 52.2 | 29.40 | 20.80 |
| Las Vegas | 3.2 | 1.0 | 100 | 29 | 41.0 | 6.2 | 5.8 | 12.0 | 21.8 | 44.6 | 53.4 | 26.60 | 23.20 |
| Qatar | 43.4 | 34.6 | 100 | 26 | 40.6 | 3.0 | 1.0 | 12.4 | 20.6 | 45.2 | 52.4 | 28.06 | 21.80 |
| Abu Dhabi | 26.6 | 16.6 | 100 | 35 | 41.0 | 1.0 | 2.0 | 10.8 | 18.8 | 42.0 | 53.4 | 28.20 | 21.06 |

Legend: `FW/RW` = Front/Rear Wing, `FS/RS` = Front/Rear Suspension, `FARB/RARB` = Front/Rear Anti-Roll Bar, `FRH/RRH` = Front/Rear Ride Height. Tyre values are averaged per right side; left was usually identical or very close.

## Practical Derivation for Own Setups

As a baseline for dry Time Trial setups, use: maximum negative camber values, almost no toe values, `100%` brake pressure, `52-55%` brake bias, very stiff front suspension, soft rear suspension, low front ride height, and low to medium rear ride height. Then adjust wings and tyre pressures track-specifically first.
