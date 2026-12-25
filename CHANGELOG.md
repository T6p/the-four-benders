# Changelog

All notable changes to this mod. Versions follow [semantic versioning](https://semver.org): while the
version starts with 0, any release may change controls, configs or saved data.

## 1.0.0

**Requirements:** Minecraft 1.21.1, NeoForge 21.1.228+, Sable 2.0.6, playerAnimator, GeckoLib. **Create: Aeronautics** is optional.
**Multiplayer:** Both the server and all clients must be on `1.0.0` (older clients are rejected at login).

Highlights: the Harmonic Convergence, hail, and a settings page.

### Controls changed
- No move's keys changed.

### Added
- **The Harmonic Convergence.** It only comes if the Avatar starts it. Crouching still inside the Tree of Time in the Spirit World, the Avatar hears Vaatu, who is bound in its roots, and chooses whether to set him free. Then it takes three days: everyone is told, and seven planets draw together in the southern sky. Until they meet, the Avatar can bind him again. On the day itself:
  - both spirit portals stand open to everyone, and all bending is half again as strong;
  - **Vaatu** rises on the plain of the Spirit World, with a beam, lashing arms, darkness that bursts out of the ground, and dark spirits he calls to his side. Each shows before it strikes.
  - Every element that hits him leaves a mark for a few seconds. The more different marks he bears, the harder every blow lands, and all four at once make him reel. One Avatar can do it alone; so can four friends.
  - Hurt, he takes hold of someone with three glowing threads and heals while they hold. Every hit on him snaps one; with the last he reels.
  - Near the end **Raava** stands by the Avatar, heals whoever keeps close to her, burns him with her light, and pushes his own beam back into him.
  - It has its own battle music: a part for each stage of the fight, and one for his end.
  - Only the Avatar can strike the last blow. If they are elsewhere when he is worn down, he gathers himself again: hold him until they are back.
  - Nobody has to fight him. Left alone, he sinks back into the tree when the planets part.
  - The planets, both spirits' light and dark, and all the rest of it show under Iris shader packs too.
- **What it leaves behind.** Win, and the portals stay open, with lights in the night sky and friendly spirits after dark. If the Avatar dies fighting him and nobody beats him in time, the days are dimmer for a while, dark spirits walk by night, and rifts hang open in the land. That passes by itself after five days, or as soon as you have crouched still beside each rift and sewn it shut with light.
- **The Orrery of the Seven**, for everyone who was there when he fell: seven little planets over a stone foot, which draw into line as a convergence nears. Right-click it for the days left.
- **Hail.** Blow wind through bent ice, a friend's or your own, and it tears loose and flies on with the wind as hailstones that sting and chill. Any wind does it to ice that is held, thrown or lying about; an ice wall takes a gathered gust. Shields stop hailstones, and another airbender can blow them back.
- 5 advancements for it, some hidden.
- Settings (section `convergence`): how many days the planets take (0: he cannot be set free), how hard he is, how long the dark lasts, and `darkName` / `lightName` to call the two spirits something else everywhere.
- **A settings page.** Mods, The Four Benders, Config: a parchment scroll with the settings people ask for first. One tab is yours alone (screen shake, fire's look and colours, smoke, how see-through air is, how finely water is drawn); the other is the world's (whether bending changes the land, whether torn ground heals and how fast, how many days the planets take to meet, the two spirits' names, who roams, how hard bender NPCs fight). On a server its operators can change that one from the page; everyone else sees it locked. "Every setting..." opens the full list.
- Operators: `/avatar spirit convergence start|in <days>|cancel|won|held|lost|passed`, or alone to see how things stand.

### Changed
- **Combustion and lightning no longer kill someone at full health in one blow.** From a master, by day, a calm combustion blast now takes about 8 hearts (was 11) and a full bolt about 9 (was 13). Someone held fast, slammed into a wall or with their guard just broken still takes half again as much, and that kills. Servers that had set these two themselves: they are now called `lightningBoltDamage` and `combustionBlastDamage`, so set them again.
- **Three weak water moves hit harder.** From a master: an ice spike about 2 hearts (was 1), the great wave about 3 (was 2), a punch of the water arms about 1.5 (was half a heart or nothing), and both arms at once about 2. Servers that had set the great wave's damage themselves: it is now called `greatWaveDamage`.
- **Players can fight their way out of iron bands.** Turn your view hard, back and forth, and every band on you wears loose sooner, as with bloodbending. You hear them rattle, higher as they give. `bandStruggle` sets how much turning it takes, 0 turns it off.

### Fixed
- A quick punch with the water arms often did nothing, most of all to someone close. The fist lands now.
- Iron bands aimed at someone's legs hit the ground in front of them. They fly to what you aim at now.
- Firebending did nothing at all to spirits: not to dark ones, not to Hei Bai in his rage. It burns them now.
- A gathered gust aimed at a wall climbed and hit more than a block above where you aimed. It goes where you look now.
- **Land claims and spawn protection** held for earth and lava, but some moves slipped past them: fire melted ice and lit or put out candles and campfires, wind blew out lights and pushed wooden doors, trapdoors and gates open, water froze or cooled lava, rocks thrown in from outside stayed there as blocks, combustion could blow holes in it, and metal plates, vine pillars and hardened vines stood up in its air. Every move asks now, for every block it would change.
- Firebender's heat on ice made by bending left real water behind. The ice gives back what was there before.
- Under a shader pack, the light of the spirit portals was three flat strips. It glows as it should now.

## 0.9.0

**Requirements:** Minecraft 1.21.1, NeoForge 21.1.228+, Sable 2.0.6, playerAnimator, GeckoLib. **Create: Aeronautics** is optional.
**Multiplayer:** Both the server and all clients must be on `0.9.0` (older clients are rejected at login).
**Worlds you already have:** The Spirit World and the lion turtles are there from the first start. The Library and the spirit portals only stand in land nobody has visited yet, so travel somewhere new to find them. Back up your world first, as before any big update.

Highlights: the Spirit World, Wan Shi Tong's Library, and an island far out at sea that is not an island. (There was no 0.8.0 release: what was made for it is in here.)

### Controls changed
- No move's keys changed.

### Added
- **The Spirit World.** A world of its own, lit by what you feel: calm, it is bright and its spirits come to you; angry or afraid, its sky goes dark and so do they. Come straight from a fight and it is dark as you arrive; the first time, Iroh tells you how to clear it. Crossed into **in spirit** (your body stays behind, open to harm, and you cannot bend) at an Avatar shrine's altar, or by a practised airbender's meditation, or **in the body** (bending and all) through a spirit portal.
  - **The Tree of Time**, hollow and huge, on the plain between the two portals' lights. Sit still inside it: it fills your chi and calms you, and mends a broken Avatar cycle.
  - **Koh, the Face Stealer**, under a dead tree in the marsh. Talk with him and show nothing: don't move, don't look away, don't strike. Flinch and he has your face, and everyone sees it. Hold out and he gives it back, or tells you where something hidden lies in your own world.
  - **Hei Bai**, a gentle giant until his forest is hurt. **Iroh**, who pours tea that keeps your heart calm. **The dragon bird** of Hai-Riyo Peak, which carries the calm. An old spirit who would like to meditate in peace. **The Fog of Lost Souls**, which the frightened never find the way out of, and who is still in it.
  - **Small spirits** of five kinds, light and dark. While you are calm, one or two keep you company. Dark ones attack: face one, crouch and keep still, and it settles down before you and turns light again. A healer's hands do it faster, spirit water at once.
- **Wan Shi Tong's Library**, under a lone tower in the desert: five floors round a black pit, a hall for each element (one of them burned), a map room, a planetarium that shows when the comet, the eclipses, the full moon and the solstice come, and the great owl himself. Give him something worth knowing and you may read: move scrolls and lost arts from the shelves, maps to the nations' homes. Steal or break anything and he sinks it, with you in it if you are slow. His foxes sometimes lead the way there.
- **The lion turtle.** Far out in the deep ocean swims an island with a forest on it: a few in a world, the nearest some two thousand blocks from spawn. Walk about on its back while it goes its way; nothing breaks its shell, and what you build there goes with it. Swim round to its face and wait, and it opens its eyes, lifts you out of the sea on its paw and speaks. To an Avatar of all four elements, the Avatar State awake, it teaches energybending. It gives anyone their taken bending back, and everyone else its breath for the long way home. It never fights.
- **A map of the open sea**, the fifth table in the Library's map room: an empty map laid on it shows where the nearest lion turtle is now.
- **Frozen spirit portals** in the snowy lands, shut until the Avatar opens them for everyone.
- **The solstice**, one day in every twelve: the portals stand open, every altar takes you across, and at night spirits wander our world.
- 19 advancements for all of it, some hidden.
- Operators: `/avatar spirit enter|leave|go|solstice|portals|heart|face`, `/avatar library status|forgive|sink`, `/avatar turtle go|here|remove`, and `/avatar cycle lose|restore` to take someone's bending as energybending does and give it back.
- **One sub-bending alone** (`/avatar subonly <sub-bending> [players]`, operators only). Makes someone a bender of one art and nothing of its element: a bloodbender who bends no water, a lightningbender with no flame. They are always in that stance, the element's own keys and gifts do nothing, and they grow in that one art, from nothing to a master: its mastery decides their chi and strength. Add `fresh` to start them from nothing. `/avatar subonly off` gives the whole element back. Nothing in play ever makes one.

### Changed
- **Aang** no longer hands out energybending at an altar. He tells the Avatar which way a lion turtle swims, and it teaches it. (Where no lion turtle swims, he still teaches it himself.)
- Bending taken by energybending is no longer lost until the Avatar gives it back: a lion turtle can give it back too.

### Fixed
- A new earthbender's arm stayed stuck out after they lifted a block and let go, even with bending off, until they ran out of chi. It comes down as they let go now, and turning bending off always lowers your arms, whatever you were doing.
- In the healing stance, your arms stayed up after healing everyone round you.
- A new earthbender who jumped again in the air while looking at earth started lifting that block, and it shook there until their chi ran out (a new waterbender's drops did the same). The jump now only kicks up a little of your own element under your feet, and no white puffs for earth.
- Opening a screen or turning bending off with a bending key held could leave your body in its bending stance.
- With the game rule `doMobSpawning` off, Dai Li, Equalists and the combustion assassin still came looking for players. They stay away now; the command and the spawn eggs still bring them.
- A world could stay on "Saving world" for ever if you quit within moments of changing worlds. It is a flaw of the game's own that a nether portal can set off too; it is mended here for every world.

## 0.7.0

**Requirements:** Minecraft 1.21.1, NeoForge 21.1.228+, Sable 2.0.6, playerAnimator, GeckoLib. **Create: Aeronautics** is optional.
**Multiplayer:** Both the server and all clients must be on `0.7.0` (older clients are rejected at login).

Highlights: three enemies from the show (the Dai Li, the Equalists and a combustion assassin), roaming the world and kept in hideouts under the ground, and a **J** list that shows what you have unlocked.

### Controls changed
- No move's keys changed.
- **J** in survival now shows the moves you have unlocked (it showed only your own forms page). Reading a move scroll adds its instructions to J once you know its element and stance. You keep the scroll. In creative J still shows every move.

### Added
- **The Dai Li**, the Earth Kingdom's secret police. Earthbenders in green robes and wide hats who throw stone gloves: a glove that catches you drags you back and cuffs you to the ground for a moment. They go about in pairs in the Earth Kingdom's lands (plains, meadows, forests, hills, taiga), mostly at night, led by an adept or now and then a **Dai Li Commander** (a master).
- **The Equalists**, non-benders who hunt benders. Masked, in squads of three or four led by an adept or an **Equalist Lieutenant** (a master). They close in with shock gloves (a charged blow is a jolt that holds you a moment and counts as a chi-blocking jab: enough of them in a row block your chi), throw bolas at a foe who keeps away and smoke bombs to close in under. They leave anyone who bends nothing alone until struck, and they fight the bender NPCs of every nation. A beaten Equalist sometimes drops its gloves, a smoke bomb or a bola.
- **The combustion assassin**, a firebender with a third eye who hunts strong benders by night, the world's Avatar first. It keeps far off and blasts with combustion from its forehead; its forehead glows and whines while it gathers. Hit it then (a rock, water, a gust, an arrow, a punch) and the blast goes off in its own face and stuns it. One of its blasts never takes more than 60% of a player's full health. None comes in a world's first five days, and only for a bender past an adept's mastery, more often the stronger they are.
- **Hideouts under the ground.** A **Dai Li post** (stone halls lit green, cells behind bars, a hatch hidden among rocks on the surface) in the Earth Kingdom's lands, and an **Equalist hideout** (a tunnel post under a lone shack, with a sparring ring and a bench where the gloves are wired) in grassland and forest. Each is kept by its faction and has two chests: the Dai Li's can hold the Dai Li's teaching scroll; the Equalists' hold their weapons.
- `/avatar faction dai_li|equalists|assassin` (operators) sends a group to you now, and spawn eggs for all three in the creative tab.
- A `factions` section in the gameplay config: how often each faction turns up, where, how many, and every number of their fighting. `roam = false` turns a faction's roaming off.

### Fixed
- The combustion assassin respects the damage limit even on Hard and during the comet. It leaves beginners alone unless they attack it or summon it by command.
- Roaming patrols check the ground, headroom and sight lines for each member before appearing.
- Right-clicking a master of your own element no longer starts a "watch and repeat my form" lesson. Those forms came from the move builder, which is gone, so a finished lesson gave you nothing. A master now sets you a trial once your bending has grown, and tells you to come back later until then.
- The **N** key was still called "Move builder" in the Controls screen, and new players were told to open the move builder. It is the training menu.

## 0.6.0

**Requirements:** Minecraft 1.21.1, NeoForge 21.1.228+, Sable 2.0.6, playerAnimator, GeckoLib. **Create: Aeronautics** is optional.
**Multiplayer:** Both the server and all clients must be on `0.6.0` (older clients are rejected at login).

Highlights: bender NPCs that fight more like players (a personality each, paced exchanges instead of spam, a much wider kit for masters, smarter guarding and teamwork), the Agni Kai (the firebenders' duel, with a burn scar for the loser), smoke bombs, shock gloves and a grappling hook for the non-bender kit, and servers that decide every gameplay setting for their players.

### Controls changed
- **Fire, Breath of Fire**: now **`Sneak + V`** held (it was `Sneak + Left Click` held with empty hands). A tap of `Sneak + V` near fire still draws it all in. `Sneak + Left Click` held now grows the fan of three as a held punch grows.
- **Earth, `Left Click` at the ground** punches a block out only within about arm's reach (4.5 blocks); it reached 9, so far-off ground shot out.
- **Water, `Right Click` at a lake** (the curtain, and the mound with **`R`** held): with no water held it now takes an empty hand. An item in your hand is used as always instead (a bucket fills, a fishing rod casts, a weapon is thrown).
- **Weapons, `Right Click`** (boomerang, throwing knives, bola, the war fans' guard): does nothing while you play a pro-bending match or fight an Agni Kai.
- New with the things below: **`Right Click`** on an Agni Brazier lights it, answers it or puts it out; in an Agni Kai **`Sneak`** held over a beaten opponent spares them; **`Right Click`** with a smoke bomb throws it; **`Left Click`** with charged shock gloves is a jolt; **`Right Click`** with a grappling hook throws it, held it winds you up the rope, **`Jump`** on the rope lets go, **`Sneak`** on the rope lets rope out, **`Sneak + Right Click`** on the ground takes the hook back.

### Added
- **Bender NPCs have personalities.** Each one is aggressive, patient or cunning, and keeps it. An aggressive one goes as soon as you are in reach, with long exchanges, short rests, and fights closer; a patient one waits, then answers right after you attack or slip; a cunning one keeps its distance and opens with a move that sets up the next. Whichever it is, it fights in exchanges: it waits for its moment, lets a few moves go, then steps back for a beat and watches.
- **Master NPCs fight with the whole kit**, and don't repeat the same move while another would do. Firebenders throw the fan of three, the sweeping crescent and the slide kick, and use their jets to get out of the way. Waterbenders draw from lakes and ponds nearby and call back their own spilled water before they conjure any, freeze a path across water to reach you, raise ice spikes, send a torrent out of a pool and use the water whip. Airbenders sweep, throw the air ball and pull. Earthbenders send the spike run and a rock barrage, and cunning ones raise a cloud of dust.
- **The Agni Kai**, the firebenders' duel. Craft an **Agni Brazier** (six iron, a coal, a gold ingot) and set it down: its court lies in front of it. A firebender lights it with right click; an NPC firebender near is challenged and answers by its rank, or another firebending player answers with a right click of their own. The two kneel at the court's ends, then fight with fire alone. Only they can hurt each other and nobody dies: the one who falls to a quarter of their health kneels, and the winner chooses. A blow of fire burns them, and they wear a **burn scar** from then on (spirit water heals it); a bow (Sneak held) spares them, and so does doing nothing. Fire that was already in the air as they fell scars nobody. Leaving the court or bending another element loses, and one under half their health can neither call nor answer a duel. Each player's duels won and lost are kept and told on the card that ends a duel (`/avatar agnikai`). See the guide's new Agni Kai page.
- **Smoke bombs.** Thrown where you look, one bursts where it lands into thick dark smoke about four blocks out that stands for eight seconds. Whoever is inside sees nothing and mobs inside lose whom they were after; the thrower sees through their own smoke, and mobs lose them while they stand in it. An airbender's gust carries the smoke off. Crafted two at a time from gunpowder, coal or charcoal and paper, and found in the chests of camps and homes.
- **Shock gloves** (the Equalists'). Charged, a blow is a jolt: more harm, sparks, and its mark cannot walk for two seconds (a player for one); half as much again, for half as long again, against one who wears iron, chainmail or gold armor or stands in water or rain. Then the gloves build their charge for three seconds (the item's cooldown sweep) and blows are plain. A blow a shield stops is no jolt. Crafted from two copper, two leather and a block of redstone, and found in the same chests.
- **Grappling hook.** A grapnel on 18 blocks of rope, never used up. Thrown where you look, it bites the first block it meets. Hold right click and the rope winds you up to it, over a ledge just above the hook; let go and you hang at that length and swing. Jump lets go with a hop, Sneak lowers you. Crafted from three iron and two string, and found in the same chests.
- **Without bending:** a smoke bomb of your own bursting within three blocks of you lets you slip out of a bender's hold (water arms, bloodbending, a stone glove); a shock gloves' jolt counts as a chi-blocking jab; a grappling hook catches a creature it hits, and holding right click drags it to you (a player only a few blocks).

### Changed
- **Bender NPCs fight smarter**, never harder-hitting: they shield small hits and step or jet out of the way of big ones, and leave alone what will miss; they learn what you do (guard, rush, keep away, throw big, jump) and fight it; adepts and masters go looking where they last saw you when you hide; they press you when you are caught, in the air or out of chi; friends spread out, take turns with their big moves and hold a throw a friend stands in, and a master waterbender heals a hurt friend; they pick better ground. Novices fight as before.
- **NPCs spread out in group fights**, in the wild and in pro-bending: when two fight one foe and another foe is free nearby, one of them changes to it.
- **NPC firebenders** split only their foe's fire, and only once it is close. Masters gather lightning far less often, and not in a fight's first moments.
- **A water ring only slows a thrown rock a little.** It no longer flings it aside.
- **No weapons in a pro-bending match or an Agni Kai.** One playing a match or fighting a duel throws and raises none of the seven; a blow with the shock gloves or the war fans is a plain hit there. A bystander's bola, knife or grappling hook holds nobody in the ring or the court.
- **Chests of camps and homes** now hold one of seven weapons when they hold one (the shock gloves, smoke bombs and the grappling hook joined the four), so each of the first four turns up less often.
- **The server's settings rule on every client.** A player joined to a server now plays by that server's `avatar-common.toml`, wherever their own game used to read its own copy (how far water, ice and the hand reach, the move builder's caps, the comet's red light, and the rest). Their own file is never changed: its values come back as they leave. In singleplayer nothing changes.
- **Waterbending asks build rights.** Where a waterbender may not build (a server's spawn protection for players who are not operators, adventure mode), their keys draw, raise and throw no water, and water they carry in is let go of as they step in. Earthbending and bending's ice already worked this way. Bloodbending is not affected.

### Fixed
- A master firebender split a player's fire from far off, even when it wasn't fighting anyone.
- A master earthbender's stone pair never ended: it kept sending a stone every few ticks.
- Water dropped on the edge of a step should no longer fall, settle and fall again forever without drying up.
- The move builder judged a shape's block and spike caps by the player's own config instead of the server's.
- Hanging on the metal stance's cable for more than four seconds could get a player kicked for "flying" on a server that does not allow flight.
- Freezing held water or a pool's surface now asks build rights like bending's other ice: none where the bender may not build (spawn protection, adventure mode).
- A waterbender looking at water with an item in hand dragged the lake instead of using the item: no bucket filled, no fishing rod cast, no boat set down, no bola, knife or boomerang thrown. With no water held, right click at a lake now takes an empty hand, and an item in the hand is used as always.

## 0.4.0

**Requirements:** Minecraft 1.21.1, NeoForge 21.1.228+, Sable 2.0.6, playerAnimator, GeckoLib. **Create: Aeronautics** is optional.
**Multiplayer:** Both the server and all clients must be on `0.4.0` (older clients are rejected at login).

Highlights: the Pro-Bending Arena with NPC teams, timed move redirection, Water Arms grappling and wall-climbing, bending physics on ships and Sable contraptions, and a non-bender weapons & acrobatics kit.

### Controls changed
- **Right click on things you can use** (doors, trapdoors, gates, buttons, levers, chests and other blocks with a menu, beds, signs, bells, crafting tables, anvils; horses, boats, minecarts, villagers, item frames, armor stands, animals, tame sky bison, badgermoles) now does the game's own action for **every element, whatever you hold**. It used to bend instead.
- **Waterbenders, right click with nothing held** now draws water only when you look at water (a lake, a pool, a water cauldron), or makes the bubble on a creature you look at. At the ground, grass, snow or the sky it does nothing.
- **Waterbenders, plain right click with the ring out** now does nothing. It used to let go of the ring for a moment and then spin it back round you fast. `Shift + Right Click` still paints the curtain.
- **Waterbenders, `V` while a whip is out** now lets the whip go: its water falls where it is. `V` with no whip out is unchanged.
- **Water arms, `Left Click` held after a punch** now grabs what the fist reaches (or, at a wall, grapples to it) instead of only punching. A tap is still the punch.
- **`Right Click` as another bender's move reaches you** (water at water, earth at earth) now catches it: redirection.
- **Waterbenders, `R` looking at your feet while standing on a raft or boat in water** now drives the craft along your look (`R` again stops it) instead of starting the wave ride. Off a craft it is the wave ride as before.
- **Airbenders, `V` held and the look jerked with nobody on your look** now yanks a ship or loose physics block there toward you (with bending on ships turned on). At a creature it yanks them as before.
- **Sky bison:** `Right Click` with an empty hand on a wild one now offers your hand. You climb on only once it trusts you.
- **Without bending:** the feet key (`Z`) just before you land is the fall roll; `Right Click` held with war fans raises them to block.
- **Commands removed:** `/avatar look fire|air|dust|ice|tattoos|water ...`, `/avatar water ...`, `/avatar waterstyle` and `/avatar power` (their settings are still in the config files).
- **In a pro-bending match** only the small moves work (strikes, stones and discs, the arena's water, the hands); raising, changing state, the feet's big moves, jets, stances and the Avatar State do nothing there.

### Added
- **Pro-Bending Arena:** Craft the **Arena Bell** (dark oak logs, iron ingot, gold block, smooth stone) and place it on open ground to raise a full pro-bending arena in front of you.
  - **Arena layout:** A 49×19 field elevated over a pool with red and blue halves, a center line, three marked zones per side, two respawning clay discs per zone for earthbenders, water-filled floor grates along zone lines, rebounding side ropes (leaving only the back edges open to the pool), tall posts, a perimeter walkway, and four-row spectator stands. Breaking the bell removes the arena and restores the original terrain. It will not generate over containers or another arena.
  - **Starting a match:** `Right Click` the bell to start a 1v1–3v3 match with players standing on the red or blue halves. Ringing it from the walkway with no players on the field automatically puts you on the nearer side and fills the teams with NPCs.
  - **Match rules:** Hits push players back instead of hurting them, harder for a harder hit. Getting knocked across your back zone line locks you out of that zone for the round unless your team advances (config `[arena] retake` allows walking back into reclaimed zones). Nobody can cross the center line before advancing. Falling into the pool or getting knocked onto the walkway/stands eliminates you for the round.
  - **Advancing:** Knocking every remaining opponent back a zone triggers a 3-second break (`advanceBreakSeconds`) and moves your team forward—reclaiming lost ground first, then advancing up to two zones into the opponent's half (`[arena] advance`).
  - **Winning & tie-breakers:** Win a round by knocking out the entire opposing team, or at time (3 minutes) by holding more enemy territory, then by remaining players. Tied rounds go to a sudden-death **face-off** on a raised center platform after a coin toss (`faceOffRadius`, `faceOffRise`, `faceOffSeconds`). First to 2 rounds wins; all players are then restored to their original position, health, hunger, and stance.
  - **Arena move rules:** Only core pro-bending moves are allowed (strikes, stones/discs, arena water, and hands); big terrain moves, state changes, jets, stances, Avatar State, and custom built moves are disabled. Non-earth moves are scaled down (`moveSize` `0.6`), streams cut off after 1 second (`[ringMoves] streamMostTicks`), and waterbenders can only draw from their current zone's floor grates (`gratesOnly`).
  - **Cross-ring reach:** In a match, player ranged attacks (fire punches/fans/fireballs/thrown flames, air pushes/gusts, water throws/torrents/razor rings, earth stones/discs) scale to reach across the ring (`[arena] playerReach`, at least 24 blocks on the default ring) without losing impact at long range. Fire punches keep normal launch speed and decelerate more gradually (`punchEase`). Outside matches, moves are unchanged.
  - **Scoreboard HUD:** Displays a tug-of-war rope across the top of the screen with a sliding knot, parchment team tags with element icons (struck through when knocked out), a round timer with a burning fuse, round-win gold studs, and end-of-round banners. Toggle via client config `[arena] scoreDisplay`.
  - **NPC players:** Empty slots automatically fill up to 3v3 with NPC benders from the stands, picking missing elements and matching the least practiced player's tier. They obey zone rules, guard less, attack at a steadier pace (`[arenaNpcs] pace`), and despawn cleanly after the match. `Shift + Right Click` the bell to toggle NPC fill (`[arena] npcFill`, `[arenaNpcs]`).
  - **Commands & config:** `/avatar arena start | stop | status | add <entity> <red|blue> | round <red|blue|draw>`; config sections `[arena]`, `[arenaNpcs]`, and `[ringMoves]`.
- **Timed Redirection (Water, Earth, Lava):** Press `Right Click` right as an incoming move of your element reaches you to catch it, swing it around you at chest height, and send it back where you aim.
  - Works on thrown water, torrents, razor rings, water whips/slaps (`whipShare`), thrown rocks, thrown ice (for waterbenders), and thrown lava (balls, globs, bombs, columns, discs). Does not catch water arms, octopus arms, lava waves/vents/geysers/moats, fire, or air (lightning redirection is unchanged).
  - Redirected moves become yours, fly back at least as fast as they arrived, can be volleyed back and forth slightly faster each time, and cost half the original chi. Mashing `Right Click` is penalized with a brief lockout. NPCs cannot redirect, but their moves can be redirected. Config section `[redirect]`.
- **Water Arms Grab, Grapple & Wall-Climbing:**
  - **Grab & throw:** With water arms active, hold `Left Click` after punching to grab a mob or player instead of retracting. Carry them with your look, adjust distance with the scroll wheel, release to drop, or release mid-swing to throw (wall/ground impacts deal damage). `Shift + Left Click` grabs with both arms for a stronger, faster, longer hold. Holds last up to 3s on players (with a 3s regrab cooldown, PvP-checked) and 10s on mobs, cost chi, and break if you take damage, lose line of sight, or exceed range; guards block grabs, and bosses/huge mobs cannot be grabbed. Config section `[waterArms]`.
  - **Grapple:** Hold `Left Click` after punching a wall to latch on and pull yourself toward it, keeping momentum on release (`grappleSpeed`).
  - **Wall-climb:** Walk into a solid wall mid-air with water arms active to latch on. Use `Jump` to climb up, `Shift` to slide down, strafe sideways, or climb over the top ledge. Release forward to drop, or turn away and jump to kick off. Prevents fall damage while attached, costs chi, and cannot be used while holding a creature.
- **Bending on Ships & Sable Physics Bodies:** Non-bending Sable bodies (ships, contraptions, loose physics blocks) now respond to bending when `bending.griefing` and `[sableBending] enabled` are on (`moveRidden` controls moving craft with players aboard):
  - **Air:** Pushes, gusts, streams, currents, updrafts, tornadoes, blasts, sweeps, and `V` yanks push and turn bodies proportional to their mass and surface area (without capsizing floating craft). Wool, carpets, banners, and blocks in `#avatar:sails` catch extra wind.
  - **Water:** Waves, floods, flows, torrents, thrown water, and whips push and carry floating craft. Standing on a raft/boat in water and pressing `R` while looking at your feet drives it along your look (`R` again stops; costs chi).
  - **Fire:** Flames underneath a body generate lift—much stronger under wool—lifting light balloons.
  - **Create: Aeronautics (optional):** Create/Simulated sails catch airbending wind directionally; firebending heats Aeronautics balloon envelopes (`#avatar:balloons`) like a burner; bent water carries and drives Aeronautics craft.
- **Weapons & Non-Bender Kit:** Craftable from iron, sticks, and string, and occasionally found in camp and nation chests (config section `[weapons]`):
  - **Boomerang:** `Right Click` to throw in a curving arc; hits targets along its path with light knockback, rebounds early off walls, phases back through blocks on return, and returns directly to its inventory slot (or drops at your feet if the slot is occupied).
  - **War Fans:** Fast, light melee weapons that automatically dual-wield when your off-hand is empty.
  - **Throwing Knives:** Crafted in sets of 4; `Right Click` (or hold) to throw rapidly. Sticks in blocks for pickup or drops at the target's feet on hit.
  - **Bola:** Crafted from 3 iron nuggets and string (stackable). Throws in an arc and wraps the target's legs in visible cords, heavily slowing them and preventing jumping before dropping on the ground.
  - **Non-bender bonuses:** Holding `Right Click` with War Fans deflects arrows, thrown weapons, and light bending hits from the front (heavy moves break through) for a small chi cost. Fan melee hits and thrown knives count as chi-blocking jabs, knives briefly pin targets, and bolas root targets in place.
  - **Fall roll (non-benders):** Press `Z` right before hitting the ground to roll and drastically reduce fall damage.

### Changed
- **Sky Bison taming:** `Right Click` a wild bison empty-handed to reach out and calm it (with action-bar feedback). Feeding it still rolls a tame chance (hay 50%, apple/melon 30%, wheat 20%), now with a +20% cumulative bonus per feed from the same player so the 5th feed always succeeds. Wild bisons shy away from saddles, bareback riders get a saddle hint, and bison heads now track what they look at. Config section `[skyBison]`.
- **Remodeled First Bender creatures:**
  - **Sky Bison:** Longer, lower body with rounded flanks, broader low-set head with brow arrow, wide nose with nostrils and chin tuft, curved horns, drooping ears, three-toed paws, and a thicker arrow-marked beaver tail.
  - **Badgermoles:** Hunched shoulders tapering to the rump, coarse flank fur, darker legs, pale blind eyes, white nose-to-back blaze, working lower jaw while digging, and curved claws.
  - **Ran & Shaw:** Rounder body with raised belly plates (both gold), larger horned head with cheek spikes, trailing whiskers, beard, teeth, flowing mane, dorsal spines, three-clawed feet, tail flame tuft, and scalloped four-fingered wings.
- **Water Arms scaling:** Arms now scale in thickness and length with held water volume (up to ~2/3 block wide at master capacity). Set `thickMost` equal to `thickLeast` (`0.09`) to restore the thin `0.3.1` look.
- **Water shield painting:** Water queued for a painted shield now gathers as a flat splash ahead of your stroke instead of orbiting at eye level, and freezes in place there.
- **Water ring `Right Click`:** Plain `Right Click` while holding a water ring no longer unwinds and re-spins it (`Shift + Right Click` still paints a curtain).
- **Drop whip with `V`:** Pressing `V` while a water whip is extended drops its water in place instead of snapping it back into your ring.
- **Water recall tuning:** Recalling thrown water with `V` now reaches 10 blocks (down from 24) and returns at roughly half the previous speed (`recallRange`, `[waterRecall]`).
- **Waterbender NPC AI:** NPCs no longer raise their water ring on every hit; they guard occasionally with a cooldown (`[npc]` `waterGuardChance`, `waterGuardTicks`, `waterGuardEvery`) and favor whips over flinging their whole ring at close range.
- **Vanilla `Right Click` priority:** Across all elements, right-clicking interactive blocks (doors, trapdoors, gates, buttons, levers, containers/menus, beds, signs, bells, crafting tables, anvils—excluding redstone-only iron doors/trapdoors) or interactive entities (horses, boats, minecarts, villagers, item frames, armor stands, animals, tame sky bisons, badgermoles) now performs the vanilla interaction instead of bending. Empty-handed waterbenders also only draw with `Right Click` when aiming at water or a creature, and water/metal stances yield only to entities that actually accept `Right Click`. Config `[waterRecall.rightClick]`.

### Removed
- **Look-switching commands:** Removed `/avatar look fire|air|dust|ice|tattoos|water …`, `/avatar water vanilla|blocks|particles|toggle`, `/avatar waterstyle`, and `/avatar power`. `/avatar look packs` and `/avatar look shake` remain, and all visual options are still available in the config files.

### Fixed
- **Fast earth stones tunneling:** Fixed high-speed thrown stones passing through entities without dealing damage (they crossed the target's midpoint on the collision tick and registered as moving away).
- **Air yank & flung bubble height:** Fixed upward throws subtracting the target's existing upward velocity.
- **Sky Bison arm swing:** Feeding, saddling, mounting, and interacting with a wild sky bison now properly swings the player's arm.
- **Acrobat flip fall damage:** Fall distance after a non-bender flip now measures from the flip's start height, preventing fall damage on flat ground.
- **Flip/dodge/roll end twitch:** Fixed body rotation snapping backward briefly when a flip, dodge, or roll ended.
- **Melee punching near moving water:** Waterbenders can now punch nearby mobs empty-handed even while water moves nearby (water flying directly along your aim line still captures the click for torrent steering).
- **Creature animations:** Badgermoles now scoop forward when digging, and Ran & Shaw open their jaws when breathing fire.
- **Stuck healing gloves:** Leaving the Healing stance or toggling bending off now clears healing gloves so normal water rings and whips work again.

## 0.3.1

Same requirements as 0.3.0. On a server, the server and every player need 0.3.1 together: the way bent water is sent changed, and a player on another version is now turned away at login with a mod mismatch message instead of joining with broken water.

### Added
- **Master trials:** Once you have grown, a master of your own element offers you a trial when you right-click them: knock down a stone pillar, put out or light campfires, blow out candles, keep a falling leaf up, hold your ground against their blows, or meet their fire stream with yours. Harder the better you bend; passing grows your mastery, brings a begun stance nearer and earns an advancement. Config section `[trials]`; `/avatar trial`.
  - **Hold your ground:** The master attacks you for 15 seconds (25 for a master) and a little more slowly than in a fight. A newcomer may take 8 blows and a master 4; blows that land within 2 seconds of each other count as one, so a newcomer who stands calmly and takes them passes, while a master has to dodge or guard. Walking away past the trial's reach fails it; if one of the master's blows threw you there, you have 5 seconds to come back. Configs `endureEasyHits`, `endureHardHits`, `endureHitGapTicks`, `endurePace`, `endureKnockGraceTicks`.
- **Terrain that heals (off by default):** With `restore` on in the new `[terrain]` config section, blocks that bending changed in the world (earth torn out, thrown and left lying, craters, combustion's blast holes, melted ground) go back the way they were, a few each tick (`blocksPerTick`, 2), once bending has left them alone for `delaySeconds` (60). While it is on, blocks broken by bending drop nothing, since they come back, and neither does rubble bending left lying when it is mined by hand. A block a player or another mod changed in the meantime is left alone. Not put back: fire that spread, lava or water that ran, sand and gravel that fell, blocks with contents (chests, furnaces), and water or lava drawn from lakes. Kept with the world across restarts. `/avatar terrain` tells how many blocks wait to go back, `/avatar terrain now` starts them all going back.

### Changed
- **Bloodbending shows on the creature:** a held creature hangs stiff as a puppet (arms forced out, head thrown back, twitching), one walked by the hold marches stiff-armed, one forced to kneel goes down on its knees with its head bowed, and its body flushes red with each beat of its held heart. Everyone near sees it.
- **Combustion:** the blast no longer whites out your own screen as it leaves your forehead (its rings and glow fade near the camera). The breath now shows: embers drawn in to the third eye, a heat glow round the head seen from behind, a small hot point ahead of your own view.
- **Lightning's charge:** the hands crackle from the first beat, arcs leaping off both hands, running up the arms and across the shoulders, an arc between the hands, sparks round the body, all of it growing with the charge.
- **Spirit:** leaving the body, the spirit drifts back out of it so you see the body you left, glowing with rising wisps (without your name over it). The spook is a ring of fleeing souls rushing out round the spirit, not a white burst.

### Fixed
- `/kill` now removes master NPCs (they ignored all harm outside a spar, so an operator could not get rid of one).
- **Bent water stuttering in multiplayer:** When an update from the server came late, the water stopped dead for a moment and its flowing look and foam switched off. It now carries on the way it was going and slows, and waits a little longer on uneven connections. Water updates are also about a third smaller, since the water's particle list is only sent when it changes. Clients and servers must both have this version.
- Water no longer draws without smoothing for several seconds after switching servers.

## 0.3.0

Same requirements as 0.2.0. Many stance controls moved from key presses to motions of your look; the `J` menu and teaching scrolls show the new ones.

### Added
- **Sozin's Comet:** A world event. For three days the comet grows low in the south-east sky, with a last warning the day before; while it passes, firebending is far stronger (`cometFire` 2.5x, flames `cometFlameSize` 1.5x), the light turns red, fire NPCs rest less and spot players from farther, and war parties of firebenders gather near players. Comes with an advancement.
- **Bending under shader packs:** Fire, air, earth effects and bent water now draw under Iris shader packs (`/avatar look packs`, client config `shaderFallback` auto|always|never).
- **Fire sounds:** A low, puffing roar under a clear wood crackle, with three variants of each; blue fire hisses higher.
- **Look options:** Air can be made more or less see-through (`/avatar look air clear <percent>`, 40% by default), earth dust has its own settings, water has spiral foam, crests and splashes (`/avatar look water ...`), and ice spikes come in slender, stout, mixed (default) or classic shapes (`/avatar look ice`).

### Changed
- **Ice spikes:** Remodelled as dripstone-shaped spikes in clusters, drawn in vanilla ice, packed ice and blue ice; they break into packed ice.
- **Fire look:** Warm fire colours are the default (`fireColours`). A blue-fire bender's fire is always blue, in a deep palette without violet; sparks and embers stay near the flame's core, and big flames look more solid.
- **Your own big gust:** In first person, the gust from `V` held + `Left Click` thins around the crosshair as it leaves your hands.
- **Lava:** The disc is made only by circling your look (the right-click tap is gone); middle click no longer draws lava (`V`'s pull draws more).
- **Metal:** The cable is right click held: it flies where you look, a jerk back reels in or pulls, holding on swings you. Plates go on by jerking the look down at yourself with metal held, `V` takes them off. `H` and `Shift + R` are gone.
- **Earth armor:** Only the jerk down puts it on (the wheel-notches way is gone).
- **Plants:** Roots are `V` held on a creature with the look pressed down at its feet; vine arms also come from a full crouched circle of the look; the rolling wall is `Shift + Z` held with the look pushed forward, and a master holds on into the swamp giant. `Shift + Left Click` and `G` at a creature are gone.
- **Blood:** Right click held makes the held creature walk where your look leads, striking whoever you lead it into (the tap is gone). A master's `Shift + V` seizes everyone near; then the look pressed down makes all kneel and a hard jerk down slams them all (`G` and `Z` are gone).
- **Healing:** Heal yourself with right click held, looking down at yourself, in slow strokes (`G` held is gone).
- **Practice:** Fire's lantern: hold `R` and raise your look slowly. Air's bell: hold `R` and raise your look gently, without overshooting. Earth's pebble: hold `V`, pull your look back, and keep it up until the bar fills.
- **Air:** The air ball is `V` held and your look circled (`Left Click` throws it). The pocket is right click held on a creature and your look circled on it. The scooter is `Z` held, looking at your feet, and your look circled there (`Z` again gets off; let go without circling and it is the leap). The spout is `R` held looking down and your look raised: it lifts you as high as you look, let go of `R` to land. `G` no longer makes the ball, the pocket or the stall; leap, dive, dash and cushion stay presses.

### Removed
- **Config:** `bloodPuppetReach`, `pocketReach`, `armorNotches` and `armorNotchTicks` (their moves changed, see above).

### Known issues
- Under a shader pack, untested: fire seen behind bent water, the pack's sky behind pink flames, gaps in earth surf, and the comet in the pack's sky.

## 0.2.0

Same requirements as 0.1.0. Existing 0.1.0 worlds and configs carry over, though any old technique scrolls in them will disappear on load (see Removed).

### Added
- **Anti-griefing toggle:** Added `griefing` under `[bending]` (enabled by default). Turning it off prevents bending from permanently altering blocks — disabling terrain lifting, fire spread, combustion block damage, plant withering, and snow removal with one setting.
- **Natural blue fire:** Firebenders now have a small chance to be born with blue fire (`[training] bornBlueFire`, default `5%`).
- **Fire smoke:** Vanilla smoke now rises from fire streams and blasts, with a light puff on fire punches (`[looks] fireSmoke`).
- **Water foam:** Added white foam streaks on fast-moving bent water, enabled by default (`/avatar look water white on|off`).
- **Custom bending poses:** Added player animations replacing the vanilla arm swing across many moves — alternating punches and kick wind-ups; fire streams, breath of fire, overhead fireball, shield, jets, and combustion; air spout, beam, throw, pull, and shield; earth lifts, pushes, and bursts; surfing; and holding a single block. Water arms now alternate left/right punches, and `Shift + Left Click` thrusts both hands forward.
- **Fire casting feedback:** Firebenders now show a small flame in their hand while casting, accompanied by subtle crackle audio on fire streams and ground fire.
- **12 Move Scrolls:** Each scroll displays one move from the `J` menu using your current keybinds along with a short note about who wrote it: Great Wave, Flow, Ice Dome & Ice Spikes, Water Band & Octopus, Healing Spring, Swamp Giant, Earth Shelter, Ghazan's Lava Disc, Iroh's Fireball, Curving Punch, Air Scooter, and Air Ball. They don't unlock moves and stay in your inventory after reading. Found in chests across nation homes, shrines, camps, air ruins, Sun Warrior ruins, badgermole dens, igloos, ocean ruins, jungle temples, ruined portals, and nether fortresses. Drop frequency is configurable via `[scrolls] moveScale` (`0` to disable).

### Changed
- **Blue fire balance:** Blue fire now deals `1.1x` the damage of regular fire (down from `1.25x`).
- **Shared water render budget:** All bent water in view now shares a single frame rendering budget (`[water] waterFrameBudget`), preventing performance costs from multiplying when multiple benders use large amounts of water at once.
- **Fire visual overhaul:** Fire now looks more like burning gas — flames cool from a white-yellow core through orange and red to dark char as they age, smoke rises as soft translucent grey wisps instead of solid black squares, and embers drift upward. Breath of fire, fire kicks, ground fire, and the fire shield are now fuller and three-dimensional.
- **Tornadoes & cyclones:** Redesigned as wide funnels that kick up terrain or water particles around their base.
- **Pixelated air by default:** Airbending now uses pixelated sprites by default (run `/avatar look air smooth` for the old smooth style).
- **Gathered air gust:** Holding `V` and pressing `Left Click` now fires a larger gust with expanding shock rings and ground dust.
- **Water ring head:** Reshaped the ring's leading edge from a round lump into a sleek wave crest, with head blocks aligned along the flow instead of tumbling.
- **Water performance:** Significantly reduced the performance cost of simulating and rendering large volumes of bent water at once.
- **Hanging scrolls UI:** Scrolls now open in the same hanging-scroll style as the `J` menu, displaying icons for keys and mouse buttons. Teaching scroll instructions now pull directly from the `J` menu rows so they always stay in sync with current controls and your keybinds.
- **Survival vs. Creative `J` menu:** The full list of all moves in the `J` menu is now Creative-only. In Survival, `J` only shows your own forms (along with Teach), keeping undiscovered and forbidden moves hidden until you learn them.
- **Cleaner `J` menu layout:** Reduced the wall-of-text feel with small illustrations for each move, keycap and mouse-button icons, practice progress indicators on your forms, and a wax seal button for Teach.

### Removed
- **Old technique scrolls:** Bender NPCs no longer drop them and chests no longer generate them. Any technique scrolls saved in a 0.1.0 world will disappear when loaded in 0.2.0. **Teaching scrolls** (the forbidden and lost arts) remain in the game.

### Fixed
- **Water arms thickness:** Water arms previously scaled in width with their total volume, turning a few blocks of water into oversized arms over a block thick that clumped around the chest. They now stay proportional to a player's arm width (extending from the shoulders with fists forward), grow longer with extra water, and return to their full volume when released.
- **Water ring wrap-around:** Fixed a bug where the water ring pulled water backward around the player before spinning (when formed due west or recalled from a whip, confusing front and tail). The ring head now also stays steady when adding water to or drawing water from the ring.
- **Scrolling held water inward:** Fixed scrolling in wrapping the player in an old smooth-water bubble; water now goes into your water skin (up to what it holds) and otherwise stays orbiting around you.
- **Water skin fractional tracking:** Small draws previously consumed a full block and only whole blocks could be stored back. The water skin now tracks fractional blocks and notifies you when it is full.
- **Healing stance unlock:** Players who learned bending through training previously couldn't unlock the Healing stance because it required healing first, which could only be done inside the stance. It now unlocks through a healing affinity (bending water while hurt, or near wounded players or animals), which is also visible and configurable via `/avatar affinity`.
- **Accidental Air Spout:** Sweeping right-click upward in midair no longer triggers an air spout; only pressing `R` in the air does.
- **Air `V` pull & wall-grapple:** Aiming `V` at a wall with nothing to pull no longer grapples you to it. `V` pull now always starts at full reach, and its wind stream clears immediately on arrival instead of lingering.
- **Charge hand flame:** Airbenders and earthbenders no longer show a fire flame in their hand while charging moves.
- **Veil shader compatibility:** Fixed GLSL shader errors with Veil (bundled with Sable) in the earth and bent water shaders.

## 0.1.0 (first public release)

Minecraft 1.21.1, NeoForge 21.1.228+. Requires Sable 2.0.6+, GeckoLib 4.8+ and playerAnimator 2.0.4+.

### Added
- Earthbending, waterbending, firebending and airbending, all on one set of keys: V takes hold, R raises,
  left click strikes, right click shapes, G changes state, Z is the feet, Shift is wider or more.
- Bending by motion: a grip held still spreads, a pull lifts, a hard jerk shoots, a sweep spreads, a
  circle winds. Size comes from how your hands move, not from waiting.
- Earth as Sable physics bodies: chunks torn loose and thrown, pillars and walls to the height of the hand,
  spikes, burrows and pits, the earth wave, stone armor, gloves and cuffs, rock barrages, wall-walking,
  sand that breaks a fall.
- Water from lakes, rain, plants and the water skin: joined streams, whips, the ring, curtains, waves,
  floods, geysers, whirlpools, ice walls, spikes and domes, freezing a lake along your look, the spout,
  running on water, a power meter (B) for how much you take.
- Fire: growing punches, flame streams and whips, shields drawn with a circle, walls and rings, jets,
  heat that melts, boils and smelts.
- Air: pushes, pulls and yanks, currents along your sweep, updrafts, tornadoes from circling, the air ball
  and scooter, the spout, leaps, dives, dashes, the air bomb.
- Stances on a wheel (Left Alt): lava, metal, plants, blood, healing, lightning, combustion, spirit.
- Chi, hidden mastery that grows with varied practice, practice drills, chi-blocking for non-benders.
- Bender NPCs (novice, adept, master) with village fighting customs; masters who teach and spar.
- Sky bison, badgermoles, sun dragons and spirit koi; temples, forts, outposts, ruins, dens and shrines.
- Day, night, full moon, comet and eclipses change each element's strength.
- The Avatar cycle: one Avatar per world, the Avatar State, past Avatars at the shrines, energybending.
- J opens a scroll with every move under your own key bindings; K turns bending on and off.
- 32 advancements, configurable numbers for every move (`config/avatar-common.toml`).

### Release setup
- License: All Rights Reserved, with servers, modpacks and videos allowed (LICENSE, shipped in the jar).
- Mod list icon.
- The performance log ("lag:" lines) is off by default in released copies.
