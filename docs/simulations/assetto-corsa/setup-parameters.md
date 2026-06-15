# Assetto Corsa - Setup Parameters

## Zweck

Diese Datei beschreibt die Setup-Bereiche fuer Assetto Corsa. Anders als bei F1 25/F1 26 gibt es hier keine global einheitlichen Wertebereiche. Jeder exakte Wert muss aus dem konkreten Fahrzeug-Setupscreen, einer Setup-Datei, Telemetrie oder einer dokumentierten Quelle kommen.

Quellen:

- https://steamcommunity.com/sharedfiles/filedetails/?id=2231125504
- docs/shared/setup-principles.md

## Parameterbereiche

| Bereich | Parameter | Wertebereich | Dokumentationsregel |
| --- | --- | --- | --- |
| Aero | Front Wing / Splitter | fahrzeugspezifisch | Wirkung auf Frontabtrieb, Drag und Highspeed-Untersteuern dokumentieren. |
| Aero | Rear Wing | fahrzeugspezifisch | Wirkung auf Heckstabilitaet, Topspeed und Highspeed-Uebersteuern dokumentieren. |
| Alignment | Camber vorn/hinten | fahrzeugspezifisch | Kaltwert, Heissbild und Innen/Mitte/Aussen-Temperaturen trennen. |
| Alignment | Toe vorn/hinten | fahrzeugspezifisch | Vorzeichen im Setupscreen pruefen; Quelle oder Screenshot-Kontext notieren. |
| Dampers | Bump / Rebound | fahrzeugspezifisch | Slow/fast nur dokumentieren, wenn das Fahrzeug diese Trennung bietet. |
| Drivetrain | Diff Power | fahrzeugspezifisch | Antriebskonzept beachten: RWD, FWD, AWD reagieren unterschiedlich. |
| Drivetrain | Diff Coast | fahrzeugspezifisch | Brems-/Einlenkstabilitaet und Rotation getrennt testen. |
| Drivetrain | Diff Preload | fahrzeugspezifisch | Einfluss auf Initialrotation und Traktion nur mit Testnotiz uebernehmen. |
| Gears | Final Drive / einzelne Gaenge | fahrzeugspezifisch | Topspeed am Ende der laengsten Geraden und Drehzahlreserve dokumentieren. |
| Suspension | Spring Rate | fahrzeugspezifisch | Mechanischen Grip, Kerbverhalten, Pitch/Roll und Bottoming notieren. |
| Suspension | Ride Height | fahrzeugspezifisch | Statisch plus Verhalten mit Spritlast, Reifen und Bodenwellen pruefen. |
| Suspension | Anti-Roll Bars | fahrzeugspezifisch | Front/Rear-Balance, Einlenken, Kurvenmitte und Traktion dokumentieren. |
| Suspension Adv. | Travel Range / Bumpstop / Packers | fahrzeugspezifisch | Nur mit Bodenkontakt-/Kerb-/Bottoming-Beobachtung aendern. |
| Brakes | Brake Power | fahrzeugspezifisch | Lockup-Risiko gegen Bremsweg abwaegen. |
| Brakes | Brake Bias | fahrzeugspezifisch | Front- und Rear-Lockups getrennt dokumentieren. |
| Tyres | Cold Pressure | fahrzeug-/reifen-/trackabhaengig | Kalt, heiss und Stintlaenge dokumentieren; keine Zielwerte ohne Quelle. |
| Tyres | Compound | fahrzeugspezifisch | Hotlap/Race und Temperaturfenster getrennt bewerten. |

## Grundwirkungen

| Symptom | Erste moegliche Pruefung | Typische Setup-Richtung |
| --- | --- | --- |
| Untersteuern beim Einlenken | Brake Bias, Frontdruck, Front-Toe, Diff Coast | Mehr Rotation ueber Brake Bias nach hinten, Front direkter oder Diff Coast offener. |
| Uebersteuern beim Einlenken | Brake Bias, Rear-Toe, Diff Coast, Heckdaempfung | Bias nach vorne, Heck stabilisieren oder Diff Coast sperrender. |
| Untersteuern in schnellen Kurven | Aero-Balance und Ride Height | Mehr Front-Aero oder weniger Rear-Aero, wenn Heck stabil bleibt. |
| Uebersteuern in schnellen Kurven | Aero-Balance und Heckplattform | Mehr Rear-Aero oder weniger Front-Aero. |
| Wheelspin am Ausgang | Diff Power, rear ARB, Rear Pressure, Gasannahme | Diff Power reduzieren, Heck weicher/stabiler, Druckfenster pruefen. |
| Front-Lockups | Brake Bias, Brake Power, Frontdruck | Bias nach hinten oder Brake Power reduzieren. |
| Rear-Lockups | Brake Bias, Diff Coast, Heckstabilitaet | Bias nach vorne oder Diff Coast sperrender. |
| Reifen ueberhitzen | Druck, Toe, Sliding, Sturz | Sliding reduzieren, Toe reduzieren, Druckfenster validieren. |
| Zu wenig Topspeed | Aero, Toe, Gear Ratio, Druck | Wings senken, Toe pruefen, laengere Uebersetzung testen. |

## Arbeitsregel

Assetto-Corsa-Werte werden nur fahrzeug- und trackspezifisch dokumentiert. Wenn eine Quelle nur eine allgemeine Richtung beschreibt, wird sie als `Ableitung` markiert; konkrete Zahlen bleiben `TBD`, bis sie im Fahrzeug validiert wurden.
