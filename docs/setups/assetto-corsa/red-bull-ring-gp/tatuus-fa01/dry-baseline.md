# Red Bull Ring GP - Tatuus FA01 - Dry Baseline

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
| Modus | Dry Baseline fuer Practice/kurzen Race-Stint |
| Wetter/Uhrzeit | Trocken, Uhrzeit TBD |
| Track Grip | TBD; Startannahme: Optimum/Fast |
| Luft-/Streckentemperatur | TBD |
| Reifentyp | `TYRES=1`, aus lokaler Baseline uebernommen |
| Tankmenge | `20 L`, Annahme fuer kurzen Stint |
| Eingabegeraet | Wheel, Annahme |
| Fahrhilfen | Factory/Server-Default, TBD |

## Quellenstatus

| Quelle | Status | Nutzung |
| --- | --- | --- |
| Lokale AC-Datei `content/cars/tatuusfa1/ui/ui_car.json` | geprueft | Fahrzeugdaten: `198bhp`, `230Nm`, `455kg`, `230+km/h`, RWD/Single-Seater-Kontext |
| Lokale AC-Datei `Documents/Assetto Corsa/setups/tatuusfa1/generic/last.ini` | uebernommen | Primaere Wertebasis; keine vorhandene Red-Bull-Ring-Tatuus-Datei gefunden |
| Lokale AC-Datei `content/tracks/ks_red_bull_ring/ui/layout_gp/ui_track.json` | geprueft | Trackdaten: GP-Layout, `4326 m`, `12 m`, clockwise |
| `docs/tracks/assetto-corsa/red-bull-ring-gp.md` | uebernommen | Track-Fokus: Topspeed, T1/T3/T4-Traktion, T4-Bremsstabilitaet, Sektor-3-Aero |
| https://steamcommunity.com/sharedfiles/filedetails/?id=2231125504 | uebernommen | Allgemeine Setup-Wirklogik fuer Aero, Diff, Bremsen, Reifen und Fahrwerk |

## Setup-Werte

| Bereich | Wert |
| --- | --- |
| Aero | Front Wing `5`, Rear Wing `6` |
| Alignment | Camber LF/RF `-3.2`, LR/RR `-2.1`; Toe LF/RF `4`, LR/RR `8` |
| Dampers | Bump HF/LR/RR `23`; Fast Bump HF/LR/RR `31`; Rebound HF/LR/RR `15`; Fast Rebound HF/LR/RR `14` |
| Drivetrain | Diff Power `20`, Diff Coast `80` |
| Gears | 1st `14/33` (`94 km/h`), 2nd `18/35` (`115 km/h`), 3rd `18/28` (`143 km/h`), 4th `21/27` (`173 km/h`), 5th `20/22` (`202 km/h`), 6th `26/24` (`242 km/h`) |
| Suspension | Front ARB `28`, Rear ARB `2`; Spring HF `80`, LR/RR `94`; Rod Length HF `20`, LR/RR `17` |
| Suspension Adv. | Packer Range LF/RF `30`, LR/RR `59` |
| Brakes | Brake Power `100`, Front Bias `54` |
| Tyres | LF/RF/LR/RR Cold Pressure `17`, Tyre Set `1` |
| Fuel | `20 L` |

## Gears im Spiel

Die Gangwerte hier sind die sichtbaren Werte aus dem Assetto-Corsa-Setupscreen. Die `INTERNAL_GEAR_*`-Werte im INI-Block weiter unten sind nur technische Auswahl-Indizes und nicht zur manuellen Eingabe gedacht.

| Gang | Ratio im Spiel | Max Speed |
| --- | --- | ---: |
| 1st Gear | `14/33` | `94 km/h` |
| 2nd Gear | `18/35` | `115 km/h` |
| 3rd Gear | `18/28` | `143 km/h` |
| 4th Gear | `21/27` | `173 km/h` |
| 5th Gear | `20/22` | `202 km/h` |
| 6th Gear | `26/24` | `242 km/h` |

Praxisregel fuer Red Bull Ring: Wenn du vor T3 oder T4 in den Begrenzer kommst, zuerst 6th Gear laenger stellen. Wenn der Wagen aus T1/T3 zu traege beschleunigt, 2nd/3rd Gear eine Stufe kuerzer testen. Danach immer die neue sichtbare Ratio und Max-Speed-Anzeige dokumentieren.

## Assetto-Corsa-INI-Werte

```ini
[ARB_FRONT]
VALUE=28

[ARB_REAR]
VALUE=2

[BRAKE_POWER_MULT]
VALUE=100

[CAMBER_LF]
VALUE=-32

[CAMBER_LR]
VALUE=-21

[CAMBER_RF]
VALUE=-32

[CAMBER_RR]
VALUE=-21

[CAR]
MODEL=tatuusfa1

[DAMP_BUMP_HF]
VALUE=23

[DAMP_BUMP_LR]
VALUE=23

[DAMP_BUMP_RR]
VALUE=23

[DAMP_FAST_BUMP_HF]
VALUE=31

[DAMP_FAST_BUMP_LR]
VALUE=31

[DAMP_FAST_BUMP_RR]
VALUE=31

[DAMP_FAST_REBOUND_HF]
VALUE=14

[DAMP_FAST_REBOUND_LR]
VALUE=14

[DAMP_FAST_REBOUND_RR]
VALUE=14

[DAMP_REBOUND_HF]
VALUE=15

[DAMP_REBOUND_LR]
VALUE=15

[DAMP_REBOUND_RR]
VALUE=15

[DIFF_COAST]
VALUE=80

[DIFF_POWER]
VALUE=20

[FRONT_BIAS]
VALUE=54

[FUEL]
VALUE=20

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
VALUE=80

[SPRING_RATE_LR]
VALUE=94

[SPRING_RATE_RR]
VALUE=94

[TOE_OUT_LF]
VALUE=4

[TOE_OUT_LR]
VALUE=8

[TOE_OUT_RF]
VALUE=4

[TOE_OUT_RR]
VALUE=8

[TYRES]
VALUE=1

[WING_1]
VALUE=5

[WING_2]
VALUE=6
```

## Ziel

Stabile trockene Red-Bull-Ring-Basis fuer den Tatuus FA01: guter Topspeed auf den langen Geraden, saubere Traktion aus T1/T3/T4 und genug Heckruhe fuer die schnelle zweite Haelfte der Runde. Das Setup ist bewusst nicht maximal aggressiv, sondern als validierbare erste Basis gedacht.

## Verhalten

- Einlenken: Etwas weniger Frontfluegel und Front-Toe als die lokale Baseline, dadurch ruhiger auf den Geraden und beim harten Bremsen.
- Kurvenmitte: Front ARB leicht weicher und Rear ARB minimal aktiver, damit das Auto in T3/T4 und Sektor 3 besser rotiert.
- Traktion: Diff Power hoeher als Baseline fuer besseren Vortrieb bergauf; Rear ARB bleibt niedrig, um Wheelspin nicht zu provozieren.
- Bremsstabilitaet: Front Bias `54` und Diff Coast `80` geben mehr Sicherheit fuer T3/T4 als ein reines Hotlap-Setup.
- Kerbs/Bodenwellen: Fast Bump minimal weicher als Baseline, damit Exit-Kerbs das Auto weniger versetzen.
- Reifenverschleiss/Temperatur: Cold Pressure bleibt bei `17`, bis heisse Druecke und Temperaturbild gemessen sind.

## Aenderungen & Wirkung

| Aenderung | Grund | Wirkung |
| --- | --- | --- |
| Front Wing `6 -> 5`, Rear Wing `6 -> 6` | Red Bull Ring braucht Topspeed, aber der Tatuus darf in Sektor 3 nicht lose werden. | Weniger Drag und ruhigere Front; bei Untersteuern in Sektor 3 wieder Front Wing `6` testen. |
| Front ARB `30 -> 28` | Mehr mechanische Frontarbeit in T3/T4 und Zielkurven. | Besserer Kurveneingang, weniger Schieben; kann bei schnellen Richtungswechseln minimal weicher wirken. |
| Rear ARB `0 -> 2` | Etwas mehr Rotation ohne die Traktion komplett zu opfern. | Auto dreht williger in T3/T4; bei Wheelspin wieder `1` oder `0`. |
| Diff Power `10 -> 20` | Baseline ist sehr offen; bergauf aus T1/T3 braucht der Tatuus mehr Vortrieb. | Bessere Beschleunigung, aber mehr Risiko fuer Power-Oversteer bei zu fruehem Vollgas. |
| Diff Coast `90 -> 80` | T3/T4 brauchen Rotation beim Einlenken, T4 bleibt aber downhill kritisch. | Weniger Einlenk-Untersteuern; wenn Heck beim Trailbraking kommt, zurueck auf `85-90`. |
| Front Bias `53 -> 54` | T4 ist bergab und instabiler als T1/T3. | Mehr Bremsruhe; bei Front-Lockups wieder `53`. |
| Front Toe `5 -> 4` | Lange Geraden und kurze Runde bestrafen unnoetigen Scrub. | Etwas mehr Topspeed und weniger Fronttemperatur; weniger aggressives Initial-Einlenken. |
| Front Camber `-3.1 -> -3.2`, Rear Camber `-2.2 -> -2.1` | Front fuer Sektor 3 staerken, Hinterachse fuer Traktion schonen. | Mehr Frontgriff, stabilere Hinterreifen am Ausgang; per Temperaturbild validieren. |
| Fast Bump `32 -> 31` | Exit-Kerbs in T1/T3 und Sektor 3 sollen weniger stoeren. | Etwas mehr Kerbtoleranz; bei schwammigem Verhalten wieder `32`. |
| Fuel `30 -> 20` | Kurzer Test-/Practice-Stint statt schwerer Race-Baseline. | Vergleichbare 5-8 Runden ohne zu schwere Anfangsphase. |

## Feintuning

| Symptom | Anpassung |
| --- | --- |
| Untersteuern in Sektor 3 | Front Wing `5 -> 6` oder Front ARB `28 -> 27`; nur eine Aenderung testen. |
| Zu wenig Topspeed vor T3/T4 | Front Wing `5 -> 4`; wenn Sektor 3 instabil wird, wieder `5`. |
| Wheelspin aus T1/T3 | Diff Power `20 -> 15` oder Rear ARB `2 -> 1`; danach Rear Pressure/Temperaturen pruefen. |
| Heck kommt beim Bremsen in T4 | Front Bias `54 -> 55` oder Diff Coast `80 -> 85`. |
| Front-Lockups T3/T4 | Front Bias `54 -> 53` oder Brake Power `100 -> 98`. |
| Auto wirkt in schnellen Kurven nervoes | Rear Wing `6 -> 7` oder Rear Camber `-2.1 -> -2.2`. |
| Reifen werden zu heiss | Toe vorn `4 -> 3`, Sliding reduzieren, Cold Pressure nach heissen Druecken korrigieren. |

## Testergebnis

| Runde/Stint | Zeit | Reifenalter/Sprit | Notiz |
| --- | --- | --- | --- |
| Baseline-Test | TBD | `20 L`, Reifen TBD | 5 gezeitete Runden fahren; Hot Pressures und I/M/O-Temperaturen notieren. |
| Vergleich gegen `generic/last.ini` | TBD | gleiche Bedingungen | Pruefen: Topspeed vor T3/T4, T4-Bremsruhe, Exit T1/T3, Sektor-3-Balance. |

## Annahmen / Datenqualitaet

- Harte Fahrzeugdaten stammen aus der lokalen Kunos-UI-Datei; exakte Setup-Ranges aus `data.acd` wurden nicht entpackt.
- Die Werte sind eine dokumentierte Fahrbasis aus lokaler `last.ini` plus Track-Ableitung, keine gefahrene Meta.
- Gear-Werte im sichtbaren Setup sind aus dem AC-Setupscreen/Screenshot uebernommen. Die `INTERNAL_GEAR_*`-Zeilen im INI-Block sind nur technische Importwerte aus Assetto Corsa.
- `WING_1` wird als Front Wing und `WING_2` als Rear Wing behandelt; im Setupscreen pruefen.
- Reifendrucke bleiben bewusst auf Baseline, bis heisse Druecke vorliegen.
- Eingabegeraet, Assists, Track Grip und Temperaturen sind `TBD` und muessen fuer Vergleichbarkeit nachgetragen werden.
