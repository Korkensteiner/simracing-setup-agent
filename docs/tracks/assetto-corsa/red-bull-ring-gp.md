# Red Bull Ring - GP

## Kontext

| Feld | Wert |
| --- | --- |
| Simulation | Assetto Corsa |
| Track/Layout | Red Bull Ring GP / `ks_red_bull_ring/layout_gp` |
| Kunos/Mod | Kunos, Red Pack DLC |
| Mod-Version | Kunos-Original, lokale Installation |
| Referenzfahrzeuge | Tatuus FA01, Formula/Single Seater |

## Charakter

- Downforce-Level: mittel bis niedrig; lange Vollgaspassagen erzwingen Drag-Kompromiss, Sektor 3 braucht aber Frontvertrauen.
- Reifenbelastung: mittel; kurze Runde, viele harte Brems-/Beschleunigungsphasen, linksseitige Belastung durch mehrere Rechtskurven.
- Topspeed-Relevanz: hoch; Start/Ziel, T1-T3 und T3-T4 sind entscheidend.
- Traktions-Relevanz: hoch; T1, T3 und T4 bestimmen die Rundenzeit stark.
- Kerb-Nutzung: wichtig, aber Track Limits und Exit-Kerbs nicht aggressiv ueberfahren.
- Bodenwellen/Kompressionen: Hoehenunterschiede und harte Bremszonen belasten Pitch-Stabilitaet.

## Bremszonen

T1 ist bergauf und verleitet zu spaetem Bremsen; der Exit ist wichtiger als der letzte Meter am Eingang. T3 ist die wichtigste Ueberhol- und Bremszone, ebenfalls bergauf, aber mit starkem Traktionsfokus am Ausgang. T4 ist downhill und dadurch leichter zu ueberfahren; hier braucht das Auto mehr Bremsstabilitaet als maximale Rotation.

## Kerbs & Bodenwellen

Exit-Kerbs in T1, T3 und Sektor 3 sind fuer Rundenzeit nutzbar, koennen aber das leichte Formelauto beim Beschleunigen versetzen. Das Setup soll schnelle Kerbkontakte tolerieren, ohne die Plattform so weich zu machen, dass Sektor 3 schwammig wird.

## Traktion

Die kritischen Traktionspunkte sind T1, T3 und T4. Zu viel Diff-Sperre oder zu steife Hinterachse erzeugt Wheelspin; zu wenig Sperre kostet Vortrieb bergauf. Gasannahme und rear ARB sind hier wichtiger als reine Spitzenrotation.

## Aero-Balance

Der Red Bull Ring belohnt niedrigen Drag, aber der Tatuus FA01 braucht genug Heckruhe fuer schnelle Richtungswechsel und die Zielkurven. Eine leicht topspeed-orientierte Front mit stabilem Heck ist fuer eine erste Basis sinnvoller als ein aggressives Low-Downforce-Setup.

## Reifen & Temperaturen

Kalte Druecke nur als Startwert behandeln. Heisse Druecke und Innen/Mitte/Aussen-Temperaturen nach mindestens drei fliegenden Runden pruefen. Wenn die Front im Sektor 3 schiebt, zuerst Frontdruck/Frontfluegel pruefen, nicht sofort die Hinterachse nervoes machen.

## Setup-Hinweise

- Hotlap: Frontfluegel und Diff Coast schrittweise aggressiver machen, wenn T4 stabil bleibt.
- Rennen: Brake Bias stabiler, rear ARB niedrig halten und Reifendruecke ueber Stintdaten validieren.
- Road Cars: mehr Kerb- und Bremsstabilitaet, weniger aggressive Toe-/Camber-Werte.
- GT: Topspeed gegen Traktion aus T1/T3 abwaegen; ABS-Lockup-Balance separat pruefen.
- Formula/Prototype: Plattformstabilitaet und Aero-Vertrauen fuer Sektor 3 priorisieren.
- Controller/Wheel: Controller braucht weniger aggressive Front und mehr Diff-/Heckruhe am Ausgang.

## Quellen

- Lokale Assetto-Corsa-Installation: `content/tracks/ks_red_bull_ring/ui/layout_gp/ui_track.json`, Laenge `4326`, Breite `12`, Richtung `clockwise`, Pitboxes `24`.
- Lokale Assetto-Corsa-Installation: `content/tracks/ks_red_bull_ring/layout_gp/data/surfaces.ini`, Hauptasphalt-Friction `0.995`, Kerbs `0.95`.
- https://en.wikipedia.org/wiki/Red_Bull_Ring
- https://de.wikipedia.org/wiki/Red_Bull_Ring
- docs/tracks/f1-25/austria-red-bull-ring.md
