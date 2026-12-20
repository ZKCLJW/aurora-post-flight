[![make.fun](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/c/best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/ZKCLJW/aurora-post-flight/rank.svg)](https://make.fun/c/best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/ZKCLJW/aurora-post-flight/reward.svg)](https://make.fun/c/best-flight-game-20261220-1200)

# Aurora Post — a polar night mail run

A complete chase-view flight game for the make.fun "Make the best flight
game" bounty (`best-flight-game-20261220-1200`). The night mail has to cross
a frozen fjord before dawn: thread nine lantern rings strung under the
aurora, mind the katabatic crosswind pouring off the ice cap and your fuel,
then settle the little ski-plane onto the lit ice strip at the far shore.

## Play

Open `game/index.html` in a desktop browser (or serve `game/` with any
static server). No network, no build step, no assets — the aurora curtains,
snow peaks, pine shores, pressure ridges and every gauge are drawn in code,
and the radial-engine hum and ring chimes are synthesised with WebAudio.

- **← → / A D** bank, **↑ ↓ / W S** climb and dive
- **Shift / Control** throttle up and down, **P** pauses
- Rings pay 100 plus a dead-centre bonus, and every third ring in a streak
  pays extra; missing one breaks the streak
- Stall below 74 knots: nose down and add power
- Land on the lantern-lit ice strip slow and gentle — the touchdown is
  graded (FEATHER TOUCH / SMOOTH ON THE ICE / FIRM), with bonuses for fuel
  remaining and rings threaded

The HUD carries airspeed, altitude, fuel and throttle gauges, a compass
tape with heading, a live wind readout, score, ring count and the distance
to the next ring and the ice strip. Title, flight, pause, graded-landing
and crash states are all in the one file; press Space to fly the mail again.

## Hand-in

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts   # writes out/game, out/screenshots, out/dossier.json
```

Node standard library only. Screenshots are real renders of the game's own
code via its `?shot=` scenes (rings / approach / title / landed).
