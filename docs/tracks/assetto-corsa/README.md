# Assetto Corsa - Track Index

## Zweck

Dieser Bereich enthaelt Assetto-Corsa-Trackdokumentation. Anders als bei F1 muessen Tracknamen hier Layouts und Mod-Versionen sauber unterscheiden, weil derselbe Streckenname mehrere Varianten haben kann.

## Empfohlene Struktur

```text
docs/tracks/assetto-corsa/
  monza.md
  spa-francorchamps.md
  nordschleife-touristenfahrten.md
  <track>-<layout>.md
```

## Track-Verweise

| Track/Layout | Datei | Status |
| --- | --- | --- |
| Red Bull Ring GP | [red-bull-ring-gp.md](red-bull-ring-gp.md) | Kunos-Trackdaten und Setup-Fokus dokumentiert |

## Pflichtkontext

Jede Trackdatei braucht:

- Trackname und Layout
- Kunos-Original oder Mod, inklusive Mod-Version falls bekannt
- Kerbs, Bodenwellen und kritische Kompressionsstellen
- Bremszonen und Ueberhol-/Race-Relevanz
- Traktionszonen und Reifenbelastung
- Aero-/Topspeed-Relevanz
- Besondere Anforderungen fuer Road Cars, GT, Formula oder Prototypes

## Arbeitsregel

Neue Trackdateien nur anlegen, wenn konkrete Trackinformationen vorliegen. Allgemeine Assetto-Corsa-Setupregeln bleiben in `docs/simulations/assetto-corsa/` oder `docs/notes/assetto-corsa/`.
