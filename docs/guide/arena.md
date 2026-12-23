# The pro-bending arena

Pro-bending as in The Legend of Korra: two sides of one to three benders on a long field over a pool, trying to drive each other back and into the water. Any mix of elements may play.

## The Arena Bell
- **Crafting:** two dark oak logs either side of an iron ingot (top row), dark oak logs either side of a gold block (middle row), three smooth stone (bottom row).
- **Placing it** on open ground raises the whole ring in front of you, the way you face:
  - a long field standing over a pool of water, red half and blue half, with a yellow centre line: 49 blocks long and 19 wide, three blocks above the ground;
  - three zones on each side, eight blocks deep, marked by white lines: zone 1 at the centre, zone 3 at the back;
  - ropes line both long sides, at waist and chest height between quartz posts: only the two back edges are open over the water;
  - iron grates along the centre line and the white lines between the zones, four on each line, each over a well of water: in a match the waterbenders' only water;
  - clay discs standing along the edges, two in each zone, for earthbenders to take and throw: a disc taken comes back a few seconds later;
  - a walkway round the pool, where those out of the round watch, with tall posts at its corners and behind each back edge;
  - stands along both long sides: four stepped rows of quartz seats, with a way through at the middle.
- The bell stands on the walkway beside the centre line. The ground needs room: the whole arena, stands and all, is about 71 blocks long and 45 wide. It will not rise over chests, furnaces or other blocks that hold things, or into another ring; you get the bell back if it cannot.
- **Taking the bell away** (breaking it) sinks the ring and brings back the ground that was there, exactly as it was.
- Outside a match the arena is just a place: build, break and bend there as anywhere.

## A match
- **Right click the bell** to start. Everyone standing on the red half or the blue half plays on that side, three a side at most. There must be at least one on each side.
- The field is too far from the bell to ring it from there, so ring it from the walkway: if nobody stands on either half and NPC players are on, you play yourself, on the half nearer you (red when you stand at the middle), and are taken to your first zone. With friends already on the halves, whoever rings from the walkway only starts the match. (On a ring raised at the first, smaller size, the bell can still be reached from the near edge of either half.)
- Empty places are filled with NPC benders (see "NPC players" below), so one player can ring the bell alone.
- Operators can put anyone on a side, a bender NPC too, with `/avatar arena add <entity> <red|blue>` (see below).
- Before each round everyone goes to their first zone, the ring is put back as it was built, a short countdown ticks, and the bell sounds.
- **No harm in the ring.** A hit does no damage: it pushes you away from whoever hit you, harder for a harder hit. On a bigger ring pushes are harder in step, so a hit drives you about as many zones.
- **Zones.** Driven back over the line behind you (by a hit, a gust, a wave), you lose that zone: you stay behind that line, and only your side's advance (below) moves you forward again. Nobody crosses the centre line until their side advances. Walk at a closed line and you are nudged back.
- **Advancing**, as in the show. Once your side has driven every one of the other side who is still in back behind one more line, your side advances one zone: the bell sounds, chat says "The Red side advances." and play pauses for three seconds (below). The first advance takes the other side's zone 1; drive them all back once more and you take their zone 2 too.
  - Every one of them still in must have been knocked back a zone since the last advance (either side's): pushing back only the one who stands farthest forward is not enough.
  - It works both ways. A side that has been pushed back advances the same way: drive every one of the other side back behind one more line and you win your own ground back (they lose the ground they had taken: chat says "The Blue side drives them back and wins back its ground."), then go on into their half.
  - Only one side ever holds the other's ground. Each of the advancing side still in steps forward one zone each time (one who had been driven back to zone 3 comes up to zone 2), never past the ground the side holds.
  - **The break.** Every advance stops play for a moment (three seconds, config `[arena] advanceBreakSeconds`): the round's clock stands (the slip on the score shows the seconds in red), nobody can bend, hits do nothing and the NPC players stand still. The advancing side is moved up onto its new ground, just behind its new front line, each one where they were across the field; the side driven back stays where it stands. Then a bell and play goes on.
  - Everything starts fresh with the next round. Config `[arena] advance` (on) turns it off: then nobody ever crosses the centre line. Config `[arena] retake` (off) lets one driven back out of ground their side's advance gave them walk back into it; it breaks the show's rule and is off.
- **The ropes.** Flexible ropes run along both long sides of the field. Driven into them, you are thrown back onto the field, never out over a side; nobody can walk out through them. Only the two back edges are open to the drop into the water.
- **Out.** Into the water off a back edge, off the field, thrown clear onto the walkway or the stands, or out of the arena: out for the round, moved to the walkway behind your side to watch. Logging out counts as out too. Washed off the field by bent water counts like any other way off.
- **A round ends** when one side is all out (it wins the round, not the match), or when its time is up (three minutes). At time, as in the show:
  - the side holding more of the other side's ground wins the round;
  - neither holding any (or as much): the side with more benders still in wins;
  - even again: **the tie-breaker.** A coin is tossed and the winning side chooses the element: one both sides have (a player's element first). One bender of it from each side (a player before an NPC) faces the other on a round platform raised in the middle of the field; everyone else watches from the walkway. Small moves only, as in a round. The first knocked off the platform (lower than its top, or into the water) loses and the other side takes the round; after a minute the one standing nearer the platform's middle wins. Chat says who chooses and who faces whom. An earth face-off gets two clay discs on the platform; waterbenders draw from the centre line's grates. The platform goes when the ring is put back.
  - A round that still ends even (both sides out at the same moment, or called even by an operator) is played again.
- **Two rounds win the match.** A scroll-like card in chat names the winning side. Everyone is then given back what they had before the match: where they stood, their health and hunger, their stance.
- If a whole side leaves, the match ends.

## NPC players
When the bell is rung with at least one player on a side, every empty place on both sides is filled by a bender from the stands, up to three a side. Ring it alone and you play with two NPC teammates against three; two friends on one side get one teammate and three opponents.
- **Who they are:** each side gets elements it does not have yet (a firebender alone on red gets, say, an earthbender and an airbender beside them). Their name plate is in their side's colour: "Red Waterbender", "Blue Earthbender".
- **How good:** never better than the least practised player in the match: novices, adepts or masters by that player's mastery of their own element (config `[arenaNpcs] rank`, `adeptFrom`, `masterFrom`; or always one rank).
- **How they play:** they stay in their own zones, close behind the line they may not cross, stepping from side to side; driven back toward their back edge they walk forward again. When their side advances they walk up over the centre line and fight from the ground taken. They go only for the other side, and only with the ring's small moves: fire punches, gathered fireballs, the stream and the shield; water from the grates of their zone for whips, throws, the ring as a guard and razor rings; earth from the discs, thrown one stone at a time (an earthbender with nothing in hand walks to a disc of its zones); air's gusts and its gust as a guard. In a match their moves reach at least 24 blocks on the default ring (config `[arenaNpcs] reach`, 12 for zones of 4, scaled with the ring), so they can hit across from their zone-2 lines; outside a match they reach as far as ever. No walls, lightning, kicks, stomps, freezing, leaps or updrafts.
- They are pushed, lose zones, bounce off the ropes and are out in the water exactly as players are, and show on the tug rope like anyone. In a break after an advance they stand still; in a face-off they keep to the platform's middle.
- **After the match**, or if the bell is taken away or every player leaves (logs out or walks away from the arena), they leave in a puff of smoke. They drop nothing, never teach, trade or offer trials, and beating them counts for nothing outside the ring (nobody is ever harmed in a match, so there is nothing to win from them).
- **Players only:** Sneak + right click on the bell turns NPC players off for that arena; do it again to turn them back on. A line in chat says which. Each arena remembers its own switch; new arenas start as config `[arena] npcFill` says (on).

## The score: the tug rope
While a match is on, everyone playing in it, and everyone standing near the arena, sees a rope across the top of the screen:
- **The knot** shows who holds the ground. It starts in the middle and slides one zone mark toward the side driven back for every zone of their ground the other side holds, and a little for every bender out. Red's end is on the left, blue's on the right.
- **The tags** hanging under each end are that side's benders, each with their element's sign. A bender who is out drops a little and is struck through in red. A side with fewer benders has fewer tags.
- **The time** of the round is on the slip in the middle, with a fuse under it burning down. Before a round the countdown shows there.
- **The posts** at the rope's ends carry a stud for each round needed to win; a side's studs turn gold as it wins rounds.
- **When a round is won** a scroll unrolls across the top of the screen with the winning side's seal: who took the round, why (the other side all out, more ground held when time ran out, more benders left, or the tie-breaker on the platform) and the score. An even round says it will be fought again.
- It disappears when the match ends or when you walk away from the arena. Client config `[arena]`: `scoreDisplay` (turn it off), `knotGlideSeconds` (how long the knot takes to slide), `bannerFadeSeconds`.

## Small moves only
Inside a match only the small moves bend:
- strikes ({left click}), stones and discs and the arena's water ({V}), and the hands ({right click});
- fire blasts and gusts are strikes.
- **Water only from the grates**, as in the show: a waterbender may draw only from the grates on the two lines that bound the zone they stand in (in zone 3, only its front line; after an advance into the other half, that half's lines the same way), or the water in their wells. Never the pool round the ring.

- **Smaller bending in the ring.** In a match, fire, water and air are made at 0.6 of their usual size. They hit and push just as hard. Earth is unchanged.
- **No streams.** A held stream (flame stream, breath of fire, torrent, stream of wind) goes out after a second. Let go of the key and press again for another.
- **NPC players guard less.** In a match they answer about a third as often and rest twice as long between guards.
- **Your moves reach across.** In a match your punches, fireballs, pushes, gusts, thrown water, held-left-click torrents, razor rings and thrown stones reach at least 24 blocks on the default ring, as far as the NPC players' (config `[arena] playerReach`, 12 for zones of 4, scaled with the ring), and hit as hard at the far end as close by. Outside a match they reach as far as ever.

Raising (R), changing state (G), the feet's moves (Z: the great wave, stomps), jets, stances, the Avatar State and your own forms do nothing in the ring. The first time you try one you are told so. A big move's hit that gets through anyway does nothing either.

## Commands and config
- `/avatar arena start`: starts a match on the nearest arena, as the bell does.
- `/avatar arena stop`: calls the match off; everyone is given back what they had.
- `/avatar arena add <entity> <red|blue>`: puts a player or creature on a side, now or for the next bell.
- `/avatar arena status`: how the match stands.
- `/avatar arena round <red|blue|draw>`: ends the round under way for a side (for testing).
- `/avatar arena test ...` (for testing scenes only): `drive <entity> <zone>` puts one in a zone as if just pushed there (3 to 1 their own half, 0 and -1 the other side's zone 1 and 2); `push <entity> <speed> back|side`; `time <seconds>` sets the round's clock; `draw <entity> <x y z>` says whether they may draw water there from where they stand.
- Config section `[arena]`: the ring's size (`zoneLength` 8, `fieldWidth` 19, `fieldRise` 3, `poolSide` 6, `poolBack` 8, `poolDepth` 3, `rimWidth` 3, `standRows` 4, `standAisle` 1, `postHeight` 5, `discsPerZone` 2, `clearance` 8), `tunedZone` (4: the zone length the pushes, start spots and NPC distances are tuned for; a ring with longer zones scales them in step), the rounds (`roundSeconds` 180, `roundsToWin` 2, `countdownSeconds`, `bannerSeconds`, `mostDraws`), the break after an advance (`advanceBreakSeconds` 3), the tie-breaker (`faceOffRadius` 3, `faceOffRise` 2, `faceOffSeconds` 60), the ropes (`ropeBounce` 0.6, `ropeSnap` 1.5), the grates (`grateEvery` 4), the pushes (`pushBase`, `pushPerDamage`, `pushMost`, `pushLift`), being driven back (`shoveSpeed`, `shoveTicks`), being out (`outDepth`, `boundsMargin`), the discs (`discRespawnSeconds`), a player's reach in a match (`playerReach` 12, scaled like the NPCs' reach; `reachDrop` 1: how far a thrown stone or water may fall below its aim and still count as reaching), the keys that bend inside (`allowed`), `advance` (the advance rule; on), `retake` (ground your side's advance gave you can be stepped into again; off: it breaks the show's rule), and `npcFill` (empty places filled with bender NPCs; on).
- Config section `[arenaNpcs]`: `rank` ("players", or always "novice", "adept", "master"), `adeptFrom` 0.35 and `masterFrom` 0.8 (by the least practised player's mastery), `standDepth` (how far behind its line an NPC stands, the same on any ring), `backRoom` (how near its back edge it lets itself be, scaled with the ring's zones like the pushes), `strafeWidth` and `strafeSpeed` (its steps across the field, the same on any ring), `walkSpeed`, `discAcross` (where an earthbender stands by a disc), `reach` (how far their moves reach at least in a match, scaled with the ring's zones; 12, 24 on the default ring; 0: their own reach).
- A ring keeps the size it was raised with: change the size in config and only rings raised after that change. A ring already standing keeps its size (and its own pushes) until its bell is taken away and placed again.
- A ring raised before the ropes and the grates on the lines gets them the first time it is put back (at the start of its next match); taking its bell away still brings back exactly the ground that was there.
