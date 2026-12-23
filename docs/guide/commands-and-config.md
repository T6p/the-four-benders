# Commands and config

## Commands anyone can use

| Command | What it does |
|---|---|
| `/avatar master <player>` | ask a player to be your master for your next element |
| `/avatar master accept\|decline <student>` | answer a student's request |
| `/avatar teach accept\|decline <teacher>` | answer an offer to learn a form |
| `/avatar trial accept\|later` | answer a master's offer of a trial |
| `/avatar teach use\|keep` | put a learned form on its key, or keep your own |
| `/avatar school [name <name> \| close]` | name at least two of your forms as a school, or close it |
| `/avatar look packs auto\|always\|never` | draw fire, air and bent water the way shader packs can show them: `auto` while a shader pack is on |
| `/avatar look shake <0-2>` | screen shake from impacts |

The `look` commands only change your own client. How fire, air, ice and bent water look is set in `avatar-client.toml`.

## Operator commands (permission level 2)

| Command | What it does |
|---|---|
| `/avatar element <earth\|water\|fire\|air\|none> [players]` | set a player's element |
| `/avatar subonly <sub-bending> [players] [fresh]` · `subonly off [players]` · `subonly of <player>` | make someone a bender of one sub-bending alone (a bloodbender who bends no water, a lightningbender with no flame): see below |
| `/avatar basic learn\|forget <player> <basic\|all>` · `basic list <player>` | manage someone's basics (`earth.pull`, …) |
| `/avatar train <basic>` | start a training drill |
| `/avatar reborn [players]` | start a new life: a new birth, practice cleared |
| `/avatar mastery [max \| reset \| set <element\|stance\|all> <0-1>]` | view or set mastery (the mastery card) |
| `/avatar affinity [<player> [here \| reset \| set <affinity> <0-1>]]` | view or set affinities |
| `/avatar stance none\|<stance>` | set your stance |
| `/avatar trial start <pillar\|endure\|douse\|light\|clash\|leaf\|candles>` · `trial reset` | have the nearest master of your element set a trial now · forget your passed trials |
| `/avatar trait give\|take <players> <trait>` · `trait list [player]` | give or take traits (styles, flight, blue fire) |
| `/avatar cycle [learn <element> \| avatar \| reset \| wake \| mend \| lose \| restore]` | Avatar cycle controls; `lose` takes your bending as energybending does, `restore` gives it back |
| `/avatar chi full` · `chi endless on\|off` · `chi max <1-100000>` | fill chi, endless chi, or everyone's full chi |
| `/avatar npc <element> <novice\|adept\|master> [teacher\|resident]` | spawn a bender NPC where you look |
| `/avatar arena start\|stop\|status` · `arena add <entity> <red\|blue>` · `arena round <red\|blue\|draw>` | run, stop or look at the nearest pro-bending match; put a player or creature on a side; end the round for a side (for testing). See [The arena](arena.md) |
| `/avatar comet [start [minutes] \| stop]` | start, stop or check the comet |
| `/avatar comet in <days>` · `comet party` | have the comet come in that many days (its warnings told as their days come) · gather a war party near you now |
| `/avatar eclipse [solar\|lunar [minutes] \| stop]` | start, stop or check an eclipse |
| `/avatar built clear \| practice <0-1>` | wipe or set practice on builder moves |
| `/avatar clear [radius]` | remove every physics body and bent water and lava nearby (default 64 blocks) |
| `/avatar flow on\|off\|where\|stats\|…` | the world-water engine |
| `/avatar spirit` | how things stand: who is across, the portals, the solstice |
| `/avatar spirit enter [spirit\|body] [players]` · `leave [players]` | send someone into the Spirit World, in spirit or in the body; bring them back |
| `/avatar spirit go <place>` | stand before one of its places (`tree`, `gate`, `koh`, `hei_bai`, `tea`, `peak`, `fog`, `library`, `north_portal`, `south_portal`) |
| `/avatar spirit solstice [start\|stop]` · `portals open\|shut` | the solstice now; open or shut the spirit portals |
| `/avatar spirit convergence [start\|in <days>\|cancel\|won\|held\|lost\|passed]` | the Harmonic Convergence: how things stand, or set them |
| `/avatar spirit heart <-1..1>` · `face [players]` | how calm your heart is there; give back a face Koh took |
| `/avatar turtle [status]` · `go [blocks]` · `here` · `remove` | where the lion turtles swim; go to the nearest one, that far before its face; call one to the deep sea before you; take the nearest one out of the world |
| `/avatar library [status \| forgive \| sink \| seeker]` | what the owl remembers; forgive, sink the one you are at, send a fox |
| `/avatar lag on\|off` · `probe [radius]` | lag log and body probe, written to the server log |

### One sub-bending alone
Nothing in play makes someone a bloodbender who cannot bend water; `/avatar subonly` does. `<sub-bending>` is `lava`, `metal`, `healing`, `plants`, `blood`, `lightning`, `combustion` or `spirit`.

- They are always in that stance, and every key that is the element's own does nothing. Lava and metal are bent with earth's hands, so those keys work, on lava or on metal only.
- They practise and grow in that one art: its mastery decides their chi, force and cost, as the element's does for everyone else. They can go all the way, from nothing to a master, on that art's own moves. They start where they stand in it, or from nothing with `fresh` at the end (`/avatar subonly blood fresh`). `/avatar mastery` shows how far they have come, and `/avatar mastery set <stance> <0-1>` moves them along.
- The element's own gifts (soft landings, running on water and the like) are not theirs, and no master teaches them another element. The moon, the sun, the comet and chi-blocking work on them as on any bender of that element.
- It stays with them through death. `/avatar subonly off` gives the whole element back, with what they had practised of it. Giving them an element or a new life ends it too.

## The settings page
**Mods → The Four Benders → Config** opens a parchment page with the settings people ask for first.

- **Yours**: only this game's own look and speed. Screen shake, fire in pixels or smooth and its colours, smoke, how see-through air is, how much your own gust thins round the crosshair, white water, lights from fire, and how finely bent water is drawn (turn it down if big water fights are slow).
- **The world**: the same for everyone on it. Whether bending changes the land, whether torn ground heals and after how long, how many days the planets take to meet once the Avatar has set the dark spirit free, what its two spirits are called, whether Dai Li, Equalists and assassins roam, whether lion turtles swim the seas, and how bender NPCs fight: *Gently* (half the harm, slower), *As made*, or *Hard* (faster and tougher, but never hitting harder than a player with the same move).
- On a server this tab shows the server's settings. **Operators can change them from here**, for everyone at once; for all others it is locked.
- **As it was made** puts the open tab back (click twice). **Every setting...** opens the plain list of everything in both files below.

## Config files
The mod writes two files into your `config` folder the first time it starts:

- **`avatar-client.toml`**: how things look to you. Each player has their own.
- **`avatar-common.toml`**: the server's rules and the numbers for every move. On a server, the server's copy is the one that counts.

Every option in the files has a comment and a range. These are the ones most people look for.

### Client (`avatar-client.toml`)

| Section | Option | Default | What it does |
|---|---|---|---|
| `[water]` | `waterPower` | 4 | unused (the water power meter is gone) |
| `[water]` | `waterVanillaLook` | true | bent water looks like vanilla water |
| `[water]` | `smoothWater` | true | vanilla water eases between levels |
| `[water]` | `waterShader` | false | the water shader look |
| `[stances]` | `stanceTapTicks` | 6 | how short a Left Alt tap must be to go back to your plain element |
| `[water]` | `waterWhite` | true | small foam streaks where bent water rushes |
| `[water]` | `waterFrameBudget` | 66000 | how finely all the bent water in view is drawn together; lower it on a weak PC |
| `[looks]` | `firePixels` | 16 | fire pixel size (0 = smooth fire) |
| `[looks]` | `fireColours` | WARM | fire colour ramp (`CLASSIC`, `WARM`, or `BOLD`) |
| `[looks]` | `blueFireColours` | DEEP | blue fire colour ramp (`DEEP` or `SOUL`) |
| `[looks]` | `fireThroughWater` | 0.75 | how brightly fire shows behind water, stained glass and ice (0-1; 0 hides it) |
| `[looks]` | `fireLights` | true | fire lights nearby blocks and creatures when Sodium Dynamic Lights is installed (tuning: `fireLightLevel` 12, `fireLightHeld` 9, `fireLightCount` 4, `fireLightMerge` 3.0) |
| `[looks]` | `fireSmoke` | true | vanilla smoke rising off bent fire |
| `[looks]` | `airBlue` | true | blue air effects |
| `[looks]` | `airPixels` | true | pixelated vanilla-style air sprites |
| `[looks]` | `airSeeThrough` | 0.4 | how much more see-through bent air is drawn |
| `[looks]` | `shaderFallback` | AUTO | fire, air and bent water drawn so shader packs (Iris) can show them: `AUTO` while a pack is on, `ALWAYS`, `NEVER` |
| `[looks]` | `impactShake` | 1.0 | screen shake from impacts (0-2) |
| `[looks]` | `battleMusic` | 0.8 | how loud the Harmonic Convergence's battle music is (0-1; 0: none); it also follows the game's Jukebox/Note Blocks slider |
| `[looks]` | `airTattoos` | true | airbending tattoos |
| `[ice]` | `iceSpikes` | MIXED | how ice spikes look; each look's cluster (how many small spikes, how far out, how tall) is in its own section under `[ice]` |
| `[combos]` | `comboStrip` | true | the combo strip under the crosshair (and `comboStripSound`) |

### Server (`avatar-common.toml`)

| Section | Option | Default | What it does |
|---|---|---|---|
| `[training]` | `bornAs` | "random" | a newcomer's element: `"random"`, or `"choose"` to pick it in the N menu |
| `[bending]` | `griefing` | true | **off: bending changes no blocks for good** (the master anti-grief switch: it turns off `liftTerrain`, fire spreading, combustion breaking blocks, withering and the rest) |
| `[bending]` | `liftTerrain` | true | off: nobody can tear blocks out of the world |
| `[training]` | `bornBlueFire` | 0.05 | the chance a newborn firebender has blue fire (0: only by `/avatar trait give`) |
| `[fire]` | `blueHeat` | 1.1 | how much harder blue fire hurts (all of a blue-fire bender's flames are blue) |
| `[bending]` | `grabReach` / `holdRange` | 9 / 24 | how far you can grab, and hold matter |
| `[chi]` | `maxChi` / `chiRegen` | 100 / 12 | base chi and refill per second |
| `[limits]` | `mergeBack` | true | resting matter turns back into blocks |
| `[limits]` | `restoreTerrain` | false | on: bent blocks go back to their original holes |
| `[limits]` | `bodiesPerPlayer` / `debrisPerPlayer` | 8 / 32 | caps on each player's physics bodies and debris |
| `[limits]` | `bodyLifetimeSeconds` | 60 | how long a body lives |
| `[water]` | `maxWaterBlocks` | 480 | the most water a bender can take |
| `[flow]` | `engine` | false | the finite-water engine (off: vanilla water) |
| `[performance]` | `waterThreads` | -1 | water worker threads (-1 automatic, 0 = all on the server thread) |
| `[mastery]` | `on` | true | off: everyone bends at full master size and cleanliness |
| `[mastery]` | `scale` | 120000 | how slowly mastery grows (bigger = slower; use all your moves evenly to grow faster) |
| `[growth]` | `on` | true | off: newborn moves start at full size instead of growing gradually from tiny sparks/drops |
| `[cycle]` | `cycleMastery` | 0.6 | mastery needed before learning the next element |
| `[cycle]` | `brokenCycleDays` | 30 | how long a death in the Avatar State breaks the cycle |
| `[trials]` | `on` / `growBetween` | true / 0.1 | master trials, and how much mastery must grow between them |
| `[trials]` | `practice` / `affinityShare` | 1500 / 0.15 | what a passed trial gives: practice (as chi spent) and a share of a begun stance's way |
| `[avatarState]` | `avatarStateSeconds` / `avatarStateRestMinutes` | 30 / 10 | Avatar State length and rest |
| `[sky]` | `cometEveryDays` | 30 | days between comets (0 = only by command) |
| `[sky]` | `cometWarningDays` | 3 | how many days before the comet it is told and seen growing in the sky |
| `[comet]` | `parties` / `raids` / `hide` | true | while the comet is up: war parties gather near players, march on villages near them, and villagers hide |
| `[comet]` | `partyEverySeconds` / `partyChance` | 120 / 0.5 | how often each player may find a war party gathering near them |
| `[comet]` | `redLight` / `redFog` | 0.22 / 0.3 | how red the world's light and fog turn under the comet |
| `[sky]` | `solarEclipseEveryDays` / `lunarEclipseEveryDays` | 20 / 25 | days between eclipses |
| `[creatures]` | `bisonSeats` | 4 | riders on a saddled bison |
| `[skyBison]` | `chanceHay` / `chanceFruit` / `chanceWheat`, `trustPerFeed`, `feedingsMost` | 0.5 / 0.3 / 0.2, 0.2, 5 | taming a sky bison: the first feeding's chance by food, what each feeding by the same feeder adds, and the feeding by which it always trusts; also how often it speaks on the action bar and how long it looks at you |
| `[weapons]` | `tricks` and more | | the boomerang, war fans, throwing knives and the fall roll (see [Weapons](weapons.md)) |
| `[arena]` | `roundSeconds` / `roundsToWin` | 180 / 2 | the pro-bending arena: its size, rounds, pushes and which keys bend inside; `advance` (on) is the advance rule, `npcFill` (on) fills empty places with NPC benders (see [The arena](arena.md)) |
| `[arenaNpcs]` | `rank` | "players" | how good the arena's NPC players are, and where they stand |
| `[redirect]` | `windowTicks` / `againTicks` | 5 / 12 | redirection with perfect timing: how late a press may be, and how soon a miss may be followed |
| `[waterArms]` | `thickLeast` / `thickMost` | | the water arms: thickness, the grab and throw, the grapple and wall climbing |
| `[lionTurtle]` | `count` | 3 | how many lion turtles swim the world's deep oceans (0: none); `nearest` 2000 and `farthest` 7000 are how far from spawn they live, `speed` 0.7 how fast they swim (blocks a second) |
| `[sableBending]` | `enabled` | true | bending moves ships and loose physics blocks (and Create Aeronautics craft when it is installed): wind, water, fire's lift and the raft ride |

Hundreds of per-move numbers follow in the same file, one section per element and stance.
