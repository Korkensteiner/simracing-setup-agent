# F1 26 - Setup Parameters

## Purpose

This file describes the setup structure for F1 26. Because F1 26 is treated setup-wise like F1 25, the known value ranges are carried over. F1Laps shows tyre pressures per corner on detail pages, so they are documented separately here.

Sources:

- https://www.f1laps.com/f1-26/setups/australia/meta/
- https://www.f1laps.com/f1-25/setups/australia/meta/

## Value Ranges

| Area | Parameter | Min | Max | Unit |
| --- | --- | ---: | ---: | --- |
| Aerodynamics | Front Wing | 0 | 50 | steps |
| Aerodynamics | Rear Wing | 0 | 50 | steps |
| Transmission | Differential Adjustment On Throttle | 10 | 100 | % |
| Transmission | Differential Adjustment Off Throttle | 10 | 100 | % |
| Transmission | Engine Braking | 0 | 100 | % |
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
| Tyres | Front Right Tyre Pressure | 22.5 | 29.5 | psi |
| Tyres | Front Left Tyre Pressure | 22.5 | 29.5 | psi |
| Tyres | Rear Right Tyre Pressure | 20.5 | 26.5 | psi |
| Tyres | Rear Left Tyre Pressure | 20.5 | 26.5 | psi |

## F1Laps Australia Meta-Setup

F1Laps' F1 26 Australia dry meta on 2026-06-25:

| Area | Values |
| --- | --- |
| Aerodynamics | Front `37`, Rear `25` |
| Transmission | On Throttle `85%`, Off Throttle `35%`, Engine Braking `50%` |
| Geometry | Front Camber `-3.50`, Rear Camber `-2.00`, Front Toe `0.00`, Rear Toe `0.10` |
| Suspension | Front Suspension `39`, Rear Suspension `10`, Front ARB `3`, Rear ARB `11` |
| Ride Height | Front `22`, Rear `46` |
| Brakes | Pressure `100%`, Bias `56%` |
| Tyres | Front `28.50 psi`, Rear `21.50 psi` |

## Documentation Rule

F1 26 setups must always include vehicle/team and Equal Performance status. With different cars, the same track can need different wing, ride-height, or traction values.
