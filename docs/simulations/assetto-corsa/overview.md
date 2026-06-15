# Assetto Corsa - Simulation Overview

## Zweck

Diese Datei sammelt Grundinformationen zu Assetto Corsa als Setup-Kontext. Assetto Corsa wird hier nicht wie ein Einheitsfahrzeug-Spiel behandelt: Setup-Optionen, Wertebereiche und sinnvolle Zielwerte haengen stark vom Fahrzeug, der Physikdatei und dem Track ab.

## Quellenstand

Quelle: https://steamcommunity.com/sharedfiles/filedetails/?id=2231125504

Auswertung am 2026-06-15. Die Steam-Seite zeigt den Guide `Beginner Setup Guide` fuer Assetto Corsa von `nachedel`; die Seite weist zugleich darauf hin, dass der Community-Eintrag entfernt wurde beziehungsweise als inkompatibel markiert ist. Die Inhalte werden deshalb nur als allgemeine Setup-Grundlagen und Troubleshooting-Hinweise genutzt, nicht als feste Meta.

## Dokumentationslogik

- Assetto-Corsa-Setups muessen immer Fahrzeug und Track/Layout nennen.
- Wertebereiche sind fahrzeugspezifisch; keine globalen Min/Max erfinden.
- Setup-Optionen koennen je Fahrzeug fehlen oder anders benannt sein.
- Mod-Fahrzeuge koennen andere Physik, andere Setup-Range und andere Reifendaten haben.
- Fahrhilfen, Reifenmodell, Track Grip und Temperaturen sind fuer Vergleichbarkeit wichtig.

## Zu dokumentieren

- Spielversion und Content: Kunos-Original oder Mod
- Fahrzeug, Klasse, Antriebskonzept und Setup-Datei-Kontext
- Strecke und Layout
- Session-Typ: Hotlap, Qualifying, Race, Drift oder Training
- Wetter, Uhrzeit, Track Grip, Luft-/Streckentemperatur
- Reifenmischung, Reifendrucke kalt/heiss und Zieltemperaturen, falls bekannt
- Spritlast und Damage/Tyre-Wear-Multiplikatoren
- Eingabegeraet, Fahrhilfen und Force-Feedback-Auffaelligkeiten

## Dateiablage

Assetto Corsa speichert Setups lokal typischerweise unter:

```text
Documents/Assetto Corsa/setups/<car>/<track>/
```

Diese Repo-Dokumentation speichert nachvollziehbare Setup-Notizen getrennt davon unter:

```text
docs/setups/assetto-corsa/<track>/<car>/<setup-name>.md
```

## Offene Punkte

- Welche Assetto-Corsa-Version und welcher Content Manager / CSP-Stand werden als Referenz genutzt?
- Welche Fahrzeuge sollen zuerst dokumentiert werden?
- Welche Tracks/Layout-Namen sollen als kanonische Repo-Namen gelten?
- Gibt es Telemetrie- oder Motec-Daten, die fuer Temperatur- und Druckfenster genutzt werden duerfen?
