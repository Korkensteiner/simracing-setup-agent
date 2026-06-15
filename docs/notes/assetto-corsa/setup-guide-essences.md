# Assetto Corsa - Setup Guide Key Essences

## Quellen

- https://steamcommunity.com/sharedfiles/filedetails/?id=2231125504
- docs/shared/setup-principles.md

## Kernaussage

Assetto-Corsa-Setups sollen zuerst Stabilitaet, Traktion und reproduzierbares Fahrverhalten herstellen. Maximale Rundenzeit entsteht danach durch kontrollierte Balance-Arbeit an Aero, Differential, Reifen, Bremsen und Fahrwerk.

## Prioritaeten

- Primaer: Kurvenausgangsgrip maximieren, ohne das Auto auf dem restlichen Track langsamer zu machen.
- Sekundaer: Kurveneingangs-Balance optimieren, ohne Traktion am Ausgang zu zerstoeren.
- Fahrerbezug: Ein theoretisch schnelles Setup ist wertlos, wenn der Fahrer ihm nicht vertraut.

## Parameter-Essenzen

- Aero: Mehr Frontabtrieb reduziert Medium-/Highspeed-Untersteuern, kostet aber Drag. Mehr Heckabtrieb stabilisiert, kostet Topspeed.
- Camber: Mehr negativer Sturz kann Seitenfuehrung und Turn-in verbessern, reduziert aber longitudinalen Grip beim Bremsen/Beschleunigen und kann Temperaturen erhoehen.
- Toe: Toe ist wirksam, aber vorzeichenkritisch. Immer pruefen, wie Assetto Corsa beziehungsweise das Fahrzeug den Wert darstellt.
- Dampers: Bump/Rebound steuern Reaktion auf Lastwechsel und Bodenwellen; zu hart wird nervoes, zu weich wird traege.
- Diff Power: Mehr Sperre kann Vortrieb verbessern, kann bei zu viel Gas aber beide angetriebenen Raeder ueberfordern.
- Diff Coast: Mehr Sperre stabilisiert beim Bremsen/Coasten, kann aber Einlenk-Untersteuern erzeugen.
- Diff Preload: Hohe Werte koennen Stabilitaet und Traktion geben, aber das Auto auch eng und drehunwillig machen.
- Gears: Kuerzere Uebersetzung verbessert Beschleunigung, laengere Uebersetzung Topspeed und Drehzahlreserve.
- Springs/ARB: Steifer macht direkter, weicher macht verzeihender; Wirkung haengt stark von Fahrzeuggeometrie und Strecke ab.
- Ride Height: Nur tiefer fahren, wenn das Auto nicht aufsetzt und die Aero-Plattform stabil bleibt.
- Brakes: Brake Bias so weit nach hinten wie stabil moeglich; Rear-Lockups haben Vorrang vor theoretischem Bremsweg.
- Tyres: Kaltdrucke nur ueber heisse Druecke, Temperaturen und Stintlange bewerten.

## Troubleshooting-Ableitungen

| Problem | Erste Anpassungen |
| --- | --- |
| Kontrollverlust beim Bremsen | Brake Bias nach vorne, Daempfung/Heckstabilitaet pruefen. |
| Front-Lockups | Brake Bias nach hinten oder Brake Power reduzieren. |
| Rear-Lockups | Brake Bias nach vorne, Diff Coast sperrender testen. |
| Untersteuern beim Einlenken | Frontdruck pruefen, Front ARB weicher, Front-Toe/Toe-out pruefen, Diff Coast oeffnen. |
| Uebersteuern beim Einlenken | Rear Pressure pruefen, Front ARB steifer, Front-Toe weniger aggressiv, Heck stabilisieren. |
| Lift-Off-Oversteer | Diff Coast oder Preload erhoehen. |
| Untersteuern am Ausgang | Rear ARB steifer, Diff Power sperrender, rear Springs steifer testen. |
| Uebersteuern am Ausgang | Rear ARB weicher, Diff Power offener, rear Springs weicher testen. |
| Reifen ueberhitzen | Druckfenster pruefen, Toe reduzieren, Sliding reduzieren. |
| Reifen bleiben kalt | Druck senken oder mehr mechanische Belastung/Toe testen. |
| Zu wenig Topspeed | Wings reduzieren, Toe reduzieren, Reifendruck und Gear Ratio pruefen. |

## Arbeitsregel

Jede Assetto-Corsa-Setupnotiz trennt `Quelle`, `Ableitung`, `Annahme` und `Testergebnis`. Exakte Werte aus Community-Guides werden nicht uebernommen, wenn Fahrzeug, Strecke, Bedingungen und Version fehlen.
