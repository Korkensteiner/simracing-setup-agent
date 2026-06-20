# Red Bull Ring GP - Tatuus FA01 - Dry Hotlap

## Kontext

| Feld | Wert |
| --- | --- |
| Simulation | Assetto Corsa |
| Spielversion | TBD |
| Content Manager / CSP | CSP lokal vorhanden: `0.2.11` laut `last.ini`; Nutzung TBD |
| Fahrzeug | Tatuus FA01 / `tatuusfa1` |
| Kunos/Mod | Kunos-Original |
| Antriebskonzept | RWD, Single Seater, sequential, turbo |
| Strecke/Layout | Red Bull Ring GP / `ks_red_bull_ring/layout_gp` |
| Modus | Dry Hotlap |
| Wetter/Uhrzeit | Trocken, Uhrzeit TBD |
| Track Grip | Optimum/Fast, Annahme |
| Luft-/Streckentemperatur | TBD |
| Reifentyp | `TYRES=1`, aus lokaler Baseline uebernommen |
| Tankmenge | `5 L` |
| Eingabegeraet | Wheel, Annahme |
| Fahrhilfen | Factory/Server-Default, TBD |

## Quellenstatus

| Quelle | Status | Nutzung |
| --- | --- | --- |
| [dry-baseline.md](dry-baseline.md) | uebernommen | Stabilitaetsbasis und Screenshot-Gear-Werte |
| [red-bull-ring-gp.md](../../../tracks/assetto-corsa/red-bull-ring-gp.md) | uebernommen | Track-Fokus: T1/T3/T4-Traktion, T4-Bremsstabilitaet, Sektor-3-Aero |
| Lokale AC-Datei `content/cars/tatuusfa1/ui/ui_car.json` | geprueft | Fahrzeugdaten: `198bhp`, `230Nm`, `455kg`, `230+km/h` |
| https://steamcommunity.com/sharedfiles/filedetails/?id=2231125504 | uebernommen | Allgemeine Setup-Wirklogik |

## Setup-Werte

| Bereich | Wert |
| --- | --- |
| Aero | Front Wing `6`, Rear Wing `5` |
| Alignment | Camber LF/RF `-3.3`, LR/RR `-2.2`; Toe LF/RF `5`, LR/RR `7` |
| Dampers | Bump HF/LR/RR `23`; Fast Bump HF/LR/RR `30`; Rebound HF/LR/RR `16`; Fast Rebound HF/LR/RR `14` |
| Drivetrain | Diff Power `50`, Diff Coast `50` |
| Gears | 1st `14/33` (`94 km/h`), 2nd `18/35` (`115 km/h`), 3rd `18/28` (`143 km/h`), 4th `21/27` (`173 km/h`), 5th `20/22` (`202 km/h`), 6th `26/24` (`242 km/h`) |
| Suspension | Front ARB `27`, Rear ARB `4`; Spring HF `82`, LR/RR `94`; Rod Length HF `20`, LR/RR `17` |
| Suspension Adv. | Packer Range LF/RF `30`, LR/RR `59` |
| Brakes | Brake Power `100`, Front Bias `53` |
| Tyres | LF/RF/LR/RR Cold Pressure `17`, Tyre Set `1` |
| Fuel | `5 L` |

## Gears im Spiel

| Gang | Ratio im Spiel | Max Speed |
| --- | --- | ---: |
| 1st Gear | `14/33` | `94 km/h` |
| 2nd Gear | `18/35` | `115 km/h` |
| 3rd Gear | `18/28` | `143 km/h` |
| 4th Gear | `21/27` | `173 km/h` |
| 5th Gear | `20/22` | `202 km/h` |
| 6th Gear | `26/24` | `242 km/h` |

Wenn du vor T3 oder T4 in den Begrenzer kommst, zuerst 6th Gear eine Stufe laenger testen. Wenn T1/T3-Ausgang zu traege ist, 2nd/3rd Gear eine Stufe kuerzer testen.

## Assetto-Corsa-INI-Werte

```ini
[ARB_FRONT]
VALUE=27

[ARB_REAR]
VALUE=4

[BRAKE_POWER_MULT]
VALUE=100

[CAMBER_LF]
VALUE=-33

[CAMBER_LR]
VALUE=-22

[CAMBER_RF]
VALUE=-33

[CAMBER_RR]
VALUE=-22

[CAR]
MODEL=tatuusfa1

[DAMP_BUMP_HF]
VALUE=23

[DAMP_BUMP_LR]
VALUE=23

[DAMP_BUMP_RR]
VALUE=23

[DAMP_FAST_BUMP_HF]
VALUE=30

[DAMP_FAST_BUMP_LR]
VALUE=30

[DAMP_FAST_BUMP_RR]
VALUE=30

[DAMP_FAST_REBOUND_HF]
VALUE=14

[DAMP_FAST_REBOUND_LR]
VALUE=14

[DAMP_FAST_REBOUND_RR]
VALUE=14

[DAMP_REBOUND_HF]
VALUE=16

[DAMP_REBOUND_LR]
VALUE=16

[DAMP_REBOUND_RR]
VALUE=16

[DIFF_COAST]
VALUE=50

[DIFF_POWER]
VALUE=50

[FRONT_BIAS]
VALUE=53

[FUEL]
VALUE=5

[INTERNAL_GEAR_2]
VALUE=1

[INTERNAL_GEAR_3]
VALUE=2

[INTERNAL_GEAR_4]
VALUE=4

[INTERNAL_GEAR_5]
VALUE=7

[INTERNAL_GEAR_6]
VALUE=10

[INTERNAL_GEAR_7]
VALUE=14

[PACKER_RANGE_LF]
VALUE=30

[PACKER_RANGE_LR]
VALUE=59

[PACKER_RANGE_RF]
VALUE=30

[PACKER_RANGE_RR]
VALUE=59

[PRESSURE_LF]
VALUE=17

[PRESSURE_LR]
VALUE=17

[PRESSURE_RF]
VALUE=17

[PRESSURE_RR]
VALUE=17

[ROD_LENGTH_HF]
VALUE=20

[ROD_LENGTH_LR]
VALUE=17

[ROD_LENGTH_RR]
VALUE=17

[SPRING_RATE_HF]
VALUE=82

[SPRING_RATE_LR]
VALUE=94

[SPRING_RATE_RR]
VALUE=94

[TOE_OUT_LF]
VALUE=5

[TOE_OUT_LR]
VALUE=7

[TOE_OUT_RF]
VALUE=5

[TOE_OUT_RR]
VALUE=7

[TYRES]
VALUE=1

[WING_1]
VALUE=6

[WING_2]
VALUE=5
```

## Ziel

Eine schnelle trockene Runde mit mehr Rotation als die Baseline. Prioritaet: T1 und T3 sauber rausbeschleunigen, T4 mit kontrollierter Rotation treffen und Sektor 3 ohne Untersteuern durchziehen.

## Verhalten

- Einlenken: Schaerfer durch Front Wing `6`, Front Toe `5`, Front ARB `27` und Diff Coast `50`.
- Kurvenmitte: Mehr Rotation durch Rear ARB `4` und geringeren Rear Wing.
- Traktion: Diff Power `50` gibt deutlich mehr Vortrieb bergauf, braucht aber sauberes Gas aus T1/T3.
- Bremsstabilitaet: Bias `53` ist hotlap-orientiert; T4 kann damit lebendiger werden.
- Kerbs/Bodenwellen: Fast Bump `30` laesst Exit-Kerbs besser arbeiten, ohne die Plattform komplett weich zu machen.
- Reifen: Druck bleibt bei `17`, bis heisse Werte vorliegen; bei Ueberhitzen zuerst Fahrstil/Toe pruefen.

## Aenderungen & Wirkung

| Aenderung | Grund | Wirkung |
| --- | --- | --- |
| Fuel `20 -> 5` | Hotlap statt Stint. | Weniger Gewicht, besseres Bremsen und Einlenken. |
| Front Wing `5 -> 6`, Rear Wing `6 -> 5` | Mehr Front und weniger Drag/Heckruhe fuer Rotation. | Schneller in Sektor 3 und mehr Topspeed; Heck wird empfindlicher. |
| Diff Coast `90 -> 50` | Der Tatuus erlaubt nur `10/50/90`; `50` gibt deutlich mehr Rotation als die stabile Baseline. | Besseres Eindrehen in T3/T4; bei Trailbrake-Uebersteuern wieder `90`. |
| Diff Power `10 -> 50` | Der Tatuus erlaubt nur `10/50/90`; `50` gibt mehr Vortrieb aus den bergauf Beschleunigungszonen. | Bessere Traktion bei sauberem Gas; bei Wheelspin zurueck auf `10`. |
| Front ARB `28 -> 27`, Rear ARB `2 -> 4` | Rotation erhoehen, Front-Grip nicht verlieren. | Weniger Untersteuern; kann ueber Kerbs nervoeser werden. |
| Front Bias `54 -> 53` | Spaeteres Bremsen und mehr Rotation. | Mehr Pace in T3/T4, aber weniger Sicherheitsreserve bei Rear-Lockups. |
| Front Camber `-3.2 -> -3.3`, Rear Camber `-2.1 -> -2.2` | Mehr Grip fuer schnelle Kurven. | Besserer Halt in Sektor 3; Temperaturbild pruefen. |
| Front Toe `4 -> 5`, Rear Toe `8 -> 7` | Schaerferes Einlenken und weniger Heck-Scrub. | Direkter, aber weniger stabil am Ausgang. |
| Fast Bump `31 -> 30`, Rebound `15 -> 16` | Kerbs tolerieren, Plattform nach Lastwechseln schneller beruhigen. | Bessere Exit-Kerb-Nutzung; bei Springen Fast Bump wieder `31-32`. |

## Feintuning

| Symptom | Anpassung |
| --- | --- |
| Heck kommt beim Bremsen in T4 | Front Bias `53 -> 54` oder Diff Coast `50 -> 90` |
| Wheelspin aus T1/T3 | Diff Power `50 -> 10`, Rear ARB `4 -> 3` oder sanftere Gasannahme |
| Untersteuern in Sektor 3 | Front Wing `6 -> 7` oder Front ARB `27 -> 26` |
| Zu wenig Topspeed | Rear Wing `5 -> 4`; nur wenn Sektor 3 stabil bleibt |
| Front-Lockups | Front Bias `53 -> 52` oder Brake Power `100 -> 98` |
| Auto springt ueber Exit-Kerbs | Fast Bump `30 -> 29` oder Rear ARB `4 -> 3` |
| Reifen bauen nach 2 Runden ab | Toe LF/RF `5 -> 4`, Rear Toe `7 -> 8`, Druck nach Hot-Pressure-Daten korrigieren |

## Testergebnis

| Runde/Stint | Zeit | Reifenalter/Sprit | Notiz |
| --- | --- | --- | --- |
| Hotlap-Test | TBD | `5 L`, Reifen TBD | Outlap + 3 Pushlaps; beste Runde und Hot Pressures notieren. |
| Vergleich gegen `dry-baseline.md` | TBD | gleiche Bedingungen | Delta in T1/T3 Exit, T4-Bremsen und Sektor 3 pruefen. |

## Annahmen / Datenqualitaet

- Hotlap-Werte sind eine fachliche Ableitung aus Baseline und Trackcharakter, noch keine gefahrene Meta.
- Gear-Werte sind aus deinem AC-Setupscreen/Screenshot uebernommen.
- Reifendrucke bleiben bei `17`, bis heisse Druecke und Temperaturbild gemessen wurden.
- `WING_1` wird als Front Wing und `WING_2` als Rear Wing behandelt; im Setupscreen pruefen.
