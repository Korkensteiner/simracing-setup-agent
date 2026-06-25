# Audi - Dry Balanced Race/Hotlap Baseline

## Kontext

| Feld | Wert |
| --- | --- |
| Simulation | F1 26 |
| Spielversion | TBD |
| Strecke | Generische Mixed-Track-Baseline, Annahme |
| Fahrzeug/Team | Audi |
| Equal Performance | Nein / Realistic Performance, Annahme |
| Modus | Race/Hotlap-Kompromiss |
| Wetter | Trocken |
| Track-Temperatur | TBD |
| Reifentyp | Soft fuer Hotlap-Check, Medium fuer Race-Check, Annahme |
| Tankmenge | Niedrig bis mittlerer Rennfuel, Annahme |
| Fahrhilfe/Controller | TBD |

## Quellenstatus

| Quelle | Status | Nutzung |
| --- | --- | --- |
| `docs/notes/f1-26/setup-meta-analysis.md` | F1Laps-Dry-Meta, 25 Track-Meta-Seiten, Stand 2026-06-25 | Primaere Wertebasis fuer globalen Dry-Median |
| `docs/notes/f1-26/car-performance-index.md` | Alex-Gillon-Performance-Index, Community-/Creator-Quelle | Audi als oberes Mittelfeld einordnen; keine Setup-Werte ableiten |
| `docs/simulations/f1-26/setup-parameters.md` | Wertebereiche und Setup-Struktur | Plausibilitaetscheck |

## Setup-Werte

| Bereich | Wert |
| --- | --- |
| Aerodynamik | Front Wing `39`, Rear Wing `28` |
| Getriebe | On-throttle Differential `85%`, Off-throttle Differential `40%`, Engine Braking `50%` |
| Fahrwerksgeometrie | Front Camber `-3.50`, Rear Camber `-2.00`, Front Toe `0.00`, Rear Toe `0.10` |
| Aufhaengung | Front Suspension `38`, Rear Suspension `14`, Front Anti-Roll Bar `7`, Rear Anti-Roll Bar `8`, Front Ride Height `23`, Rear Ride Height `48` |
| Bremsen | Brake Pressure `99%`, Front Brake Bias `56%` |
| Reifen | Front Right `25.6 psi`, Front Left `25.6 psi`, Rear Right `21.4 psi`, Rear Left `21.4 psi` |

## Ziel

Ausgewogene trockene Audi-Basis fuer Spieler, die zwischen Rennpace und schneller Einzelrunde wechseln wollen. Das Setup soll stabiler als ein reines Time-Trial-Setup sein, aber die direkte Front und den niedrigen Rollwiderstand der F1-26-Dry-Meta behalten.

## Verhalten

- Einlenken: Direkt, aber nicht ganz so scharf wie der globale Median mit Front Suspension `39`; `38` nimmt etwas Nervositaet aus Kerbs und schnellen Lastwechseln.
- Kurvenmitte: Rear Wing `28` und Rear ARB `8` geben mehr Heckreserve als eine aggressive Hotlap-Basis.
- Traktion: On-throttle-Diff `85%` ist offener als der Dry-Median `90%`; dadurch weniger Wheelspin aus langsamen Kurven und bessere Reifenstabilitaet.
- Bremsstabilitaet: Brake Pressure `99%` statt `100%` reduziert Lockup-Risiko im Rennen, ohne die Hotlap-Pace stark zu opfern.
- Reifenverschleiss: Frontdruck `25.6 psi` liegt unter dem globalen Dry-Median `26.0 psi`, um mehrere Push-Runden und Rennstints besser abzufangen.

## Aenderungen & Wirkung

| Aenderung | Grund | Wirkung |
| --- | --- | --- |
| Rear Wing `27 -> 28` | Audi als oberes Mittelfeld braucht fuer Non-Equal-Performance-Vergleiche reproduzierbare Heckstabilitaet. | Mehr Vertrauen beim Beschleunigen und in schnellen Kurven; kleiner Topspeed-Kostenpunkt. |
| On-throttle-Diff `90% -> 85%` | Race/Hotlap-Kompromiss statt reiner Dry-Time-Trial-Median. | Reduziert Wheelspin und Hinterreifenstress; minimal weniger aggressiver Vortrieb bei perfektem Gasfuss. |
| Off-throttle-Diff `37.5% -> 40%` | Mehr Stabilitaet beim Anbremsen und Trailbraking. | Ruhigeres Heck in langen Bremsphasen; etwas weniger freie Rotation beim Einlenken. |
| Front Suspension `39 -> 38`, Rear Suspension `13 -> 14` | Kerbs und mittleren Fuel besser tolerieren. | Weniger nervoeses Auto ueber Bodenwellen; verliert etwas maximale Richtungswechsel-Schaerfe. |
| Rear ARB `9 -> 8` | Rotation leicht entschärfen, damit der Audi ueber mehrere Runden kontrollierbar bleibt. | Weniger Snap am Kurvenausgang; bei Untersteuern kann `8 -> 9` zurueck. |
| Ride Height `22/46 -> 23/48` | Generic-Baseline muss fuel- und kerbfreundlicher sein als reines TT. | Weniger Bottoming; etwas mehr Drag und hoeherer Schwerpunkt. |
| Brake Pressure `100% -> 99%` | Rennstabilitaet und Controller-Toleranz verbessern. | Weniger Front-Lockups; fuer reine Hotlap wieder `100%` testen. |
| Front Pressure `26.0 -> 25.6 psi`, Rear Pressure `21.3 -> 21.4 psi` | Fronttemperatur beruhigen und Hinterachse leicht stabilisieren. | Bessere Wiederholbarkeit im Stint; wenn Front zu traege wird, in `0.2 psi`-Schritten erhoehen. |

## Feintuning

| Symptom | Anpassung |
| --- | --- |
| Zu wenig Topspeed | Rear Wing `28 -> 26`, Front Wing `39 -> 37`; nur wenn Heck stabil bleibt |
| Untersteuern in mittelschnellen Kurven | Front Wing `39 -> 40` oder Rear ARB `8 -> 9` |
| Heck bricht am Kurvenausgang aus | On-throttle-Diff `85 -> 80` oder Rear ARB `8 -> 7` |
| Front-Lockups | Brake Bias `56 -> 55` oder Brake Pressure `99 -> 98` |
| Auto setzt mit Rennfuel auf | Front Ride Height `23 -> 24`, Rear Ride Height `48 -> 49` |
| Fuer kurze Hotlap aggressiver machen | Brake Pressure `99 -> 100`, Front Suspension `38 -> 39`, Ride Height `23/48 -> 22/46` |

## Testergebnis

| Runde/Stint | Zeit | Reifenalter | Notiz |
| --- | --- | --- | --- |
| Hotlap-Check | TBD | Soft, Runde 1-3 | DRS/Overtake-Nutzung und Track-Topspeed pruefen |
| Race-Check | TBD | Medium, 5-8 Runden | Fronttemperatur, Wheelspin und Bottoming mit Fuel validieren |

## Annahmen / Datenqualitaet

- Keine Strecke genannt: Setup ist eine generische Dry-Baseline, kein finaler Track-Spezialist.
- Audi-spezifische Setup-Rohdaten fehlen; Audi-Einordnung stammt aus dem Performance-Index, nicht aus Telemetrie.
- Exakte Werte sind vom globalen F1Laps-Dry-Median abgeleitet und fuer Race/Hotlap-Balance bewusst konservativ verschoben.
- Fuer High-Downforce-Strecken wie Monaco, Singapore, Madrid oder Imola braucht das Setup mehr Aero; fuer Monza, Las Vegas, Spa oder Azerbaijan deutlich weniger Aero.
