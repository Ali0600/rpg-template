# World, NPCs, items and money

Read before touching `ActorBody`, `Locomotion`, `GridWalker`, `NpcBrain`, `GameConfig`, `ItemDef`, `ShopDef`,
`GameState`'s gold, party or equipment, or an NPC on a shipped map.

Part of the engineering contract in [CLAUDE.md](../CLAUDE.md), and as binding as it is.

## Movement

**This game has no UP, and `ActorBody._init` says so.** `motion_mode = MOTION_MODE_FLOATING`,
which Godot recommends for top-down. The engine's default is GROUNDED, a platformer contract: it
classifies a surface by the direction you touched it FROM - above a floor, below a ceiling, the
side a wall - so a platformer can ask whether it may jump. Here screen-up is NORTH, so that
classification is about the compass while calling itself gravity. **An unset engine property is
not a neutral one; it is whatever genre the engine assumed.**

It shipped a bug: a body on a MOVING floor inherits its velocity, and top-down every actor is a
"floor" to anything touching it from above - so an NPC walking down into the player rode along
wherever he strafed at exactly his walk speed, while one walking UP into him was untouched,
because from below he was a ceiling and ceilings carry nobody. M13.4 fixed that narrowly by
clearing `platform_floor_layers`, switching off the one feature rather than the concept it hangs
off. **That clear is now GONE** - under FLOATING there is no floor to detect, so kept beside it
the line would be one no test could ever watch fail.

**The asymmetry is the argument, and it was measured rather than argued.** Along a VERTICAL wall
the modes slide identically (a 60-frame diagonal into a side edge moves the player the same
-67.9px under both). Along a HORIZONTAL one they do not: pressed diagonally into a north wall a
body covers 11.31px in 20 frames under GROUNDED and 14.96 under FLOATING, because GROUNDED calls
that surface a ceiling. North walls and east walls behaving differently in a game with no gravity
is the compass mistaken for gravity - the same mistake the NPC carry was. Where a body comes to
REST also moves, by 0.073px. `test_world_movement` pins that distance, because the test that
guarded this asserted only that the body slid AT ALL - true under both modes, which is how a
setting governing every wall in the game sat unexamined for eleven milestones.

**Two movement modes, and `place()` is the only teleport.** `GameConfig.grid_step` false is free
pixel movement; true is one press = one tile, and `grid_step_px()` answers the bound tile size. Both go
through `velocity` + `move_and_slide` and produce the same `Locomotion.Step`, so nothing
downstream can tell which is running. `ActorBody.place(at, facing)` is the ONE way an actor is
teleported — it cancels a step in flight *before* assigning the position, because abandoning
one afterwards resolves it against the cell the actor left, in the map it left.

**Since M51 the player picks the mode, and every map entry REBINDS the player.** `ActorBody.rebind`
is what `setup` calls, and what `enter_map` now calls for a player who already exists - which also
fixed a player who kept the first map's config and sheet after a warp or a load into a map at another
tile size. `ActorBody.snap_to_grid` stands a body that moves tile by tile on a cell centre it can
step to, its OWN cell first and then the nearest around it, because a body touching an NPC from the
south has its feet inside that NPC's cell; the world calls it after a restore and after a mid-run
switch. And moving tile by tile, `_check_triggers` waits for the step to LAND: the tile under the
feet changes half way through a step, and an encounter opened there halted the player back onto the
tile they had left.

**`move_and_slide()` picks its own delta** — the physics one inside a physics frame, the idle
one otherwise (pinned in `test_engine_assumptions.gd`). So never compute how far a call will
move something: end an operation by observing that it finished. This is also why the
integration suites can drive `apply()` by hand from a coroutine at all.

## Distances are in tiles

**`GameConfig` states every distance in TILES, and `at()` is the one binder.** `walk_tiles_per_second`
is 3.0, `interact_reach_tiles` 0.75, `body_tiles` (0.625, 0.375), `footstep_tiles` 0.875 - the same
distance at any art size. They used to be pixels, and the demo carried DOUBLE the template's
numbers (96, 24, 20x12, 28) because it is drawn at 32px where the defaults were written for 16.
Nothing enforced that doubling: a game at 24px needed six numbers re-derived by hand with no gate
to say they had drifted. `data/game_config.tres` now states none of them and inherits, which is
the most legible proof the change worked.

**The fields are renamed with their unit, and the accessors are named differently again.**
`config.walk_speed` is gone; the data is `walk_tiles_per_second` and the pixels come from
`walk_speed_px()`. That gap is deliberate and is the v10 lesson: had the accessor kept the old
name, `config.walk_speed` without parentheses would yield a **Callable** rather than a compile
error, and a missed reader would surface at runtime instead of failing the build. A rename with
the unit in it makes the compile gate enumerate every reader.

`GameConfig.at(tile_size)` returns a DUPLICATE with the size bound - never in place, or two maps
at different scales would fight over one authored resource. `world_scene.enter_map` is the only
caller, beside `GameState.tile_size` because they are the same fact from the same source, and on
every map entry because a warp can cross into a map drawn at another scale. An unbound config
(`_tile_size == 0`) `push_error`s and answers as if 16: a fallback that fires here is a real
fault, never a mode. This is also what keeps `Locomotion`, `GridWalker`, `Interactor` and
`ActorBody` pure - they have no tile size and must not acquire one, and binding it into the
config an actor already holds changes no signature and reaches no autoload.

**`grid_step` is a bool, and a step that is not a tile is now unrepresentable.** It was
`grid_step_pixels`, a DISTANCE, because "a flag would still need the tile size from somewhere" -
so `GameManifest` had to cross-check the step against the start map's tile size, since a step that
is not a tile lands the player between tiles forever. A bound config already knows, so that
cross-check, the "a negative grid step" refusal and both their mutants are gone: the rules became
unrepresentable rather than unenforced.

**`NpcBrain`'s arrival margin is per TILE**, because what "close enough" means is set by how far
a body travels in a frame. `1.5 / 16.0` is exact in binary, so a 16px map still gets precisely
the 1.5 every shipped session was recorded against. `Qa._assert_position` reads
`GameState.tile_size` rather than a literal, and the `tile_size` step key is GONE: a session
stating its own would keep passing after a map changed style, reporting on a tile that has moved.

**A suite that names the demo's style or tile size goes stale as a REFUSAL.** The editor
round-trip suites spelled `dusk16` into their coupling checks, so the day the maps changed style
every one of them reported every map as painted against the wrong bank - a true-looking failure
of the translator. They read the map's own style now. Same for `test_world_npcs`, which built a
test brain at 16 and worked out its waypoints at 16: the pair cancelled, and the suite was
passing against a world drawn at neither size.

## NPCs

**An NPC's behaviour is data, and a moving one is driven by the player's own code.**
`behavior` on a map's npc record is `static` (the default), `wander` (bounded drift around
where it was placed) or `patrol` (an authored `path` of tiles, `loop` or ping-pong).
`NpcBrain` is pure and has NO CLOCK - it answers with an INTENT VECTOR, the same axis pair a
keyboard produces, so a walking NPC goes through the same `Locomotion`/`GridWalker`/`ActorBody`
the player does. Dwelling counts FRAMES; a wall-clock dwell would make a play session depend
on how busy the machine is. Draws come from a `SeededRng` keyed on game+map+npc id, never a
clock - the world had no per-frame randomness before this and still has none that a rerun
cannot reproduce.

`_drive_npcs()` sits BELOW the `Router.player_can_move()` early return, and that placement is
the whole design: a dialog, the pause menu, a fight or game-over stops the town as well as the
player, so a speaker cannot wander off mid-sentence. It is a placement rather than a line, so
no mutant can express it - `test_world_npcs.gd` proves it by moving the call above the gate.
NPC footfalls are read and DISCARDED, or a town of walkers plays footsteps the player cannot
place. **A `static` NPC is never given a brain at all**, which matters beyond cost: several QA
sessions use shipped NPC bodies as walls (the warden at village [5,3] stops every northward
leg), so a shipped NPC that started wandering would break sessions that look unrelated. A
typo'd behaviour FAILS THE BUILD rather than standing still, and a patrol waypoint in a wall
or on a warp is refused - an NPC parked on the only exit is a door that cannot be used.

**A shipped NPC is a WALL, so a new one is placed against the sessions.** The chronicler stands
at village [1,2] and is `static`, and both facts are load-bearing: several sessions use bodies as
stops, and `write_it_down.json` uses HIM as one - north out of the spawn is stopped by the
warden, west by the map edge, north again by the chronicler, so the whole walk arrives facing him
with no counted leg anywhere. A wandering save point would break sessions that look unrelated.

## Items and gear

**Items are a template noun, and every effect has ONE sink.** `ItemDef` under `data/items/`
(picked up by `Registry` from its `class_name`), `Inventory` pure beside it, and a snapshot
`Dictionary` at every seam - a hook, a save, a map file. `requires_item` sits beside
`requires_flag` on objects, warps and dialog choices, and wherever a refusal can happen a
`locked_dialog` is required. **A take implies a requires**: `Interaction.decide` and the runner
both refuse before appending anything, so an effect list is all-or-nothing and `once` never
records a chest that gave nothing. Gifts go on dialog CHOICES, never nodes (a node has no
condition and no memory, so a loop hands over a second key); the once-idiom is `set_flag X` +
`hidden_if_flag X` on the same choice. `world_scene._apply_effects()` is the only place any of
it reaches live state - `_on_dialog_closed` goes through it too.

**Gear is a MODIFIER, never a stat, and it never leaves the bag.** Player attack and defense
are DERIVED (`CombatDef.attack_at(level)`), so equipment cannot be stored as a stat without
two sources of truth for one number; it arrives at `BattleLogic.of()` as two already-summed
ints, because that class may not reach the Registry. The world resolves them (`_equip_mod`),
which is the `_battle_items`/`_item_rows` precedent. `GameState.equipment` is slot -> item id
and the item STAYS in the inventory - equipping marks it, so the bag remains the one list of
what the player has, and a swap has nothing to put back. `take_item` clears the marker when
the last copy leaves by ANY path, because a slot map pointing at a phantom re-arms the moment
another copy is picked up; `SaveData.problems()` checks the same invariant against the file
itself, since a hand-edited save can describe a player who cannot exist.

## Money, shops and inns

**Money has ONE writer and a spend is refused, never clamped.** `GameState.gold` sits beside
hp/xp, but zero is a REAL value there (broke) rather than the "unset" hp uses, so it is a
plain field with a plain default. `give_gold`/`spend_gold` are the whole vocabulary and both
report whether they happened; a spend beyond the purse returns false and moves nothing,
because clamping turns "could not afford it" into "bought it and has nothing". Gold therefore
cannot go negative by construction rather than by a check somewhere downstream. An enemy's
`gold` rides the same collected effect list a fight already uses, so a DEFEAT - whose effects
the world discards wholesale - still pays nothing, and "a fight never writes" is untouched.
The purse is drawn on the pause screen as a READOUT, not a row: the cursor cannot land on it,
so every test that names a row by its enum stays aimed at the same row.

**Money can leave through a conversation, and a refusal is SAID.** A dialog choice carrying
`spend_gold` is checked against the purse before anything is collected, and a choice that
charges MUST carry `poor_next` naming a node - the `locked_dialog` rule applied to
conversations. This is the one requirement that is shown-and-refused rather than hidden:
`requires_item` hides, because offering to hand over what you are not carrying can only go
wrong when taken, but a price is quoted out loud and a player who says yes to one they cannot
meet has to hear why not. The check counts what earlier choices in the same conversation have
already committed, for the reason `_flag_known` counts flags earned earlier - nothing has
reached live state yet, so two spends would otherwise both be checked against an untouched
purse. `_collect_reachable` follows `poor_next` too, or every correct refusal fails the build
as unreachable.

**A shop is a `ShopDef` and a dialog CHOICE, and `price = 0` means not for sale.**
`data/shops/<id>.json`-shaped `.tres` lists item ids; the price lives on the `ItemDef`, so two
keepers cannot disagree about what a tonic is worth. Zero is the DEFAULT, which is what keeps
quest items off both counters - a key that can be sold is a door that can be locked for the
rest of the run, and the failure lands hours later. `ShopMenu.tradable()` is that rule, once,
so the buy page and the sell page cannot drift. A keeper is opened by `"open_shop": "<id>"` on
a dialog choice, and the arm in `_apply_effects` DEFERS the open: `_on_dialog_closed` applies
effects and then pops the dialog overlay, so a counter opened inline would be the thing that
pop closed. The menu is the only affordability check; `spend_gold` behind it is the invariant,
and it says so loudly rather than overdrawing anyone.

**A rest is a full heal, through the one party writer.** `{"op": "rest"}` carries no amount:
what "full" means is the running game's own `CombatDef`, which is why it cannot live in a
dialog file or a menu. It goes through `set_party`, which takes all three numbers because
they are one fact, so a rest hands xp and level back unchanged and moves only the hp - the
`_ensure_party` shape. A game with no `CombatDef` has no notion of full and nothing to heal,
so the op says so rather than quietly doing nothing. Deliberately NOT a parameterised
`heal(amount)`: a partial heal is a field-item verb this template does not have.

**An inn is a CONVERSATION, and the night is the thing the player experiences.** Not a counter:
the genre's innkeeper greets, names a price, asks yes or no and fades to black - there is
nothing to browse, so an inn is a dialog carrying `spend_gold` + `rest` + `poor_next`, and it
needs no `InnDef`, no menu and no list. `RestScreen` is the whole surface, and it exists
because the heal is not what a player experiences - the night is; a rest that snapped from
wounded to full with no beat between would read as a menu transaction. It is opened DEFERRED,
the `open_shop` precedent exactly, and it is a `Router` state so nobody can walk out through
the middle of a fade. Its frames come from `GameConfig`, never seconds. Kept as a rest screen
rather than a general fade because there is one caller; the day a second wants it is the day
it becomes a `FadeScreen`.
