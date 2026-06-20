# Assetto Corsa - Setup Index

## Zweck

Dieser Bereich enthaelt konkrete Assetto-Corsa-Setups. Jedes Setup muss Fahrzeug und Track/Layout eindeutig nennen, weil Wertebereiche und sinnvolle Aenderungen nicht global sind.

## Empfohlene Struktur

```text
docs/setups/assetto-corsa/
  monza/
    bmw-m3-e30/
      dry-hotlap.md
      dry-race-stable.md
    ferrari-458-gt2/
      dry-race-stable.md
```

## Setup-Verweise

| Track | Fahrzeug | Setup | Status |
| --- | --- | --- | --- |
| Red Bull Ring GP | Tatuus FA01 | [dry-baseline.md](red-bull-ring-gp/tatuus-fa01/dry-baseline.md) | Erste trockene Fahrbasis aus lokaler Tatuus-Baseline plus Track-Ableitung |
| Red Bull Ring GP | Tatuus FA01 | [dry-hotlap.md](red-bull-ring-gp/tatuus-fa01/dry-hotlap.md) | Aggressive trockene Hotlap-Ableitung aus Baseline und Screenshot-Gears |

## Pflichtkontext

Jedes Setup braucht:

- Assetto-Corsa-Version, Content Manager / CSP falls relevant
- Fahrzeug, Klasse, Antriebskonzept und Kunos/Mod-Status
- Track und Layout
- Modus: Hotlap, Qualifying, Race, Drift oder Training
- Wetter, Uhrzeit, Track Grip, Luft-/Streckentemperatur
- Reifenmischung, Kaltdrucke, heisse Druecke und Stintlaenge
- Spritlast
- Eingabegeraet, Fahrhilfen und ABS/TC-Status

## Setup-Ziele

Nutze klare Dateinamen:

- `dry-hotlap.md` fuer eine schnelle Runde
- `dry-race-stable.md` fuer reproduzierbare Rennpace
- `wet-race.md` fuer Regen oder nasse Mod-/CSP-Bedingungen, falls genutzt
- `controller-stable.md` fuer kontrollierbares Fahrverhalten mit Gamepad
- `drift.md` fuer Drift-Setups

## Vergleichbarkeit

Assetto-Corsa-Setups sind nur vergleichbar, wenn Fahrzeug, Reifen, Grip-Level, Temperatur, Spritlast und Track/Layout identisch oder sauber markiert sind. Community-Werte ohne diesen Kontext bleiben `Quelle fehlt` oder `Annahme`.
