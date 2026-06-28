# Shared Track Profiles

This folder contains simulator-independent circuit knowledge: layout character, straights, corner patterns, elevation, banking, and reusable setup implications. Simulation-specific behaviour, setup values, car classes, game physics, and season calendars stay in `docs/tracks/<simulation>/` or `docs/setups/<simulation>/`.

## Track Files

| Track | File |
| --- | --- |
| Yas Marina Circuit | [abu-dhabi-yas-marina.md](abu-dhabi-yas-marina.md) |
| Albert Park Circuit | [australia-albert-park.md](australia-albert-park.md) |
| Red Bull Ring | [austria-red-bull-ring.md](austria-red-bull-ring.md) |
| Baku City Circuit | [azerbaijan-baku.md](azerbaijan-baku.md) |
| Bahrain International Circuit | [bahrain.md](bahrain.md) |
| Circuit de Spa-Francorchamps | [belgium-spa-francorchamps.md](belgium-spa-francorchamps.md) |
| Interlagos Circuit | [brazil-interlagos.md](brazil-interlagos.md) |
| Circuit Gilles Villeneuve | [canada-montreal.md](canada-montreal.md) |
| Shanghai International Circuit | [china-shanghai.md](china-shanghai.md) |
| Silverstone Circuit | [great-britain-silverstone.md](great-britain-silverstone.md) |
| Hungaroring | [hungary-hungaroring.md](hungary-hungaroring.md) |
| Imola Circuit | [italy-imola.md](italy-imola.md) |
| Monza Circuit | [italy-monza.md](italy-monza.md) |
| Suzuka Circuit | [japan-suzuka.md](japan-suzuka.md) |
| Autodromo Hermanos Rodriguez | [mexico-autodromo-hermanos-rodriguez.md](mexico-autodromo-hermanos-rodriguez.md) |
| Circuit de Monaco | [monaco.md](monaco.md) |
| Circuit Zandvoort | [netherlands-zandvoort.md](netherlands-zandvoort.md) |
| Lusail International Circuit | [qatar-losail.md](qatar-losail.md) |
| Jeddah Corniche Circuit | [saudi-arabia-jeddah.md](saudi-arabia-jeddah.md) |
| Marina Bay Street Circuit | [singapore-marina-bay.md](singapore-marina-bay.md) |
| Circuit de Barcelona-Catalunya | [spain-barcelona.md](spain-barcelona.md) |
| Circuit of the Americas | [usa-cota.md](usa-cota.md) |
| Las Vegas Strip Circuit | [usa-las-vegas.md](usa-las-vegas.md) |
| Miami International Autodrome | [usa-miami.md](usa-miami.md) |

## Working Rule

Add shared track facts here once, then link them from each simulator-specific track file. Keep duplicated notes out of simulation folders unless they describe simulator-specific handling, kerb modelling, tyre behaviour, or setup effects.
