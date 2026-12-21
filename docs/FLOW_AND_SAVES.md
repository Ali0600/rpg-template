# Flow, title, settings and saves

Read before touching `Router`, `tools/flow_model.json`, the title or game over, `Settings`, `SaveManager`,
`SaveData`, `Migrations` or a save point. The state diagram itself is [FLOW.md](FLOW.md), which is generated.

Part of the engineering contract in [CLAUDE.md](../CLAUDE.md), and as binding as it is.

## The flow model

It exists because the knowledge of what a transition passes THROUGH lived only in scattered
code, and the question nobody asked - what does this new edge go through? - shipped a Continue
that replayed the game's opening conversation over the loaded save. The failure the gate is
built to catch is an UNDECLARED INTERMEDIATE STATE: an action that arrives where it promised,
having gone somewhere nobody wrote down.

**The edges are also walked in SEQUENCES, and a failing walk is shrunk before it is reported.**
Per-edge checking builds a world, drives one action and throws the world away, which is silent
about anything that only goes wrong the SECOND time - it found a pause screen and a shop screen
that were closed but never freed, and that went on eating the very key that opens them. So eight
seeded walks of twenty-eight steps run on ONE world that is never rebuilt between steps, asserting
the same trace and the same invariants after every step. `FlowWalk` (`tests/helpers/`) is pure -
a walk is a list of edge indices - so the planner and the minimiser are unit-tested with no scene
at all, and the minimiser is driven from OUTSIDE (offer a candidate, be told whether it still
fails) because only the suite can run one. **Cycle elision is the shrink move**: deleting the
steps between two positions in the SAME state is the one edit that cannot disconnect a walk, so
every candidate is drivable and a failed re-run means exactly one thing. It earned itself on the
first bug it saw, cutting a 24-step walk to `continue, open_pause, close_pause, open_pause,
close_pause`. Coverage is ASSERTED - every walkable edge must be driven by one of the seeds, or a
walk that never reaches a game over reports green about defeat.

**Two moves are two hops, and both are deliberate.** A defeat is `battle -> world -> game_over`
and leaving a game over for the title is `game_over -> world -> title`, because the screen being
left is torn down before the next is built - two full-screen views are never stacked. An EMPTY
trace is a legal answer: a warp re-enters a map from WORLD, and WORLD to WORLD is not a change.

**Every state change announces itself, including the ones that look like housekeeping.**
`reset()` and `to_title()` both go through `_to_base()`, which clears the stack and then calls
`set_state` - never assigning `_state` directly. `reset()` used to assign it, so map entry (and
therefore every boot, warp, load and restore) changed the state in SILENCE: the edge hiding
there was TITLE to WORLD, which is how a game starts. `set_state`'s no-op-on-same-state guard
is what keeps this from becoming noise - a warp resets WORLD to WORLD and still says nothing.
One `_to_base` rather than a stack-clear in each, because two literal clears in that file make
the mutant aimed at the first one ambiguous.

**A load must not travel THROUGH the beginning of a game to reach its middle.** `start_game`
and `boot_from_save` share `_build_game` and differ only in their last step: one enters the
start spawn fresh, the other restores a position. Continue from the title once called
`start_game` and then `restore`, which entered the START map with a fresh state on the way -
so the map-entry hooks fired against a player with no flags and the game's opening
conversation replayed over the loaded save. Two functions rather than a flag, because a
boolean that changes what a function's ending MEANS is two functions wearing one name.

## Title and game over

**A game is started FROM a screen, and losing can end back at it.** `TitleScreen` +
`TitleMenu` over an EMPTY world, in `Router.State.TITLE` - which was the router's boot state
meaning "nothing to drive yet" from M2 until M22. `world_scene._ready()` resolves which game is
running and then stops; New Game calls the same `start_game` a game-over restart does. It is an
overlay rather than a second scene because `_ready()` is the ONE place `GameSelect.resolve()` is
called, and a title scene with its own boot would be a fifth surface answering "which game is
this" - the exact failure GameSelect exists to prevent. `GameOverScreen` gained the Title row
its own class comment had promised since M13.

`SlotMenu` is the base both screens share: they differ in the wording of two rows and nothing
else, and two copies of "nothing saved is nothing to continue from" is one screen that
eventually offers a list of nothing. GDScript refuses to let a subclass redeclare an inherited
enum, so the game-over's third row is a named constant one past the shared ones.

**The title opens its cursor on a pressable row and the game over deliberately does not.** At a
title a dud first press is friction; at a game over the player has just lost and is already
pressing, so opening on "Start again" turns one more press into a restarted run. A scripted
session found that one within a minute.

## Settings

**A setting is not a save.** `Settings` owns `user://settings.json` - global, outside every
slot, surviving a new game and a deleted save. It carries no version: an unrecognised value falls
back to the default, and the next write repairs the file. Since M51 it holds a word per play choice
(`PlayChoices.AXES`: fights, movement, saving) beside the volume and the palette, and a setting now
decides which screen a fight opens - so it is redirected for a scripted session AND for any run of
the test runner, through ONE predicate, `GameSelect.is_scratch_run`, which `SaveManager.dir_for`
asks too. The runner's command line always names `addons/gdUnit4/` (measured: the `-s` path is in
`OS.get_cmdline_args()`), and a flag of our own is not an option because the runner refuses
arguments it does not know. The scratch settings file is emptied at boot the way the scratch saves
are: sessions run one after another, and one that chose the sword would hand it to every session
after it. `test_settings.gd` still ASSERTS the redirect is in effect before touching anything, and
no suite may put `SaveManager.base_dir` back to `DEFAULT_DIR` in its teardown - that undid the
redirect for every suite after it, and `test_saves` reads the suites' text for it.

## Saves

**Saves are per game, and `restore()` is the one way back in.** Slots live at
`user://saves/<game>/slot_N.json` and each save NAMES its game; the two are cross-checked on
every read and a file that disagrees is parked, never loaded. `peek()` is the slot list's
silent read - drawing a menu must not park files or announce loads - and it returns a
`SlotSummary`, so an unreadable slot draws as *damaged* rather than as *empty*. It used to
collapse both into one null, and "empty" is the one wording that invites saving over the row;
`save()` parks whatever it is about to overwrite either way. ONE object rather than an
`Array[bool]` beside the saves, because two paths answering one question drift and the drift
pairs one slot's data with another slot's verdict. The load page needed no change at all - it
already refused anything with no data behind it, and only the wording was missing. Escape opens
`PauseMenu`/`PauseScreen` from `WORLD` only. `restore()` is the
single path from a save into a world (`from_save` then `enter_map`), and `enter_map`'s third
argument is a restored position that nothing else passes. A `--qa-script=` run saves under
`user://qa_saves`, wiped at boot, so a play script neither reads nor overwrites real progress.

**A save records TILES, and that is a v10 migration.** `SaveData.tile` replaced `position`, and
the RENAME is the point: a style decides how many pixels a tile is, so a file recording pixels
describes a place only while nothing about the art changes - the demo's move to 32px tiles would
have put every existing save half way to where it was written, silently, on a map that still
parses. `Migrations.PRE_V10_TILE_PIXELS` is FROZEN at 16 (a historical fact about files on disk,
never a reading of the live style). `GameState.tile_size` is written by the world on entering a
map and by nothing else. `enter_map`'s third argument is therefore in TILES: only `restore()`
passes it, and `restore` cannot know the destination's tile size before the map is loaded. It
ends with `set_player`, because `from_save` converted with the size bound BEFORE the load - a
different number at a change of style - and that is the one line making state and body agree on
the frame the load lands. **A test of that guard must CROSS sizes and await no frame**: a load
that begins and ends at 32px gets the right answer by luck, and the physics tick would repair it
one frame later. Both traps were measured; the second showed up as a surviving mutant.

## Where a game may be saved

**WHERE a game may be saved is an axis, and `save_policy` is the whole switch.**
`GameConfig.save_policy` is `anywhere` (the pause menu's Save row, Pokemon's shape) or
`at_point` (that row is gone, and the `open_save` dialog effect is the only way to write one -
Dragon Quest's king, Final Fantasy's inn). It is the `sheets_from` shape one layer up: a
StringName checked against `SAVE_POLICIES` rather than an enum, because a `.tres` stores an
enum as the bare int it was written as and a third policy later would re-label every shipped
config. A typo'd value FAILS THE BUILD - the npc `behavior` rule, and for its reason: a policy
that silently reads as `anywhere` is a save point nobody can find beside a Save row nobody
removed, and both halves look correct on their own.

It governs WRITING only. Loading stays a pause-and-title verb under both, because a game that
makes saving a journey does not also make quitting one. The row is HIDDEN rather than refused:
a capability the game does not have is the `requires_item` case, which hides, not the
`spend_gold` case, which quotes a price out loud and says no.

**The player may choose it too, since M51**: a Saving row on the Options page, laid over the config
copy by `_effective_config` and read where it always was - `_saves_from_the_menu()`, each time the
pause menu opens - so it takes hold as the Options page closes. The game's own `save_policy` is the
default a player who never chose gets.

**Hiding a row means the cursor index is no longer the Row.** `PauseMenu._top_rows()` is the one
place that list is derived and `top_row(at)` the one place a cursor is turned back into a Row;
`confirm()` and the view's `_label_for` both go through it, or the drawing and the pressing
disagree about which row is the fifth one. With saving on, the list IS the enum - which is what
leaves every test and session that lands on a row by naming it (`move(Row.SAVE)`) pressing
exactly what it always pressed. The world answers `_saves_from_the_menu()` and hands the menu a
BOOL, never the policy word: knowing what `at_point` means is a config question and `PauseMenu`
may not ask one - the `_status_lines`/`_gear_rows` precedent.

**A save point is a `Router` state of its own, and `SaveMenu.confirm()` inverts the rule every
other slot list follows.** `PauseMenu` and `SlotMenu` both REFUSE a slot with nothing behind it,
because both are about loading; the same guard on a save page is the bug, since a first save is
aimed at exactly the row those two turn away. A damaged slot is writable too - `save()` parks
whatever it overwrites either way, and refusing would strand a player whose only slot went bad.
`SaveScreen` is a window over the live world (the counter's rule: a save point is somewhere the
player walked to) and draws its rows through `PauseMenu.slot_label`, the one place a slot has
ever been put into words. Its own state rather than the pause menu jumped to a page, because a
priest does not hand you your equipment.

`OP_SAVE` is opened DEFERRED, the `OP_SHOP` rule and for its exact reason: `_on_dialog_closed`
applies effects and THEN pops the dialog overlay, so a screen opened inline is the one that pop
closes - it lands the machine in `dialog` with an orphaned screen behind a finished
conversation, and nothing errors. Only a test that stages a REAL dialog close can tell the two
apart; the save-point tests that open the effect directly pass either way.

**A save point heals NOTHING, and that is research rather than taste.** Every free save point in
the genre restores nothing - Dragon Quest's king, Dragon Quest IV's church, EarthBound's
telephone (structurally: no HP-recovery opcode appears in any of the ROM's five save scripts),
Chrono Trigger's save points (the purchased Shelter heals, not the point). The one that heals
fully is Final Fantasy I's INN, a PAID rest that also saves - which is why a game wanting that
shape puts `open_save` on the innkeeper's yes beside `spend_gold` and `rest`, three keys on one
choice and no new mechanism. The demo's village already charges four gold for a bed; a free full
heal beside it would make the innkeeper a mistake. See `docs/GENRE_CONVENTIONS.md` §8, which is
binary-derived because three of these wikis are bot-blocked and one is paywalled.
