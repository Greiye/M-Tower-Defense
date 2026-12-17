# Hold the gate of Eylon

A simple tower defense game set in Eylon, from the Artheria lore (*The Story of Zerith*, the goblin raid). Single HTML file, plain canvas and JavaScript, no assets or build step.

**Play:** open `index.html` in a browser. Works with mouse or touch.

## How it plays
- One fixed road from the goblin stakes to Eylon's lifting gate. The gate has 20 strength.
- 10 waves. Odd waves come by day, even waves by night. Coin from kills and a bonus per cleared wave.
- Pick a defender, tap open forest to build. Tap a defender to upgrade (one upgrade each) or sell (70% back).
- Keys: `1`-`4` pick a defender, `Space` starts the next wave, `Esc` clears the selection.

## Defenders
| Defender | Role | Upgrade |
|---|---|---|
| Elvari archer | Long range; shorter reach at night | Duskglass (more range, no night penalty) |
| Pendulum repeater | Fast light bolts; weak against orc armor | Fine escapement |
| Umbral sentry | Short reach, heavy hits; ×1.6 damage at night | Silkbend blade |
| Gas-mortar | Splash damage plus burning smoke | Heavier shells |

## Raiders
Goblin, green-sick goblin (fast swarms), orc (armored), bugbear (goblins near it run faster), and the one-eared warlord on wave 10. If the warlord reaches the gate, it falls.

## Lore notes
From the lore repo: Eylon, the Elvari and Umbra watch, the composite crafts (pendulum repeater, gas-mortar, duskglass, silkbend blade), the Avoidance Spell's layers, the goblin stakes and the raiders. Filled in for the game: the coin currency, day/night waves, the spell as a slow that weakens 1.5% per wave, the bugbear speed aura, and all numbers. In canon the gate was left open and the raid succeeded; here the watch can hold it.
