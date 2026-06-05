# F1 25 - Setup Guide Key Essences

## Quellen

- https://traxion.gg/f1-25-setup-guide/
- https://simracingsetup.com/ea-sports-f1/f1-25-how-to-create-the-perfect-car-setup/

## F1-25-spezifische Essenz

Die Guides bestaetigen die F1Laps-Stichprobe: F1 25 belohnt aktuell eher aggressive Time-Trial-nahe Werte. Das ist nicht zwingend realistisch, aber fuer Pace relevant.

## Aktuelle F1-25-Meta

- Aero: Meist mehr Frontfluegel als Heckfluegel. Low-Drag-Strecken wie Monza und Spa brauchen sehr wenig Fluegel; Monaco, Hungary und Singapore sehr viel.
- Differential: Fuer maximale Pace wird On-throttle oft sehr hoch bis `100%` gefahren. Wer am Ausgang snappt oder Wheelspin bekommt, sollte den Wert senken.
- Off-throttle: Niedrige Werte helfen Rotation am Eingang, hoehere Werte beruhigen das Auto beim Lupfen und Bremsen.
- Geometrie: Maximale negative Camber-Werte und minimale Toe-Werte sind in F1 25 stark verbreitet. Mehr Toe kann Stabilitaet/Reaktion bringen, kostet aber Temperatur, Verschleiss und Topspeed.
- Suspension: F1 25 beguenstigt sehr steife Front und sehr weiches Heck. Das passt zur F1Laps-Auswertung, muss fuer Rennen aber auf Kerbs und Reifenalter geprueft werden.
- Anti-Roll Bars: Viele schnelle Setups nutzen relativ weiche Front-ARB und steife Rear-ARB, um Rotation zu erzeugen. Bei instabilem Heck rear ARB reduzieren.
- Ride Height: Niedrig fahren, aber Scraping vermeiden. Als grobe F1-25-Baseline passen etwa `20` vorne und `45` hinten, danach streckenspezifisch anpassen.
- Bremsen: `100%` Brake Pressure ist schnell, aber nur sinnvoll, wenn keine haeufigen Lockups entstehen. Brake Bias um `53-55%` ist ein stabiler Startpunkt.
- Reifen: F1 25 belohnt laut Guides haeufig hohe Druecke, obwohl das nicht universell fuer andere Sims gilt. Fuer Rennen trotzdem Temperaturen und Verschleiss pruefen.

## Setup-Erstellung fuer F1 25

Ein sinnvoller Ablauf:

1. In Practice statt Time Trial testen, wenn ein Rennsetup entstehen soll.
2. Mit gleicher Reifenmischung und vergleichbaren Bedingungen fahren.
3. Erst Baseline-Stint fahren und Temperatur/Fahrverhalten notieren.
4. Aero und Reifendruck grob festlegen.
5. Suspension, ARBs und Ride Height fuer Kerbs, Rotation und Stabilitaet anpassen.
6. Geometrie nur fein aendern.
7. Differential und Reifendruecke am Ende nachjustieren.

## Time Trial in Race-Setup umwandeln

Ein Time-Trial-Setup ist oft zu aggressiv fuer Rennen. Fuer Race-Use:

- Aero nicht blind uebernehmen; Topspeed, Verkehr und DRS-Rennen beachten.
- On-throttle-Diff senken, wenn Traktion oder Reifenverschleiss problematisch sind.
- Off-throttle-Diff erhoehen, wenn das Auto beim Lupfen oder Trail-Braking nervoes wird.
- Suspension etwas weicher und weniger extrem machen, wenn Kerbs, Reifenalter oder Spritlast Probleme erzeugen.
- Ride-Height-Rake reduzieren, wenn das Auto bei Topspeed oder im Bremsen instabil wird.
- Reifendruecke ueber Stint-Temperaturen validieren, nicht nur ueber Hotlap-Pace.

## Diagnose fuer F1 25

| Problem | Erste F1-25-Anpassung |
| --- | --- |
| Untersteuern in schnellen Kurven | Frontfluegel erhoehen oder Heckfluegel leicht senken |
| Uebersteuern am Ausgang | On-throttle-Diff senken oder rear ARB weicher |
| Instabil beim Lupfen | Off-throttle-Diff erhoehen |
| Zu wenig Topspeed | Heckfluegel senken, Scraping pruefen, Toe niedrig halten |
| Lockups vorne | Brake Bias etwas nach hinten oder Druck senken |
| Hinterreifen sterben im Rennen | On-throttle-Diff senken, rear ARB weicher, Gasannahme pruefen |
