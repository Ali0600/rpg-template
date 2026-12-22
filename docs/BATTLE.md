# Battle

Both resolvers: the turn fight and the arena. Read before touching `BattleLogic`, `BattleScreen`, `ArenaSim`,
`ArenaScreen`, `FightScreen`, a `CombatDef`, `EnemyDef`, `SpellDef` or `PartyMemberDef`, or the balance gate.

Part of the engineering contract in [CLAUDE.md](../CLAUDE.md), and as binding as it is.

## The seam

**A fight is template logic over game data, and it never writes anything.** `BattleLogic` is
pure and has NO CLOCK: `tick()` is handed one physics frame at a time by `BattleScreen`, which
is what lets a QA script press on an exact frame and get the same fight on every machine. Only
the FIRST press of a cue is captured, or mashing lands a press in every window and "timing"
means "press a lot". Results are COLLECTED and applied through `world_scene._apply_effects`, so
"a beaten enemy stays beaten" is the same map-scoped `seen` key a chest uses - persisted and
migrated for free. Enemies are a map record (`enemies[]`), fully projected by `enemy_at()` the
way `warp_at()` is, and the encounter fires on ARRIVING at a tile adjacent to one: a body stops
the player 6-10px out, so waiting for contact would make the trigger frame depend on walk
speed. Diagonals deliberately do not count - a fight that must happen is made unavoidable by
GEOMETRY (a one-tile gap), never by a radius. A game with no `CombatDef` on its manifest cannot
fight, and that is a legal shape forever.

**A fight sits behind ONE seam, and anything that resolves an encounter honours it.** In is
`world_scene.open_battle_with(defs, seen_key) -> bool`: it refuses when another screen is up, the
manifest has no `combat` or a def has problems, then halts the player, builds the screen with a
`BattleLogic` seeded from `_battle_seed(seen_key)`, and opens the `BATTLE` overlay. Out is the
screen's `finished(outcome, effects)`, emitted ONCE behind the `_committed` latch because the world
applies whatever arrives: `_on_battle_finished` discards the list on `DEFEAT` and opens the game
over, and sends anything else through `_apply_effects`, `_despawn_beaten_enemies` and the music
hand-back. A fight reaches the world through four `GameContext` ops - `OP_TAKE_ITEM`, `OP_SEEN`,
`OP_PARTY`, `OP_GOLD` - and nothing else it holds outlives it. Its randomness is a labelled stream
off that seed (`derive("moves")`, `derive("target")`), and a new consumer takes a NEW label: a third
reader of an existing one shifts every draw after it, and every recorded replay with them. The
research for a second resolver is `docs/GENRE_CONVENTIONS.md` §7d and the decision is the M49 entry
in `docs/DECISIONS.md`; both are written against this seam as it stands.

**A beaten enemy can LEAVE something, and both resolvers pay it.** `EnemyDef.drop` and `drop_count`
become give-item effects through `BattleLogic.drops_of`, appended by `seal_effects` on a WIN only and
after the coin, so a defeat - whose effects the world discards wholesale - pays nothing and "a fight
never writes" is untouched. `seal_effects`' drops argument is REQUIRED, because a default would let the
resolver nobody edited go on paying nothing; the arena pays the Keeper's longsword because it calls
these same statics rather than a copy of them. That the item EXISTS is a content question, so
`EnemyDef.item_refs()` answers it for the gate the way a map's and a conversation's do. The demo's three
swords are one of each road: the smith sells the saber, the Keeper drops the longsword, and the hermit
gives the rapier once his oil has been taken.

## The arena, and which resolver runs

**The arena's rules are `ArenaSim`, and what a win is worth is not theirs to decide.**
`scripts/ui/arena_sim.gd` is a sword fight as pure, clockless INTEGER rules: positions in 256ths of
a tile, a heading of -1, 0 or 1 per axis, speeds carried as a remainder, boxes as `Rect2i`, and every
draw from `derive("arena")` (`docs/DECISIONS.md`, M50). It calls `BattleLogic`'s statics -
`formation`, `damage`, `attack_of`/`defense_of`/`foe_attack`/`foe_defense`, `xp_of`/`gold_of`,
`share_award`, `seal_effects` - rather than a copy of them, so the award, the level-up heal and the
seal are one set of lines for both resolvers: a second copy of "the award sums the formation" is the
one that forgets to sum. `tests/helpers/arena_driver.gd` is its `BattleDriver`, PERFECT and CHARGE.

**The arena is balanced by playing it, and the careless player is judged as a RATE.**
`test_battle_content` plays every shipped encounter through `ArenaSim` with the formation the map
names and the party the player is guaranteed: PERFECT beats the Keeper at level 2 on every one of
twelve seeds, and CHARGE beats him on at most 6 of 48. Both halves of that shape were measured
(`docs/DECISIONS.md`, M50). CHARGE swings only once it has WALKED INTO a foe, because swinging a
quarter tile early is using the sword's reach: that player won every shipped fight untouched,
exactly as PERFECT did, and no enemy speed or chase period separated the two. And an arena is
bodies wandering at random, so walking into the Keeper does win now and then - "never" over twelve
seeds would have been tuned to those twelve. **Two drivers that share the habit the difficulty lives
in are one driver**, and no data change can make them two.

**How a fight is fought is the PLAYER's choice, and a game's `CombatDef.style` is its default**
(`docs/DECISIONS.md`, M51). The Barred Gate: Arena, a second game that differed only in its fighter,
is retired: the arena is reached from a Fights row on the Options page, and The Barred Gate's own
fighter carries the arena's numbers (`arena_tiles` is the only one off the default). One fighter for
both resolvers is what keeps every level beat of the quest true with a sword, because `ArenaSim`
reads a fighter's numbers and never its `style`. The enemies' arena numbers live on the shared
`EnemyDef`s, which the turn fight never reads.

**Which screen opens is the fight style in effect, and `FightScreen` is what both screens are.**
`turns`, the default, or `arena`, refused by name in data; only the manifest's combat is read, and a
companion's is ignored like its timing fields. `world_scene._fight_screen_for` reads
`_play_value(PlayChoices.FIGHTS)` - the player's word when the game offers it, the game's own
otherwise - after every guard in `open_battle_with` has run, so a style chooses a screen and can never
let a refused fight through, and a choice made in Options takes hold at the next fight.
`FightScreen` holds the two signals, `LAYER`, the `_committed` latch, `MAX_FOES` (a formation is a map
rule) and `fighter_scale`; `BattleScreen` and `ArenaScreen` extend it, and `fight_screen()` is
whichever is up. `ArenaScreen` is three windows - a banner with one bar for `ArenaSim.shown_foe()`,
the floor, the leader's health - with the floor at 16 design pixels a tile and its margins read from
every sheet's own anchor, so a body pressed into a wall stays inside its window in either kind of art.
**Whether a floor fits is a SUM, not a tile count** (`docs/DECISIONS.md`, M50.4): `ArenaScreen.floor_fits`
adds the tiles, how far past its feet anything in the fight is drawn (`reach_of`, over every clip) and
the panel under the floor, and the screen lays itself out by those same sums, so the two cannot
disagree. `test_battle_content` refuses a game by it, per encounter, over every art its leader could
wear and every foe that record fields. `FLOOR_MAX_TILES` 16x4 is only the floor the layout audit is
built at: the longsword fits the demo's 14 tiles and not those 16, which the bronze sword fits. It READS the move actions through `Locomotion.read_input()` each
frame and takes `interact` as a PRESS, so holding it is one swing. A body flickers two frames on and
two off for as long as it is protected, and a felled foe leaves the floor. Bodies are drawn front to
back by where their feet stand, re-ordered on every paint as the floor's own CHILD ORDER - the map's
y-sort, done where the layout audit reads a window's children and a test can read an index - with
the ground under them all and the drawn slash over them (`docs/DECISIONS.md`, M50.1).

**The swing is the art's own, and the floor is the ground the fight began on** (`docs/DECISIONS.md`,
M50; §7d, where both Zeldas draw the sword as a sprite stepped by the hitbox's own counter and Zelda
II picks its fight scene from the terrain). A leader whose sheet draws LPC's `slash` plays it one
picture at a time from `ArenaSim.swing_step` through `SpriteView.hold_frame`, so the picture and the
hitbox are one count; art with no slash - the rig's - shows a drawn edge sweeping the sword's reach
instead, and never both. **A turn fight plays the same clip** (M50.3, §7e): a party member whose sheet
draws one shows it across the timing window of their own attack, from `BattleLogic.swing_step`, so its
last picture is on screen the frame before the damage lands. They still lean in first, and a foe, or art
with no slash, keeps the lean alone. The floor is laid, behind everything on it, with the tile under the map
record whose fight this is (`world_scene._arena_ground`, `TileSetFactory.walkable_region`); a key no
record answers to, or a tile nobody could stand on, keeps the plain window, which is also what every
standalone test gets. The drawn slash and the ground carry `ArenaScreen.FIELD`, which is how the
layout audit tells a floor layer from a collision. The help line names both verbs, and
`READOUT_CAPACITY` 999 is the widest leader readout the panel is laid out for: declared there,
measured by `test_arena_layout`, refused past by `test_battle_content`.

## How a fighter is drawn

**A fighter is drawn at `SpriteStyle.battle_sprite_scale / world_scale`.** `BattleScreen` is a
CanvasLayer already drawn at the world's scale, so the two cancel and what lands on the glass is
the number the STYLE asked for: `1` is world size, the size that character is when you walk
around as them. M40 derived this and M42 moved the numerator into data at the hook that entry
named - how big a character is drawn is a property of how big the character IS, which a style
knows and a screen does not. lpc32 asks for 1 because at 2 a 64px cell filled 128 of the 180
design pixels the layout has, and that is why the readouts had nowhere to go but on top of the
sprites. Do NOT assert that two styles put a fighter on the same FRACTION of the screen: the
cells are different shapes (24 rows on a 16px tile, 64 on a 32px one), and that would be the
template deciding a proportion that belongs to whoever draws the characters.

**A fractional sprite scale is not fractional pixels.** lpc32 at world size means a sprite scaled
`0.5` on a 2x layer, which reads like half-resolution art and is not: a `CanvasLayer`'s scale is a
transform, not a render target, so the two compose before anything is rasterised - measured, the
canvas transform comes out exactly identity and the texture is drawn 1:1. What would cost pixels
is a COMPOSED scale that is not whole, and that is what `test_battle_layout` asserts.

**The battle file's stagger is a fraction of how wide a fighter DRAWS.** 18 and 14 were chosen
against a 16x24 cell at twice size; at a 64px cell they put one character in front of another
with a face over its shoulder. `STAGGER_WIDTH` is the width they were chosen for, so at that
width the numbers are exactly 18 and 14 and every layout measured before this is untouched.

**Gear can change how a fighter is DRAWN, in a fight and nowhere else** (`docs/DECISIONS.md`, M50.4).
`ItemDef.worn_art` maps the art a fighter is drawn with to the art they are drawn with while it is worn,
and it is KEYED BY THE WEARER: a sword naming one character would draw a companion who picked it up as
the hero. `world_scene._art_in_fight` is its one reader in the world, called beside the one place a
fighter's art is named, so both resolvers draw the sword that is worn; the first slot in
`ItemDef.SLOTS` order that draws somebody differently decides. The swords differ only in the swing and
the map draws no swing, so the walking body never changes. Both sides of the map are bare strings, so
`test_battle_content` holds every key to a body some game fights as and every value to art that exists
in the style of each map that game is played on.

## Formations

**Both sides are a LIST, and one map record names the formation.** A record keeps its `enemy`
and gains an optional `group`, so the body you walk into is the first foe and the rest ride with
it - Super Mario RPG's shape, where one touched sprite opens a formation the ROM already knew
about. **A formation is an ordered list and DUPLICATES ARE THE POINT** - two slinks are two
slinks, and "3 Slimes appear!" is the genre's commonest crowd. `_formation_of` therefore appends
through `_add_foe` and not through `_add_ref`, which deduplicates because `enemy_refs` wants each
name once. M28 shipped that collapse and no gate saw it: the only formation it authored was a
slink AND a gloom, so no same-species pair existed to come out short until M29's hollow. Adjacent records never merge into one fight: EarthBound does that and its own manual says
"occasionally", which would make a fight's composition a roll over where wandering bodies happen
to stand. ONE RECORD IS ONE ENCOUNTER - one seen key, one seed, whatever the count - and a fight
of one is a formation of one, so nothing downstream needs a branch. "Fights are solo" was never a
convention this template honoured; Dragon Quest I is the only reference that fights one at a
time, and it was a scope line that M28 retired.

**Every living foe takes a turn, after the whole party has gone.** Each behind its own defend
cue, each drawing its own target - which is every reference game's rule, and the cost is that a
formation of three is three blows to defend against in a round. No reference skips an enemy's
attack for pacing, so the relief is the CAP: `BattleScreen.MAX_FOES`, enforced on content the way
`MAX_PARTY` now is. Sleep is per foe (FF1's sleepers each roll their own wake), the award SUMS
the formation, and any boss in it refuses the escape - unfleeability is a property of the
encounter rather than an average over its members.

**The FOE cursor is the ALLY cursor mirrored, skip and all.** It opens over the living foes when
there is more than one, and is skipped outright when there is not - which is Super Mario RPG's
own rule ("if there is more than one enemy") and what keeps every fight this template already
shipped pressing the same keys. `Order` carries `target` for allies and `foe` for foes as two
fields, because a single signed number is a decode every reader has to remember and the one who
forgets aims a heal at member 1. A stale target cannot happen here: the cursor lists the living
at the moment it opens and the blow lands on the same beat, so FF1's "Ineffective" - its most
complained-about behaviour, and a consequence of entering commands first - is unreachable. That
is M27.1's round shape paying for a rule this template never has to write.

**The two seeded streams stay two**, drawn in foe order, so a fight of one draws exactly what it
drew before and every shipped session replays byte-identically with no compatibility branch. A
foe dying or sleeping shifts the draws of foes AFTER it within that fight, which is deterministic
in the seed and the inputs - all the replay guarantee ever claimed.

**A spell's target shape is data.** `SpellDef.Target` is `ONE` or `ALL`, and `ALL` is legal for
an ATTACK only. Groups and multi-target magic arrive together in the genre - DQ1 has no group
spells because it has no groups, and DQ2 introduces both in one game - so the field arrived with
formations rather than before them.

**A fight sized for two must be unreachable by one, and that is a MAP rule.** M29 made every
ordinary encounter a pair and gave the boss an escort, which quietly turned a declinable
companion into two games of which only one was balanced: alone, a mashing player dies to the
first pair and a player who times every press still loses to the Keeper. So both roads out of
the village carry `requires_flag: rook_joins` + a `locked_dialog`, the shape the barred keep gate
has used since M12 - and the genre's own answer, since Dragon Quest II hands you the Prince
through the story. `test_battle_content` derives the guaranteed party from the WARP GRAPH rather
than from the manifest: a member who joins on a flag counts only if there is no route to that map
without it, and the balance gate fights with exactly that party. Before M29 that correctly
returned nobody. **The rule generalises past this game: whenever content assumes a capability,
something has to make the capability unavoidable, and the assumption belongs in a gate rather
than in a designer's head.**

## The battle screen

**ONE foe bar, for the one you are aiming at.** The banner names the whole formation and lights
the foe the bar is about; `_shown_foe` is the one place that choice is made - the cursor's foe, or
the one a blow is travelling to, or the first still standing, and never nothing. M28 drew a bar
and a number PER foe, which is what put a readout on top of every sprite it belonged to, and no
gate could see it because the layout audit measured two node classes and a fighter is neither.
Eight references across S7b and S16 and not one draws a bar per enemy: Sea of Stars and Persona 5
draw none at all, Clair Obscur draws exactly this one. `docs/DECISIONS.md` carries both forks.

**The screen is four windows and a field, and the bands are one budget.** `BANNER_Y`,
`CAPTION_Y`, `FLOOR_Y`, `PANELS_Y` and the heights beside them are written together because they
share 180 pixels, and the tightest of them is the field: a dusk16 fighter draws 48 design pixels
tall where an lpc32 one draws 32, so the taller one decides where the caption may end and where
the windows may start. A member's block is TWO LINES of the font - a name, then the bars and their
figures - and `BLOCK_PITCH` is one more than `BLOCK_HEIGHT` so there is air between one member and
the next. The solo/party two-shape bargain is gone: a party of one is one block in the same
window, which retired a second layout that had to be kept true separately.

**THE LAYOUT AUDIT MEASURES FIGHTERS, AND THAT IS WHY THIS SCREEN WAS WRONG.** It collected
`ColorRect`s and `Label`s; a `SpriteView` is neither, so a bar across a character's chest was a
collision nothing could see. It measures fighters, portraits and windows now, and it asks three
different questions rather than one: things that are not related must not INTERSECT; a thing
inside a window must be ENCLOSED by that window's CONTENT rect - `UiChrome.inner_of`, not its
outer one, because the border and the header band are part of the window and not part of the room
in it; and a cursor may cover a whole row but never half of one. Two fighters MAY overlap, because
a staggered file is what a formation is - the exemption asserts what it is for, that no two of
them stand on the same spot.

## The party

**A party is a LIST even when it is one, and who is in it is derived from a flag.** A game
with no `party` on its manifest is handed one synthesized member - the manifest's own
`player_character` and `combat`, named "You", knowing everything its level has reached - so
`BattleLogic`, the screen and the menus always see a list and there is ONE code path through a
fight. The proof is that all sixteen scripted sessions pass untouched. A `PartyMemberDef` under
`data/party/` carries a companion's name, art, own curve, own spell list and `joins_on_flag`;
**membership is derived from that flag every time it is asked**, the way knowing a spell is
derived from level - so recruiting is the `set_flag` a dialog choice already carries, and there
is no roster to save, migrate, or hand out twice. Only each member's NUMBERS are saved
(`GameState.companions`, save v9). An empty spell list means NONE for a companion where it means
EVERYTHING for the leader, which is why `_member_spells` and `_battle_spells` are two functions
rather than one parameter carrying two opposite meanings.

**A member acts the moment they choose, in party order.** Choose Attack and that member SWINGS;
the turn passes to the next standing member only once the blow has landed, and the enemy goes
after all of them. M27 shipped FF1's command-all-then-resolve instead - every member declares,
then the round plays out - and the first person to play it rejected it at the controls: a press
that visibly does nothing reads as a press the game missed, however faithful to the manual it is.
Super Mario RPG is the genre's own precedent for the shape that replaced it. Order is still PARTY
order and not a stat, because a replayed fight has to draw the same numbers in the same places.

That collapse deleted three things rather than moving them: the declaration queue, the `cancel`
that took an order back (there is no previous choice to unwind once each one has already
happened, so a menu `cancel` is refused for EVERYBODY, which is the pre-party rule restored), and
the re-checks that asked whether a queued cast could still be paid for - confirming and acting are
now the same frame, so that gap cannot open. `_commander` therefore holds the turn through
choosing AND swinging, which is what lets the view mark one member the whole way rather than
losing them at the press; it goes to -1 for the enemy's turn so the mark can move to the target.
Each member's ATTACK still gets its own cue and its own first-press-only capture; a cast still has
no window.

**The ally cursor exists only at two.** `Phase.ALLY` opens for a heal or an item when more than
one member is standing, over the STANDING only - reviving in a fight is a verb this template does
not have. At one member it is skipped wholesale, which is both the genre-honest call (a cursor
with one row is a question whose answer it already has) and what keeps every session recorded
before M27 pressing the same keys. `Phase.FOE`, the cursor over the enemies, follows the same rule (Formations,
above).

**Falling is not losing, and every living member earns the full award.** Zero hp means down, no
turns, no xp; the fight is lost only when EVERYONE is down. Dragon Quest's xp rule rather than
Final Fantasy's division - dividing punishes a small party for being small and needs a rounding
decision one shared curve has nowhere to put. The fallen stay at nought through victory and are
put back up by the inn, which is the genre's paid town service (DQ's priest, EarthBound's
hospital) and needed no new mechanism: `_rest()` loops the party. **`party_unset()` is therefore
"nought health AND nobody standing"** - with a party, a fallen leader beside a standing companion
is a real saveable state, and reading it as "never fought" would silently resurrect them on the
way into the next fight.

**The enemy's target is drawn from its OWN seeded stream**, `derive("target")` beside
`derive("moves")`, so the moves an existing fight draws are untouched and every solo replay is
byte-identical. Chosen BEFORE the defend cue opens, because the cue is the thing being reacted to
- the target's armour applies, the halving is theirs, and the screen marks them while there is
still time to press. `BattleScreen.MAX_PARTY` and `MAX_FOES` are the capacities the view DECLARES,
the layout audit measures against AND the content gate refuses data for; a party of one draws
exactly the layout that shipped. M27 declared the first of those and enforced nothing - the
layout was audited at capacity, which proves the drawing and not the data - and M27.1 found the
claim overstated. Both halves of the M13.3 rule now hold, on both sides.

## Magic and elements

**Magic is a level curve, and knowing a spell is DERIVED from level.** `CombatDef.base_mp`/
`mp_per_level` size the pool the way `attack_at` sizes a swing - zero is the default and means
a game with no magic. A spell is a `SpellDef` under `data/spells/`, and `learn_level` is the
whole learning mechanism: `world_scene._battle_spells()` filters the registered spells by the
player's level every time it opens a fight, so there is NO known-spells list to save, migrate,
hand out twice or let drift from the level that bought it. Dragon Quest and Chrono Trigger both
do exactly this. MP joined `set_party(hp, xp, level, mp)` rather than getting gold's
give/spend pair, and the argument is REQUIRED: gold moves on its own, where MP only ever moves
alongside hp - a fight, an inn, a level - so a call site that forgot it would silently empty
the player. Saves are v8; mp rides inside the `party` dict, because a game with no party has no
magic either.

**An element is a percent in the data, and the fight multiplies ONCE.** `SpellDef.element` is
an open string (empty means elementless and lands at face value); `EnemyDef.resistances` is
element -> percent taken, where 200 burns, 50 shrugs and 0 is untouched. An open vocabulary
because the template never branches on "fire" - it looks the word up in the foe's own map - and a
closed one would be this template picking the elements of every game built on it. Percents rather
than tier words for the reason every number here is data: `weak` would put a bare `* 2` in a
script, and it would cap the genre at two tiers when the references run from quarter damage
through immunity. An entry of exactly 100 is REFUSED rather than allowed as a no-op - it reads
like a decision and changes nothing, so it is a typo or a note belonging in a comment.

`_spell_damage` is the one place the multiply happens, called by both arms of the attack branch.
Two arms each doing it is the `attack_of`/`defense_of` shape and the same failure: the copy
somebody forgets is a weakness that works when you aim and silently not when you sweep, which
reads as the spell being broken. Damage is floored at 1 wherever the element does not stop the
spell outright, so *resisted* and *immune* stay things a player can tell apart - 1 power halved is
0 by integer division, which would collapse them - and a zero SAYS so.

An element is legal on an ATTACK only: a heal has no damage for a resistance to scale, and a
field nothing reads is how a data file comes to describe an effect the fight never applies.

**A weakness and a resistance are ANNOUNCED, and a neutral hit is not.** The genre splits here
and **the split tracks the arithmetic**: Pokemon multiplies and announces every non-neutral hit;
Dragon Quest's resistance is a CHANCE to negate outright, so only the failure needs words; Final
Fantasy I multiplies (1.5x weak, 0.5x resist - not the doubling everyone quotes) and says nothing
at all, its whole 35-entry battle-message table holding no elemental string. This template
multiplies, so it announces: a bare damage figure cannot tell a player whether 12 was big,
because they have nothing to compare it against on the turn it happens. FF1 is the outlier that
proves the rule rather than the precedent that excuses it - its elemental system also shipped
half-broken. A SWEEP gets no clause, and that is the same rule: its caption already names what
each foe took side by side, so the comparison is in the numbers. See `docs/GENRE_CONVENTIONS.md`
S13b, which is research rather than recollection - the FF1 and Pokemon figures come from
disassemblies of the shipped ROMs, because the wikis were bot-blocked.

**The two halves live in different directories and are joined by a bare string**, so
`test_battle_content` requires every element a resistance answers to be one some shipped spell is
made of. A typo on either side is a pairing that silently never fires while both files stay
individually valid - the fight just applies 100% and nothing anywhere complains.

**A SWEEP SAYS ONE LINE PER FOE, and the first half of each is the same one.** No reference game
composes a sentence naming several targets; every one loops a short single-target message
instead, and Final Fantasy I's own comment for the routine between targets reads "clears all
drawn combat boxes except for 2: the attacker and the spell". So the caster and the spell hold
still while the target half cycles beneath them - FF1's persistent frame, expressible here only
because the caption has two lines. `_say_each` queues them and `_leave_message` drains the queue
BEFORE honouring `_after_message`: the queue paces the telling and decides nothing about the
turn.

That deleted a special case rather than adding one. M34 gave a uniform formation a single
combined verdict, because a caption listing identical numbers can say nothing useful - and the
content gate needed a matching branch to attribute a clause naming nobody. Both are gone: every
clause now sits in a line that names its own foe. **When a research finding argues against
something already shipped, the replacement that DELETES a case is the one to trust.**

A winning sweep reports what it did, which it did not before - the victory line replaced
everything, so the cast that decided a fight explained itself least. `_win` is split into
`_award_victory` (the outcome, the xp, the seal) and the telling, so the per-foe lines play and
the victory is last.

**Five spell kinds, and a cast has no timing window.** `SpellDef.Kind` is `ATTACK | HEAL |
SLEEP | BOOST | SAP`, closed the way `ItemDef.SLOTS` is, and APPENDED to rather than reordered -
a `.tres` stores an enum as the integer it was written as, so inserting a kind re-labels every
shipped spell. More than two because every reference game ships a non-damage, non-heal effect
among its FIRST spells - Sleep is tier one in Final Fantasy, and Dragon Quest 1's whole
eight-spell list still has it. An ATTACK deals FLAT damage
that ignores the enemy's armour, which is what gives magic a job beside a stronger swing; the
timed press stays a property of SWINGING, or the whole fight becomes one reflex test and the
menu decides nothing. `Row.MAGIC` sits between Attack and Item - every reference game's order,
and the row every counting test and play session below it had to move for. A cast the purse
cannot cover is refused, SAID and costs no turn (money's precedent), and `can_afford()` is the
one function the screen dims by and the press refuses by, so the two cannot disagree. An
offense spell aimed at ONE foe opens the foe cursor when more than one is standing, and skips it when
only one is.

## Statuses

**A status is battle-only, counted in turns, and points BOTH WAYS.** One `Status` holder rides
both `Fighter` and `Foe` - the same fields, the same tick, the same fold - because a party
member and an enemy being afflicted differently is how one side quietly stops expiring.
EarthBound's Assist branch is one branch doing both ("boosting or weakening the stats of an ally
or foe ... or inflicting a status ailment"), so this is the genre's shape rather than a
convenience. `BOOST` aims at an ally and `SAP` at a foe: two verbs, never one signed `power`,
which is `Kind.UNEQUIP`'s argument - a verb spelled as the absence of its opposite is a decode
every reader has to remember. An `EnemyDef` move carrying a `status` afflicts INSTEAD of hurting,
and `problems()` refuses one that tries to do both, because a single defend cue cannot answer
two questions.

**Durations are STATED and expire with the fight.** Dragon Quest rolls its ranges (Buff 4-6, Sap
6-9) and this template does not: M13 made flee odds and damage variance deterministic so a
designer can reason about a fight and a QA script can replay it. A turn is counted at the top of
the holder's OWN turn, where `asleep_turns` has always been counted - so a shift of one covers
the enemy's answer and a shift of two also covers your next swing. Nothing is saved, nothing is
migrated, and `BattleLogic` still writes nothing; persistent affliction is a milestone of its own.

**Four contributors reach two numbers, so `attack_of`/`defense_of` are the ONLY places either
is assembled.** The level curve, worn equipment and a status shift all feed attack and defense,
and before M30 each hit resolver added its own two up. A third contributor is exactly when that
stops being safe: the copy somebody forgets is not a crash, it is a buff that works when you
swing and not when you are swung at, which reads as the spell being broken. A guard is floored at
nought rather than allowed to invert - a sap deep enough would otherwise make a blow land for
more than it does on an unarmoured target.

**A well-timed guard SHRUGS AN AFFLICTION OFF ENTIRELY**, where a timed guard against a blow only
halves it. All-or-nothing because there is no half of being asleep, and because a cue with
nothing to do would quietly become decoration in exactly the fights built on statuses. A sleeping
party member is skipped by `_hand_turn_to` the way a sleeping foe is skipped by
`_begin_foe_turn`, and SAYS SO: a turn that passed in silence reads as a press the game dropped,
which is the complaint that killed M27's round shape.

**The battle caption APPENDS a status tag and keeps its numbers.** Final Fantasy I overwrites the
HP readout with `POIS`/`STON`/`DARK` because its block holds one number and no more; this one has
a caption line AND a bar, so keeping both is the honest adaptation rather than the faithful one.
`Row.STATUS` gains nothing at all - a battle-only effect cannot be true while the pause menu is
open, and a line there would describe a system the player can never catch in the act.

## The balance gate

**The balance gate PLAYS all of this, as of M34, and before that it could not see any of it.**
`BattleDriver` only ever chose Attack - and beneath that, `BattleHelpers.party_of` handed the
balance party an EMPTY spell page, so the fights the gate played did not contain magic at all.
Two layers, and the lower one is the worse: a gate that reports on a fight the game does not
contain is worse than no gate. `Policy.CASTER` casts, the party resolves its page through the
same `SpellRow.page` the world calls, and three assertions ride on it - a casting party still
wins every shipped fight, every shipped spell is cast somewhere, and **every shipped resistance
is TOLD to the player somewhere**. That last is `demo-must-show-the-feature` as a gate: the
cross-content check proves the two halves NAME the same element, and this proves they MEET.

**Each verb policy adds exactly ONE page, and the other stays a fault.** `CASTER` casts and
`DRINKER` uses items - named for Final Fantasy I's own third command, whose menu is Fight /
Magic / DRINK / Item. `SPELLS` is still a fault for the drinker and `ITEMS` still one for the
caster, which is what keeps a report about the verb it is named for rather than about whatever
the menu happened to open. Each chooses its row at the MENU and falls back to Attack, because a
cancel has been refused for everybody since M27.1: a driver that opens a page it cannot act on
presses a dead row forever and HANGS the gate rather than failing it.

**`ItemRow.bag` is the one place a battle bag is filtered**, on `SpellRow.page`'s terms and for
its reason. `battle_heal` doubles as "does this belong in the fight menu at all", so a second
implementation of that predicate is a second opinion about which items are safe to spend - and
the one that drifted would put a quest item on the menu, where using it appends the same
take-effect a tonic does. **That guard had no test at all until M35**, and the failure it
prevents is a key destroyed and a door shut for the rest of the run, hours before the player
finds out. `test_nothing_a_player_needs_can_be_drunk_in_a_fight` asserts both directions over
the whole catalogue.

**The balance fights keep an EMPTY bag.** `_fight` takes items as a defaulted argument and every
difficulty assertion leaves it out: a party carrying nothing is the pessimistic one, and a
formation it beats is one the real player beats. Only the item-driver tests pass a bag, and they
assert COVERAGE rather than difficulty.

**AIM IS A POLICY AXIS, exactly the way skill is.** PERFECT finishes off whatever is closest to
falling; CASTER spends its scarce magic on whatever will take longest to kill. With both drivers
finishing the weakest first, a boss standing behind two mooks is never the target of anything
while resources last - so every rule that only shows up when you hit the BIG one is unobserved
by a suite that looks exhaustive. The Keeper's answer to fire was exactly that rule.

**`SpellRow.page` is the ONE place a spell page is derived**, and it takes defs rather than
reaching for them, because `BattleLogic` may not name an autoload. The world does the Registry
lookup and the balance gate reads the files; both then call the same filter. A second
implementation of "which spells has this level reached" drifts silently, and the gate would be
balancing shipped fights against a page no player is handed.
