# Repository Guidelines

## Projektzweck

Dieses Repository dient zum Sammeln, Strukturieren und Weiterentwickeln von Racing-Setups fuer Racing-Simulatoren. Es ist kein Coding-Projekt. Der Schwerpunkt liegt auf nachvollziehbarer Dokumentation: welche Simulation genutzt wird, welche Strecke gefahren wird, wie ein Setup aufgebaut ist und warum bestimmte Aenderungen vorgenommen wurden.

## Projektstruktur & Inhalte

Alle fachlichen Informationen liegen in `docs/`. Die Struktur soll nach Simulator, Fahrzeugklasse, Strecke und Setup-Typ wachsen.

Empfohlene Struktur:

- `docs/simulations/` fuer Grundlagen zu einzelnen Simulatoren, z. B. Physik, Reifenmodell, Wetter, Setup-Menues.
- `docs/tracks/` fuer Streckenprofile, Bremspunkte, Kerbs, Hoehenunterschiede und typische Balance-Probleme.
- `docs/setups/` fuer konkrete Setups, geordnet nach Simulator, Fahrzeug, Strecke und Bedingungen.
- `docs/shared/` fuer allgemeine Setup-Prinzipien, die nicht an eine einzelne Simulation gebunden sind.
- `docs/notes/` fuer Testprotokolle, Vergleiche und offene Fragen.

Beispiel: `docs/setups/acc/gt3/spa-francorchamps/dry-baseline.md`.

## Setup-Dokumentation

Jedes Setup sollte kurz erklaeren, fuer welchen Kontext es gedacht ist: Simulator, Version, Fahrzeug, Strecke, Wetter, Track-Temperatur, Reifentyp, Tankmenge und Ziel, z. B. Qualifying, Rennen, Langstrecke oder Einsteiger-Stabilitaet.

Beschreibe Aenderungen immer mit Wirkung und Grund. Beispiel: `Frontstabi weicher: mehr Rotation beim Einlenken, aber weniger Stabilitaet in schnellen Richtungswechseln.`

## Track-Dokumentation

Track-Dokumente sollen praktisch nutzbar sein. Halte fest, welche Kurven setup-relevant sind, wo das Auto ueber Kerbs stabil bleiben muss, wo Traktion wichtig ist und welche Sektoren besonders auf Aero, Fahrwerk oder Differential reagieren.

Nutze klare Abschnittsnamen wie `Bremszonen`, `Kerbs`, `Traktion`, `Aero-Balance` und `Setup-Hinweise`.

## Benennung & Stil

Verwende `kebab-case` fuer Dateinamen, z. B. `nuerburgring-gp.md` oder `dry-race-stable.md`. Schreibe direkt, knapp und reproduzierbar. Zahlenwerte gehoeren in Tabellen oder kurze Listen. Vermeide unklare Aussagen wie "fuehlt sich besser an"; beschreibe stattdessen das konkrete Verhalten des Autos.

## Qualitaet & Vergleichbarkeit

Notiere Testbedingungen, Rundenzeiten, Reifenalter und subjektives Fahrgefuehl getrennt. Markiere unsichere Annahmen klar. Wenn ein Setup auf einem anderen Setup basiert, verlinke oder nenne die Ausgangsdatei.

## Agent-Spezifische Hinweise

Keine Build-, Test- oder Code-Tools einfuehren. Aendere nur Dokumentation und halte neue Strukturen nachvollziehbar. Wenn Informationen fehlen, dokumentiere die Annahme statt sie als Fakt darzustellen.
