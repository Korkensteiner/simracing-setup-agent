# F1 26 - Setup Parameters

## Zweck

Diese Datei beschreibt die Setup-Struktur fuer F1 26. Da F1 26 setupseitig wie F1 25 behandelt wird, werden die bekannten Wertebereiche uebernommen. F1Laps zeigt in den Detailseiten Reifendrucke pro Ecke; deshalb werden sie hier getrennt dokumentiert.

Quellen:

- https://www.f1laps.com/f1-26/setups/australia/meta/
- https://www.f1laps.com/f1-25/setups/australia/meta/

## Wertebereiche

| Bereich | Parameter | Min | Max | Einheit |
| --- | --- | ---: | ---: | --- |
| Aerodynamik | Front Wing | 0 | 50 | Stufen |
| Aerodynamik | Rear Wing | 0 | 50 | Stufen |
| Transmission | Differential Adjustment On Throttle | 10 | 100 | % |
| Transmission | Differential Adjustment Off Throttle | 10 | 100 | % |
| Transmission | Engine Braking | 0 | 100 | % |
| Suspension Geometry | Front Camber | -3.50 | -2.50 | Grad |
| Suspension Geometry | Rear Camber | -2.20 | -0.70 | Grad |
| Suspension Geometry | Front Toe | 0.00 | 0.50 | Grad |
| Suspension Geometry | Rear Toe | 0.00 | 0.50 | Grad |
| Suspension | Front Suspension | 1 | 41 | Stufen |
| Suspension | Rear Suspension | 1 | 41 | Stufen |
| Suspension | Front Anti-Roll Bar | 1 | 21 | Stufen |
| Suspension | Rear Anti-Roll Bar | 1 | 21 | Stufen |
| Suspension | Front Ride Height | 10 | 40 | Stufen |
| Suspension | Rear Ride Height | 40 | 100 | Stufen |
| Brakes | Brake Pressure | 80 | 100 | % |
| Brakes | Front Brake Bias | 50 | 70 | % |
| Tyres | Front Right Tyre Pressure | 22.5 | 29.5 | psi |
| Tyres | Front Left Tyre Pressure | 22.5 | 29.5 | psi |
| Tyres | Rear Right Tyre Pressure | 20.5 | 26.5 | psi |
| Tyres | Rear Left Tyre Pressure | 20.5 | 26.5 | psi |

## F1Laps Australia Meta-Setup

F1Laps' F1-26-Australia-Dry-Meta am 2026-06-25:

| Bereich | Werte |
| --- | --- |
| Aerodynamik | Front `37`, Rear `25` |
| Transmission | On Throttle `85%`, Off Throttle `35%`, Engine Braking `50%` |
| Geometry | Front Camber `-3.50`, Rear Camber `-2.00`, Front Toe `0.00`, Rear Toe `0.10` |
| Suspension | Front Suspension `39`, Rear Suspension `10`, Front ARB `3`, Rear ARB `11` |
| Ride Height | Front `22`, Rear `46` |
| Brakes | Pressure `100%`, Bias `56%` |
| Tyres | Front `28.50 psi`, Rear `21.50 psi` |

## Dokumentationsregel

F1-26-Setups muessen immer Fahrzeug/Team und Equal-Performance-Status enthalten. Bei unterschiedlichen Autos kann derselbe Track andere Fluegel-, Ride-Height- oder Traktionswerte brauchen.
