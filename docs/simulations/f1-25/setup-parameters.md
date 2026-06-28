# F1 25 - Setup Parameters

## Purpose

This file describes the setup structure in F1 25, the documented value ranges, and how changes should be noted.

Source for structure and value ranges: https://www.f1laps.com/f1-25/setups/australia/meta/

## Value Ranges

| Area | Parameter | Min | Max | Unit |
| --- | --- | ---: | ---: | --- |
| Aerodynamics | Front Wing | 0 | 50 | steps |
| Aerodynamics | Rear Wing | 0 | 50 | steps |
| Transmission | Differential On Throttle | 10 | 100 | % |
| Transmission | Differential Off Throttle | 10 | 100 | % |
| Suspension Geometry | Front Camber | -3.50 | -2.50 | degrees |
| Suspension Geometry | Rear Camber | -2.20 | -0.70 | degrees |
| Suspension Geometry | Front Toe | 0.00 | 0.50 | degrees |
| Suspension Geometry | Rear Toe | 0.00 | 0.50 | degrees |
| Suspension | Front Suspension | 1 | 41 | steps |
| Suspension | Rear Suspension | 1 | 41 | steps |
| Suspension | Front Anti-Roll Bar | 1 | 21 | steps |
| Suspension | Rear Anti-Roll Bar | 1 | 21 | steps |
| Suspension | Front Ride Height | 10 | 40 | steps |
| Suspension | Rear Ride Height | 40 | 100 | steps |
| Brakes | Brake Pressure | 80 | 100 | % |
| Brakes | Front Brake Bias | 50 | 70 | % |
| Tyres | Front Tyre Pressure | 22.5 | 29.5 | psi |
| Tyres | Rear Tyre Pressure | 20.5 | 26.5 | psi |

## Documentation Rule

Do not just enter values. Every relevant change should state reason and effect, for example:

```text
Rear wing +2: more stability in fast corners, but less top speed on long straights.
```

When comparing setups, always note session, weather, controller/wheel, assists, and tyre age. A Time Trial setup can be too aggressive for races.
