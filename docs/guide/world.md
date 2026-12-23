# The world

**On this page:** [Bender NPCs](#bender-npcs) · [Creatures](#creatures) · [Structures](#structures) · [Items](#items) · [Blocks](#blocks) · [The sky](#the-sky) · [Advancements](#advancements)

## Bender NPCs
There are four kinds: earth-, water-, fire- and airbenders. They **don't spawn naturally**: you meet them in structures, from spawn eggs (Spawn Eggs tab), or from `/avatar npc`. They never despawn when far away; Peaceful only removes the wild ones.

| Rank | Health | Armour | Chi | Reacts to an attack | Aim | Notes |
|---|---|---|---|---|---|---|
| Novice | 20 | 0 | 50 | 25% of the time | rough | stands still, long pauses |
| Adept | 30 | 2 | 80 | 60% | good | circles you |
| Master | 50 | 6 | 260 | 95% | near perfect | circles fast, switches sides, leads a running target |

- They keep their own distance, spot incoming fire, water, gusts, thrown rock and projectiles within 9 blocks, and shield, dodge or wall. They have no cooldowns, only a chi pool.
- Masters have signature moves: a firebender splits your fire as it reaches them and punches the ground into a fire bomb; an airbender raises a tornado round itself that throws back what you throw; a waterbender flings razor rings and closes an ice dome over itself when hurt; an earthbender sends rock slides and closes the earth over itself when hurt.
- A bender who is hit calls nearby benders of the same element to help. Benders of different elements fight each other.
- **Residents and teachers** leave you alone unless attacked.
- **Village customs:** every bender of one element in one area shares a hidden fighting custom (quick, heavy, guarded, close or far). The game never names it; you notice it.
- Their bending stops in their element's eclipse, when chi-blocked, when bloodbent, or when the Avatar takes it (they become a "Former …" bender).
- **Teachers:** right-click a master with an empty hand. Your own element: once you have grown, they set you a [trial](progression.md#master-trials). Your next element on the Avatar cycle: a spar. See [Progression](progression.md#masters).

## Enemies of the show

Three of the show's enemies turn up in the world (config section `factions`; `/avatar faction dai_li|equalists|assassin` sends one to an operator).

- **The Dai Li.** Earthbenders in green robes and wide hats, in pairs, mostly at night, in the Earth Kingdom's lands (plains, meadows, forests, hills, taiga). They throw stone gloves: one that catches you drags you back and cuffs you to the ground for a moment. A pair is led by an adept or a **Dai Li Commander** (a master).
- **The Equalists.** Masked non-benders in squads of three or four, by day or night, in grassland and forest, led by an adept or an **Equalist Lieutenant** (a master). Shock gloves up close (a charged blow is a jolt that holds you a moment and is a chi-blocking jab: enough in a row block your chi), bolas at range, smoke bombs to close in. They leave anyone who bends nothing alone until struck. A beaten one sometimes drops its gloves, a smoke bomb or a bola.
- **The combustion assassin.** A firebender with a third eye who comes by night for strong benders (none in a world's first five days, none for a bender below an adept's mastery), the world's Avatar first. It keeps far off and blasts from its forehead; its forehead glows and whines while it gathers. Hit it then with anything and the blast goes off in its own face and stuns it. One blast never takes more than 60% of your full health.

Roaming groups leave when nobody is near.

## Creatures
**Sky bison.** A great white six-legged bison with a brown arrow from its brow down its back onto its flat beaver tail, horns curving up and back. 80 health, no fall damage. Wild ones live on high peaks, snowy slopes, meadows and groves; two are placed at every Air Temple.
- **Right-click a wild one with an empty hand:** your arm reaches out, it stops and turns its head to you, and now and then the action bar tells you it would trust someone who feeds it.
- **Feed it** hay, an apple or melon slice, or wheat. Each feeding is a chance it comes to trust you: 50% for hay, 30% for an apple or melon, 20% for wheat at first, and 20% more with every feeding by the same person, so by the fifth feeding it always trusts you (another feeder starts again). Smoke means not yet (and now and then a line says it is warming to you); hearts and "The bison trusts you." mean it is yours. Hay heals the most. All of these are in the config (`skyBison`).
- Right-click your bison to climb on: two ride it bareback, four with a saddle (right-click it with a saddle; the action bar reminds you now and then). A wild bison shies away from a saddle. Only the owner steers: **W** walks it on the ground and flies it where you look in the air, **Jump** climbs or takes off, let go and it hangs in the air, **Shift** climbs off.
- The **bison whistle** calls your nearest tamed bison within 160 blocks (from anywhere once bonded).
- Airbenders can bond with it (see [the four teachers](progression.md#the-four-teachers)).

**Badgermoles.** Big hunched brown diggers with a white blaze over the head and back, pale blind eyes and great curved claws. 70 health, armour 6, hit hard (9). Blind; they only fight back when hit. They live in badgermole dens. Music (a goat horn, a note block, or a jukebox within 10 blocks) calms one for 90 seconds; while calm it tunnels through earth, and the tunnel closes after 20 seconds. Hitting it ends the calm.

**Ran and Shaw.** The last dragons, red and blue (both with gold belly plates), some 45 blocks long with great bat-like wings, at the Sun Warrior ruins; they lie coiled in their caves until woken. They can't be harmed; hitting one makes it breathe fire on you. The dance:
1. Right-click the **Eternal Flame** with an empty hand to take a Sun Warriors' Flame.
2. Right-click the **Sun Stone** with the flame. Resting dragons within 48 blocks wake.
3. Follow their dance for 8 seconds. Slip, or go more than 14 blocks from the stone, and you are found unworthy and burned.

Everyone found worthy earns "Found Worthy". A firebender also gets the dragons' fire.

**Tui and La.** The spirit koi circle the spirit pool in the Water Tribe village and can't be harmed. Waterbenders learn the moon's blessing there.

**Past Avatars.** A spirit at an Avatar shrine's altar; once per game day, for 16 seconds.

### The lion turtle
Far out in the **deep ocean**, where no land should be, there is a small island with a forest on it. It is moving.

- **Finding one:** three swim in a world, thousands of blocks from spawn, each round its own waters. A past Avatar can tell an Avatar which way to go, and the map room in [Wan Shi Tong's Library](spirit-world.md#wan-shi-tongs-library) has a table of the open sea: an empty map laid on it shows where the nearest one is now.
- **On its back:** you can walk about while it swims. Nothing breaks its shell, its ground or its trees, and what burns grows back. What you build there stays, and goes where it goes.
- **Meeting it:** swim round to its face and wait. Its eyes open, and a paw lifts you out of the water.
- **What it gives:** an Avatar who knows all four elements and has woken the Avatar State learns **energybending**. Anyone whose bending was taken gets it back. Everyone else gets its breath: four minutes of swimming fast and breathing under water.
- It never fights, and nothing can hurt it. Crouch to step off its paw.

## Structures

| Structure | Where | Inside |
|---|---|---|
| **Air Temple** | jagged, frozen and stony peaks, snowy slopes, groves | air master (teacher), resident adepts and a novice, 2 sky bison, chests |
| **Water Tribe village** | snowy plains, ice spikes, snowy taiga, snowy beach | water master (teacher), residents, the spirit pool with Tui and La, chests |
| **Earth Kingdom fort** | plains, sunflower plains, meadow, savanna | earth master (teacher), residents, chests |
| **Fire Nation temple** | badlands, desert | fire master (teacher), residents, chests |
| **Avatar shrine** | plains, forests, flower and birch forests, meadow, taiga, cherry grove | the Avatar Altar, a chest |
| **Sun Warrior ruins** | jungles | Eternal Flame, Sun Stone, Ran and Shaw, a chest |
| **Badgermole den** | windswept and gravelly hills, forest, stony peaks, meadow | badgermoles, a chest that always has a goat horn |
| **Fire camp** | savanna, plains, desert, badlands | **hostile** fire adept and novices, a chest |
| **Earth outpost** | plains, meadow, forest, windswept hills, taiga | earth adept and novice residents, a chest |
| **Ice huts** | snowy plains, taiga and beach, grove, ice spikes | a water adept resident, a chest |
| **Air ruin** | windswept hills, stony peaks, meadow, grove, snowy slopes | a chest |
| **Dai Li post** | plains, meadow, forest, windswept hills, taiga, stony peaks | under the ground, a hatch among rocks: **hostile** Dai Li agents and their leader, cells, two chests |
| **Wan Shi Tong's Library** | desert | a tower in the sand over a huge buried library, its owl and his foxes: see [The Spirit World](spirit-world.md#wan-shi-tongs-library) |
| **Frozen spirit portal** | snowy plains, ice spikes, snowy taiga | a crown of ice blades round a shut [spirit portal](spirit-world.md#ways-in) |
| **Equalist hideout** | plains, sunflower plains, meadow, savanna, forests | under a lone shack, a hatch in its floor: **hostile** Equalists and a lieutenant, a sparring ring, two chests |

The Library is the rarest (one every ~56 chunks, deserts only), then the four nation homes, the two hideouts and the frozen portals (one every ~44-48 chunks); camps, huts and ruins are common.

**Chest loot:**
- **Nation homes:** Air: glider staff, bread, wool, candles, apples, feathers. Water: water skin, fish, packed ice, prismarine. Earth: cable spool leggings, iron, bread, stone bricks, emeralds. Fire: flint and steel, coal, gold nuggets, blaze powder, porkchops.
- **Shrine:** a golden apple, candles, amethyst and XP bottles.
- **Camps:** supplies (bread, coal, iron nuggets, arrows).
- **Air ruins:** feathers, string, candles.
- **Sun Warrior ruins:** gold, a golden apple, fire charges, blaze powder, cocoa beans.
- **Dai Li post:** iron, emeralds, chains, a cable spool, green froglights; sometimes the Dai Li's teaching scroll.
- **Equalist hideout:** bolas, smoke bombs, shock gloves, copper, redstone, supplies.
- **Badgermole den:** a goat horn, a note block and the music disc "cat", plus supplies.
- Teaching scrolls are rare finds in a few of these chests and some vanilla ones, and move scrolls are common in them: see [Progression > Scrolls](progression.md#scrolls).

## Items

| Item | What it does | How to get it |
|---|---|---|
| **Water Skin** | right-click water to fill it (16 blocks); a waterbender draws from it when no water is near | crafted: string top centre, leather left and right in the middle, leather bottom centre |
| **Glider Staff** | right-click to open or close an airbender's glider; a plain staff for anyone else | Air Temple chests |
| **Cable Spool Leggings** | light armour; in the metal stance, the cable fired by **Right click** held reaches farther | crafted: iron, chain, iron / chain, empty, chain / leather, empty, leather |
| **Boomerang**, **War Fans**, **Throwing Knife** | weapons anyone can use, with tricks for those who bend nothing: see [Weapons](weapons.md) | crafted, and now and then in camp and home chests |
| **Bison Whistle** | calls your nearest tamed bison | crafted (2×2): bone, string / planks |
| **Bending Scroll** | a teaching scroll opens a forbidden or lost art and crumbles; a move scroll shows how one move is done and stays with you | chests |
| **Sun Warriors' Flame** | starts the dragon dance; burns 10 minutes, goes out in water or rain | the Eternal Flame |
| **Spirit Water** | right-click someone: fully healed, effects cleared, fire out. Held: saves you from a killing blow at 50% health. Waterbenders only | blessed waterbenders, a glass bottle at the spirit pool at night, once a night |

## Blocks
- **Avatar Altar**: right-click and stay near it for 3 seconds to wake the Avatar State. Unbreakable.
- **Eternal Flame** and **Sun Stone**: the dragon dance blocks. Unbreakable.
- **Timewood**, **Leaves of Light**, **Spirit Vines** and the three **Spirit Blossoms**: what grows in the Spirit World. Yours to take home if you go there in the body.
- **Library Lamp**, **Owl Mosaic**: the Library's own.
- **Frozen Water** and **Ice**: made by waterbending; fragile, drop nothing, and melt after a while.
- **Vine Pillar**: a temporary block from the plants stance.

## The sky
The sun and moon change how strong fire and water are.

| When | Effect |
|---|---|
| Day | fire ×1.2 |
| Night | fire ×0.85 (masters lose less), water ×1.2 |
| Full moon | water ×1.8 |
| **Sozin's Comet** | fire ×2.5 as strong and ×1.5 as big. Comes every 30 days and stays a day (see below) |
| **Solar eclipse** | no firebending at all for 5 minutes, for players and NPCs. Every 20 days, around midday |
| **Solstice** | the two worlds touch for a day: the spirit portals open, and small spirits wander at night. Every 12 days (see [The solstice](spirit-world.md#the-solstice)) |
| **Lunar eclipse** | no waterbending at all for 5 minutes. Every 25 days, at night (the moon turns red) |

Each event's next date is counted from the end of the last one. Operators can start or stop them with `/avatar comet` and `/avatar eclipse`.

### Sozin's Comet
- **Three days before**, a red star rises low in the south-east and everyone is told. Night after night it grows bigger and
  brighter; a day before, the last word comes: it burns even by day now.
- **While it is in the sky** the world's light turns red, firebenders bend more often and spot you from farther off, and war
  parties of three or four firebenders (led by an adept, sometimes a master) gather out of sight near players, from a fire
  camp if one is near. A party with a village near it marches on the village's bell and fights its villagers; one without
  comes for you. Villagers near players hide indoors as when the bell rings, and the other nations' benders keep near home.
- **When it goes**, its war parties leave, and whoever lived through it from start to end without dying earns
  **Under Sozin's Comet**.

## Advancements
The mod's advancement tab, **The Four Elements**, follows your path:
- **The Element Answers** (bend for the first time), then **Master of the Tides / Stone / Flame / Winds** (reach Master), **Arrows of a Master** (airbending tattoos), **In Perfect Balance** (master all four).
- **A Deeper Art** (take up a stance) and **All the Deeper Arts** (all eight).
- **Where Bending Began**: find one of the first benders' teachers. **Riding the Wind** (ride a sky bison high), **Ear to the Ground** (walk beside a calm badgermole as it digs), **The Last Dragons** (wake Ran and Shaw at the Sun Stone), **Under the Moon** (keep still by the spirit pool at night).
- The teachers' lessons: **A Gentle Giant** (tame a bison), **A Friend for Life** (bison bond), **Seeing Through Stone** (badgermole sense), **Found Worthy** and **Colours of the Flame** (the dragons), **Blessed by the Moon** and **Back from the Brink** (saved by Spirit Water).
- **Pressure Points** and **Stop the Flow** (chi-blocking).
- **The Next Element** (taught by a master after a spar), **Four as One** (become the Avatar), **The Glow Within** (wake the State at an altar), **Every Life at Once** (enter the Avatar State).
- **Voices of the Past** (meet a past Avatar), and a few hidden ones about energybending and who teaches it.
- **He Who Knows Ten Thousand Things** (give the owl something he did not know) and what follows in the Library; **Two Worlds** (cross into the Spirit World) and what waits there, some of it hidden.
- **Under Sozin's Comet** (live through the comet, from the day it comes until it has passed).
