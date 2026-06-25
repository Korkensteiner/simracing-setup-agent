# F1 26 - Setup Index

## Zweck

Dieser Bereich enthaelt konkrete F1-26-Setups. Da F1 26 als F1-25-nahe Basis mit anderen Autos behandelt wird, muss jedes Setup das verwendete Team/Fahrzeug eindeutig nennen.

## Empfohlene Struktur

```text
docs/setups/f1-26/
  generic/
    audi/
      dry-balanced.md
  australia/
    mercedes/
      dry-time-trial.md
      dry-race-stable.md
    ferrari/
      dry-time-trial.md
```

## Pflichtkontext

Jedes Setup braucht:

- Track und Layout
- Team/Fahrzeug
- Equal Performance: ja/nein/unbekannt
- Modus: Time Trial, Qualifying oder Race
- Controller/Wheel und Fahrhilfen
- Wetter, Reifenmischung, Track-Temperatur und Spritlast

## Setup-Ziele

Nutze klare Dateinamen:

- `dry-time-trial.md` fuer Hotlap-Pace
- `dry-race-stable.md` fuer reproduzierbare Rennpace
- `wet-race.md` fuer Regenrennen
- `controller-stable.md` fuer kontrollierbares Fahrverhalten

## Vergleichbarkeit

F1-25-Werte sind nur Startpunkte. Bei F1 26 muessen Fluegel, Differential, Ride Height und Reifendruecke wegen anderer Autos erneut validiert werden.
