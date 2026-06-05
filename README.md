# Setup Agent

Dieses Repository sammelt Wissen und Dokumentation zum Erstellen, Verstehen und Vergleichen von Racing-Setups fuer Racing-Simulatoren.

Es ist kein Software- oder Coding-Projekt. Ziel ist es, Setup-Arbeit nachvollziehbar zu machen: Welche Simulation wird gefahren, welche Strecke ist relevant, welches Fahrzeug wird genutzt, welche Bedingungen lagen vor und warum wurde ein Setup in eine bestimmte Richtung veraendert?

## Worum es geht

Racing-Setups bestehen aus vielen zusammenhaengenden Bereichen: Reifendruck, Fahrwerk, Stabilisatoren, Aero-Balance, Differential, Bremsbalance, Hoehe, Daempfer und weiteren Parametern. Dieses Repository soll helfen, diese Entscheidungen zu dokumentieren und spaeter gezielt wiederzuverwenden.

Die Dokumentation soll nicht nur Werte sammeln, sondern auch erklaeren, welches Problem ein Setup loest. Zum Beispiel:

- mehr Stabilitaet beim Anbremsen
- bessere Rotation am Kurveneingang
- mehr Traktion am Kurvenausgang
- stabileres Verhalten ueber Kerbs
- Anpassung an hohe oder niedrige Streckentemperaturen

## Struktur

Alle Inhalte liegen im Ordner `docs/`.

Geplante Struktur:

- `.agents/` - Agentenleitfaeden, z. B. der generische Setup Agent.
- `.codex/skills/` - repo-eigene Codex-Skills fuer wiederholbare Setup-Workflows.
- `docs/simulations/` - Informationen zu einzelnen Simulatoren, Physikmodellen, Reifenverhalten und Setup-Menues.
- `docs/tracks/` - Streckenprofile, wichtige Kurven, Kerbs, Bremspunkte und setup-relevante Besonderheiten.
- `docs/setups/` - konkrete Setups nach Simulator, Fahrzeug, Strecke und Bedingungen.
- `docs/shared/` - allgemeine Setup-Prinzipien, die fuer mehrere Simulatoren nutzbar sind.
- `docs/notes/` - Testnotizen, Vergleiche, offene Fragen und Erkenntnisse aus Stints.

Aktuell angelegt sind Dokumentationsbereiche fuer `f1-25` und `f1-26`.

Beispiel fuer eine Setup-Datei:

```text
docs/setups/acc/gt3/spa-francorchamps/dry-race-stable.md
```

## Dokumentationsprinzip

Ein gutes Setup-Dokument beschreibt immer den Kontext:

- Simulator und Version
- Fahrzeug und Klasse
- Strecke und Layout
- Wetter, Track-Temperatur und Grip-Level
- Tankmenge und Reifenalter
- Ziel des Setups, z. B. Qualifying, Rennen, Langstrecke oder Einsteiger-Stabilitaet

Aenderungen sollen mit Wirkung und Grund beschrieben werden. Statt nur Werte zu notieren, soll klar werden, warum ein Wert geaendert wurde und wie sich das Auto danach verhaelt.

## Mitwirken

Neue Dokumente sollten klar benannt und nachvollziehbar strukturiert sein. Dateinamen verwenden `kebab-case`, zum Beispiel `nuerburgring-gp.md` oder `dry-baseline.md`.

Wenn Informationen unsicher sind, sollten sie als Annahme markiert werden. Setup-Werte, Rundenzeiten und subjektives Fahrgefuehl sollten getrennt dokumentiert werden, damit Vergleiche spaeter einfacher sind.
