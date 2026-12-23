# The Agni Kai

The firebenders' duel, as in the show: two firebenders, one court, fire alone. Nobody dies. The one who falls kneels, and the winner chooses whether to spare them or burn them.

**On this page:** [The Agni Brazier](#the-agni-brazier) · [Calling a duel](#calling-a-duel) · [The duel](#the-duel) · [The end](#the-end) · [The burn scar](#the-burn-scar) · [Commands](#commands) · [Config](#config)

## The Agni Brazier

- **Crafting:** iron ingot, coal, iron ingot (top row); iron ingot, gold ingot, iron ingot (middle row); an iron ingot in each bottom corner.
- **Placing it:** set it on the ground. Its court lies in front of it, the way you faced as you placed it: a circle ten blocks out from its middle. Nothing is built; the court is marked by a ring of small flames while the brazier burns.
- It burns while a challenge is open or a duel is on, and goes out after. Broken or taken away, its duel is called off.

## Calling a duel

| You do | What happens |
|---|---|
| **Right click** the brazier, as a firebender | it is lit and an Agni Kai is called. Everyone near reads it in chat. |
| ... with an NPC firebender near the court | that firebender is challenged at once (the one you look at, else the nearest) and answers. A master answers only a challenger whose fire is strong enough; a novice refuses a master. |
| ... with no NPC firebender near | the brazier waits 45 seconds for another firebending player. |
| **Right click** the lit brazier, as another firebender | you answer the challenge, and the duel begins. |
| **Right click** your own lit brazier | you put it out: the challenge is withdrawn. |

Only firebenders can call or answer one (the Avatar too, while bending fire). Not while in a spar with a master, a pro-bending match or a practice. Two players cannot duel where players cannot harm each other (PvP off).

## The duel

1. The two are set at the ends of the court and kneel with their backs turned, five seconds.
2. A bell, and the fight begins.

The rules:

- **Fire alone.** All of firebending counts, lightning and combustion too, and bare hands. A blow with something in the hand does nothing, nor do arrows or anything thrown by hand, and none of the [weapons](weapons.md) work.
- **Only the two can hurt each other.** Nobody else can harm them, and their fire harms nobody else. Creatures that were going for either of them let them be.
- **Nobody dies.** One who falls to a quarter of their health is beaten.
- **Leave the court for three seconds and you lose.** The line over the hotbar tells you to come back in.
- **Bend another element** (the Avatar) and you lose.
- No Avatar State.
- A duel with no end after four minutes is called off: nobody wins.

## The end

The beaten one kneels where they fell and can neither move nor bend. The winner has eight seconds to choose:

| The winner | What happens |
|---|---|
| lands **a blow of fire** on the kneeling one | they are burned, and wear the burn scar from then on (fire that was already in the air as they fell, in the first second, only goes out: nobody is scarred by accident) |
| **bows**: holds **Sneak** for a second | they are spared |
| **right clicks** the brazier | they are spared |
| does nothing | they are spared when the time runs out |

An NPC firebender that wins chooses for itself: one who lives at its nation's home, and every master, spares you. A raider or a soldier of a camp burns you.

After a duel an NPC that fought it leaves you be for two minutes.

Everyone near reads the result on a card in chat, with each player's duels won and lost. They are kept with the world.

## The burn scar

A burn round the left eye, back over the temple to the ear. Everyone sees it on your skin, and on an NPC firebender you burned.

**Spirit water** heals it: a waterbender using it on you makes you whole, the scar with it.

## Commands

| Command | What it does |
|---|---|
| `/avatar agnikai` | your duels won and lost |
| `/avatar agnikai record <player>` | another player's |
| `/avatar agnikai stop` (ops) | every duel within 96 blocks is called off |
| `/avatar agnikai scar <who> <true\|false>` (ops) | gives or takes away the burn scar |

## Config

Section `[agniKai]` of `avatar-common.toml`: the court's size and height, how long a lit brazier waits, the countdown, the time limit, the share of health at which one is beaten, how long the winner has to choose, how long the bow takes, how long one may be out of the court, how near an NPC firebender must be to be challenged, what mastery a master asks and a novice shuns, whether NPCs of no home burn, and the peace after a duel.
