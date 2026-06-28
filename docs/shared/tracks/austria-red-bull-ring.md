# Red Bull Ring

## Scope

Reusable circuit profile for simulator-independent track knowledge. Keep game-specific setup values, physics assumptions, and calendar context in the simulation-specific track files.

## Layout Notes

- 4.318 km layout with 10 turns and major elevation change.
- The lap is built around uphill acceleration/braking into T1 and T3, then downhill braking toward T4.
- Short lap distance magnifies small errors, especially exits leading onto full-throttle sections.

## Cross-Sim Setup Implication

- traction and braking stability must survive kerb use without giving away sector 3 front confidence.

## Sources

- [Red Bull Ring](https://en.wikipedia.org/wiki/Red_Bull_Ring), evaluated for reusable track geometry, straights, corners, and layout character.
