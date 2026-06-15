# Australia - Dry Time Trial Hotlap

## Kontext

| Feld | Wert |
| --- | --- |
| Simulation | F1 26 |
| Spielversion | TBD |
| Strecke | Australien - Albert Park |
| Fahrzeug/Team | Mercedes |
| Equal Performance | Unbekannt |
| Modus | Time Trial / Hotlap |
| Wetter | Trocken |
| Track-Temperatur | TBD |
| Reifentyp | Soft / Time-Trial-Default, Annahme |
| Tankmenge | Time-Trial-Default, Annahme |
| Fahrhilfe/Controller | Controller laut F1Laps-Top-Eintrag; Fahrhilfen TBD |

## Quellenstatus

| Quelle | Status | Nutzung |
| --- | --- | --- |
| F1Laps Top-Eintrag Australia, Mercedes, Time Trial, `1:16.433` (`https://www.f1laps.com/f1-26/setups/australia/408e29bd-e3e2-48a6-bb74-1d905bc65148/`) | Live geprueft am 2026-06-05 | Primaere Hotlap-Basis |
| F1Laps Australia Meta-Setup (`https://www.f1laps.com/f1-26/setups/australia/meta/`) | Live geprueft am 2026-06-05 | Stabilere Vergleichsbasis |
| `docs/tracks/f1-25/australia-albert-park.md` | F1-25-Track-Carryover | Track-Fokus fuer Aero, Bremsen und Traktion |
| `docs/notes/f1-26/setup-meta-analysis.md` | Fruehe F1-26-Stichprobe | Plausibilitaetscheck |

## Setup-Werte

| Bereich | Wert |
| --- | --- |
| Aerodynamik | Front Wing `42`, Rear Wing `12` |
| Getriebe | On-throttle Differential `85%`, Off-throttle Differential `30%` |
| Fahrwerksgeometrie | Front Camber `-3.50`, Rear Camber `-2.00`, Front Toe `0.00`, Rear Toe `0.10` |
| Aufhaengung | Front Suspension `39`, Rear Suspension `3`, Front Anti-Roll Bar `3`, Rear Anti-Roll Bar `11`, Front Ride Height `20`, Rear Ride Height `45` |
| Bremsen | Brake Pressure `100%`, Front Brake Bias `56%` |
| Reifen | Front Right `28.5 psi`, Front Left `28.5 psi`, Rear Right `21.0 psi`, Rear Left `21.0 psi` |

## Ziel

Aggressive trockene Hotlap-Basis fuer Albert Park mit starkem Frontbiss, hoher Rotation und minimalem Luftwiderstand am Heck. Das Setup priorisiert T1/T2-Anfahrt, T3-Bremszone, schnelle Richtungswechsel T6-T10 und Traktion aus T11/T12 sowie der letzten Kurvenfolge. Es ist nicht als Rennsetup gedacht.

## Verhalten

- Einlenken: Sehr direkt durch `42` Front Wing, `0.00` Front Toe und steife Front Suspension.
- Kurvenmitte: Hohe Rotation durch niedrigen Rear Wing, offenes Off-throttle-Diff und hohe Rear-ARB-Relation.
- Traktion: On-throttle-Diff `85%` gibt starken Vortrieb, kann aus T3, T11/T12 und Sektor 3 Wheelspin erzeugen.
- Bremsstabilitaet: `100%` Brake Pressure mit `56%` Bias ist auf Rundenzeit ausgelegt; bei Front-Lockups Bias auf `55%` oder Pressure auf `99%` senken.
- Reifenverschleiss: Fuer Time Trial zweitrangig; hohe Frontdruecke und starke Vorderachse koennen bei mehreren Versuchen Temperatur aufbauen.

## Aenderungen & Wirkung

| Aenderung | Grund | Wirkung |
| --- | --- | --- |
| Front Wing `25` Meta -> `42` Hotlap | Mehr Frontlast fuer T1, T6-T8 und T9/T10. | Schnelleres Einlenken und mehr Vertrauen in schnellen Passagen; Heck wird empfindlicher. |
| Rear Wing `25` Meta -> `12` Hotlap | Topspeed und Rotation fuer die langen Vollgasanteile priorisieren. | Weniger Drag und freieres Auto; weniger Sicherheitsreserve beim Beschleunigen. |
| On-throttle-Diff `60%` Meta -> `85%` Hotlap | Maximale Traktion/Vortrieb bei sauberem Gasfuss. | Bessere Beschleunigung, aber hoeheres Wheelspin-Risiko bei Controller oder zu fruehem Vollgas. |
| Off-throttle-Diff `40%` Meta -> `30%` Hotlap | Mehr Rotation beim Anbremsen und Einlenken. | Hilft T3 und Sektor 3; kann bei Trailbraking nervoes werden. |
| Front Suspension `37` Meta -> `39`, Rear Suspension `13.5` Meta -> `3` | Direkte Front mit weichem Heck fuer Traktion und Kerbaufnahme. | Starker Richtungswechsel, aber das Heck kann bei Lastwechseln arbeiten. |
| Front ARB `12.5` Meta -> `3`, Rear ARB `8` Meta -> `11` | Mehr mechanische Rotation ohne weiteren Heckfluegelverlust. | Bessere Kurvenrotation; zu viel Lenkwinkel oder Kerbattacke kann Uebersteuern ausloesen. |
| Front Ride Height `24` Meta -> `20`, Rear Ride Height `50` Meta -> `45` | Niedriger Schwerpunkt und weniger Drag fuer TT. | Mehr Pace, aber Bottoming/Scraping auf Kerbs pruefen. |
| Front Pressure `24.2 psi` Meta -> `28.5 psi`, Rear Pressure `21.3 psi` Meta -> `21.0 psi` | Frontreaktion und Rollwiderstand fuer eine schnelle Runde priorisieren, Hecktraktion absichern. | Scharfe Vorderachse; wenn Front ueberhitzt, Frontdruck in `0.2`-Schritten senken. |

## Feintuning

| Symptom | Anpassung |
| --- | --- |
| Heck bricht in T9/T10 oder Sektor 3 aus | Rear Wing `12 -> 14` oder On-throttle-Diff `85 -> 80` |
| Wheelspin am Kurvenausgang | On-throttle-Diff `85 -> 80`, Rear ARB `11 -> 9` oder Rear Pressure `21.0 -> 20.8` |
| Front-Lockups in T1/T3 | Brake Bias `56 -> 55` oder Brake Pressure `100 -> 99` |
| Untersteuern in T6-T8 | Front Wing `42 -> 43` oder Front ARB `3 -> 4` |
| Zu langsam auf den Geraden | Front Wing `42 -> 40`; nur testen, wenn T9/T10 stabil bleibt |
| Auto setzt auf Kerbs auf | Front Ride Height `20 -> 21`, Rear Ride Height `45 -> 46` |

## Testergebnis

| Runde/Stint | Zeit | Reifenalter | Notiz |
| --- | --- | --- | --- |
| F1Laps Top-Eintrag | `1:16.433` | TBD | Mercedes, Time Trial, Controller; Equal Performance und Fahrhilfen unbekannt |
| Eigener Test | TBD | TBD | Setup in gleicher Session, Wetter, Reifen und Eingabegeraet validieren |
