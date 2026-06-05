# F1 25 - F1Laps Setup Meta Analysis

## Quelle und Methode

Quelle: https://www.f1laps.com/f1-25/setups/

Auswertung am 2026-06-05. Betrachtet wurden die ersten 5 Dry-Setups je normaler Kalenderstrecke auf F1Laps, insgesamt 120 Setups. Reverse-Strecken wurden ausgeschlossen. Die Werte sind eine Stichprobe der oeffentlich gelisteten Top-Setups, keine garantierte optimale Rennabstimmung.

## Grundstruktur eines Setups

F1-25-Setups bestehen aus Aerodynamik, Transmission, Fahrwerksgeometrie, Aufhaengung, Bremsen und Reifendruck. Die Wertebereiche sind in `docs/simulations/f1-25/setup-parameters.md` dokumentiert.

## Generelle Meta aus der Stichprobe

- Aerodynamik: Frontfluegel liegt fast immer ueber dem Heckfluegel. Globaler Schnitt: Front `29.62`, Heck `23.97`.
- Differential: On-throttle ist stark geschlossen. Schnitt `92.25%`; viele Top-Setups nutzen `100%`. Off-throttle ist deutlich offener, Schnitt `27.46%`.
- Geometrie: Sehr starke Korrelation. Front Camber fast immer `-3.50`, Rear Camber fast immer `-2.00`, Front Toe fast immer `0.00`, Rear Toe meist `0.10`.
- Aufhaengung: Sehr steife Front und weiche Hinterachse. Schnitt Front Suspension `39.43`, Rear Suspension `4.89`.
- Anti-Roll Bars: Rear ARB ist im Schnitt deutlich hoeher als Front ARB (`14.78` vs. `6.46`), vermutlich fuer Rotation.
- Ride Height: Top-Setups bleiben vorne nahe `20-22`, hinten meist `40-46`. Monaco, Imola und Australia liegen hinten hoeher.
- Bremsen: Brake Pressure ist praktisch immer `100%`. Front Brake Bias liegt eng um `53-55%`.
- Reifen: Frontdruck haeufig hoch, Schnitt `27.47 psi`. Reardruck meist niedrig bis mittel, Schnitt `22.07 psi`; Monza, Spa und Silverstone nutzen auffaellig hohe Rear-Pressures.

## Track-Cluster

Low-Downforce-Strecken: Monza, Las Vegas, Baku und Spa liegen bei sehr niedrigen Fluegelwerten. Monza ist der Extremfall mit Front `2.4`, Rear `0.0`.

High-Downforce-Strecken: Monaco, Singapore und Hungary liegen nahe Maximalfluegel. Monaco und Singapore sind zugleich klare Beispiele fuer hohe Heckstabilitaet und niedrige Reardruecke.

Gemischte Strecken: Spain, COTA, Qatar, Netherlands, Imola und China nutzen hohe bis mittelhohe Fluegel. Canada, Mexico, Bahrain, Brazil und Abu Dhabi liegen im mittleren Bereich, aber mit starkem Fokus auf Traktion und Bremsstabilitaet.

## Durchschnitt der ersten 5 Dry-Setups je Strecke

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

Legende: `FW/RW` = Front/Rear Wing, `FS/RS` = Front/Rear Suspension, `FARB/RARB` = Front/Rear Anti-Roll Bar, `FRH/RRH` = Front/Rear Ride Height. Tyre-Werte sind je rechte Seite gemittelt; links war meist identisch oder sehr nah.

## Praktische Ableitung fuer eigene Setups

Als Baseline fuer trockene Time-Trial-Setups lohnt sich: maximale negative Camber-Werte, fast keine Toe-Werte, `100%` Brake Pressure, `52-55%` Brake Bias, sehr steife Front Suspension, weiche Rear Suspension, niedrige Front Ride Height und niedrige bis mittlere Rear Ride Height. Danach zuerst Fluegel und Reifendruecke streckenspezifisch anpassen.
