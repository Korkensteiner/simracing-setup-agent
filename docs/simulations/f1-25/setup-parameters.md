# F1 25 - Setup Parameters

## Zweck

Diese Datei beschreibt die Setup-Struktur in F1 25, die dokumentierten Wertebereiche und wie Aenderungen notiert werden sollen.

Quelle fuer Struktur und Wertebereiche: https://www.f1laps.com/f1-25/setups/australia/meta/

## Wertebereiche

| Bereich | Parameter | Min | Max | Einheit |
| --- | --- | ---: | ---: | --- |
| Aerodynamik | Front Wing | 0 | 50 | Stufen |
| Aerodynamik | Rear Wing | 0 | 50 | Stufen |
| Transmission | Differential On Throttle | 10 | 100 | % |
| Transmission | Differential Off Throttle | 10 | 100 | % |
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
| Tyres | Front Tyre Pressure | 22.5 | 29.5 | psi |
| Tyres | Rear Tyre Pressure | 20.5 | 26.5 | psi |

## Dokumentationsregel

Nicht nur Werte eintragen. Jede relevante Aenderung soll Grund und Wirkung nennen, zum Beispiel:

```text
Heckfluegel +2: mehr Stabilitaet in schnellen Kurven, aber weniger Topspeed auf langen Geraden.
```

Bei Setup-Vergleichen immer Session, Wetter, Controller/Wheel, Fahrhilfen und Reifenalter mitnotieren. Ein Time-Trial-Setup kann fuer Rennen zu aggressiv sein.
