# RPG template — engineering rules

**This file is the contract.** If a rule here conflicts with your instinct, the rule wins.

This repo is a *template*, not a game. Everything in it exists so that building a new RPG
means editing `data/` and writing gameplay — never rewriting movement, sprites, saves or
the boot sequence. A change that makes the template more specific to one game is a
regression, however good that game looks.

## 1. Hard rules

- **Typed GDScript everywhere.** `untyped_declaration` and `unsafe_method_access` warnings
  are on. No C#.
- **Art is data, with no exception left.** Colours, palettes, cell sizes, frame counts and
  outline rules live in a `SpriteStyle` resource under `data/styles/`. A colour literal in
  `scripts/world/` or `scripts/ui/` is a build failure (`tools/lint_rules.gd`). **Terrain is
  authored the same way characters are** - a `TileBank` under `data/tiles/` in the rig's own
  `.`/`1`/`2`/`3`/`o` alphabet, one bank dressing every style. It was a `const TILES` in
  `TileGen` drawn by five hardcoded routines until M16, and the cost was legible: no routine
  could draw a door, so the quest's cave was built out of grass-world tiles. **Imported art is
  the one exception, and it has a name:** a style whose `sheets_from` is `lpc` shows pixels the
  artists drew, converted from a Universal LPC export, and a bank whose `pixels_from` is `files`
  cuts its ground out of art somebody drew. What stays data is WHERE it comes from and what it
  may be LICENSED under, and both are gated
  (`docs/IMPORTED_ART.md`).
- **Sound is data too, and generated the same way.** A cue's SHAPE is a row in
  `data/banks/<id>.json`; its VOICE is a `SoundStyle` under `data/sounds/`. Three voices share
  one bank the way three sprite styles share one rig. Template code never names a cue as a
  string — `Sfx.Cue` is an enum, so a typo is a compile error rather than a warning nobody
  reads at the moment the sound should have played.
- **Numbers live in data, not code.** A literal in a script that a designer would want to
  change is a bug. Speeds, reaches and timings come from `data/game_config.tres`.
- **Randomness is seeded.** `SeededRng` only. `randi()`, `randf()`, `Array.pick_random()`
  and `Array.shuffle()` draw from a global generator nobody seeded, which silently breaks
  every "same seed, same sprite" guarantee. The linter fails the build on them.
- **Directions come from `Dir`.** Canonical order is `down, left, right, up`, everywhere,
  forever: sheet rows, animation names, facing values. A raw `"left"` in a script is a
  build failure.
- **No logic in `.tscn`.** Scenes hold views.
- **A player-facing surface is researched before it is built, against
  `docs/GENRE_CONVENTIONS.md`.** Read that surface's section first; if it is thin, do the
  research and thicken it BEFORE writing the screen. Two milestones shipped fully-green
  surfaces the person who asked for them rejected on sight - a shop that was three lines of
  text, and equipment folded into the bag - because the reference pass was skipped, and then
  because it was scoped to a feature's mechanics rather than to its PLACE. No gate can see a
  screen missing half of what its genre gives it. The question is "where does this live and
  what sits beside it", not only "how does it behave".

## 2. Architecture

```
scripts/spritegen/  pure RefCounted, deterministic, NO node access — the sprite generator
scripts/soundgen/   the same, for sound: synth, sound_bank, sound_source + two impls
scripts/util/       dir, sfx, json_file, seeded_rng, hashing, lint_core, content_scan,
                    game_scaffold, image_file + sound_file (build-time, never shipped)
scripts/data/       Resource types (SpriteStyle, SoundStyle, CharacterSpec, GameConfig, SaveData, EnemyDef, CombatDef…)
scripts/world/      Locomotion + GridWalker + NpcBrain (all pure) + the nodes that apply them
scripts/ui/         DialogRunner + DialogBox, PauseMenu + PauseScreen,
                    BattleLogic + BattleScreen, GameOverMenu + GameOverScreen (pure + view)
scripts/autoload/   EventBus Registry GameState SaveManager Router AudioBus Settings Qa
scenes/             views only
data/               all content: games, styles, rigs, tiles (terrain art), characters,
                    maps, dialog, items, enemies, combat, banks (cue shapes), sounds (voices)
games/<id>/         a game's OWN code: a GameHooks subclass, and nothing generic
assets/generated/   build OUTPUT of tools/gen_sprites.gd — never hand-edited
```

Signals up, calls down, through `EventBus`. Autoloads hold state, scenes hold views; a view
never assigns `GameState.x` — it emits and the owner responds. One writer per piece of
state.

**Which game runs is data, not code.** `data/games/<id>.tres` (`GameManifest`) holds the first
map, the spawn, the player's character, the config and the controls hint. `GameSelect` picks
one: `--game=<id>` beats the `application/config/game` project setting, which beats "there is
only one game". Nothing in `scripts/world/` may name a map, a spawn or a character again.

**Gameplay goes in `games/<id>/`, never in `scripts/`.** A game's code is a `GameHooks`
subclass named by its manifest. It is handed a `GameContext` and **may not name an autoload** —
naming one removes a file from the per-file parse gate AND `compile_all.gd`, so it would leave
two of the four gates silently; `LintCore.RULE_AUTOLOAD` fails the build on it. Hooks read a
snapshot and append effects; `world_scene._apply` is the single place any of it reaches live
state. `on_interact` returning `false` means "not mine" and the data's own behaviour runs — a
game is additive or it is not using this seam.

**A view asks for a sound; it never plays one.** Every screen carries
`signal sound_wanted(id)` and `world_scene._on_sound_wanted` is the single place that reaches
the speaker - the `_apply_effects` shape, for audio. Two reasons, and the second is the one
that bites: `check.sh`'s per-file parse gate skips any file whose TEXT contains an autoload
name, so a view calling the audio singleton silently drops itself AND every suite that depends
on it out of that gate. **Naming it in a comment is enough to do this** - which is how the
signal came to exist. Pure classes (`BattleLogic`) go one step further and COLLECT cues for the
view to drain, because a fight's cues must survive a defeat, whose effects are discarded.

**The flow is DATA, and it is updated before the code that changes it.** `tools/flow_model.json`
declares every state, what must be true while the machine is in it, and every way between them -
including the EXACT sequence of `flow_changed` events each move may emit.
`tests/integration/test_flow_model.gd` drives all of it through the real world scene and fails
when the recording differs, so the model is checked rather than believed; membership is asserted
both ways, so a new `Router.State` with no row in the model fails the build. `docs/FLOW.md` is
drawn from it by `tools/gen_flow_doc.gd` and drift-gated - a picture, never a source.

**Do not give an autoload a name that ends another identifier.** `compile_all.gd` decides what
to skip by looking for `Name.`, and `Settings.` occurs inside `ProjectSettings.` - nine files
silently left the compile gate, reported only as a count going up. The matcher now requires a
whole identifier; the hazard is the naming, so check a new singleton's name against the engine's
own globals.

**Godot silently drops unknown `.tres` keys** - no error, no warning, no failed load - so a rename
that forgot `data/game_config.tres` would leave every value at its script default. Here that is
invisible, because the defaults are numerically right. `test_game_config.gd` therefore gates the
FILE naming no removed field, not the values being correct.

**The sprite contract is PNG + `<name>.sheet.json`.** Nothing engine-specific is committed
as art: `SpriteFramesFactory` turns that pair into a `SpriteFrames` at runtime. This is the
seam that lets a procedural rig, a downloaded pack or an AI generator feed the same game.

**The rest of this section lives in topic docs, and they bind exactly as this file does.** Before
changing something in the left column, read the doc on the right: each holds the rule, the
measurement behind it and the test that guards it.

| Before you touch | Read |
| --- | --- |
| `GameSelect`, `GameScaffold`, `tools/new_game.*`, `games/<id>/`, a manifest, a content gate | [docs/NEW_GAMES.md](docs/NEW_GAMES.md) |
| `Router`, the flow model, title, game over, `Settings`, saves, migrations, save points | [docs/FLOW_AND_SAVES.md](docs/FLOW_AND_SAVES.md) |
| tile banks, `TerrainEdges`, `MapData`, `data/tiles/`, `data/maps/`, Tiled or LDtk | [docs/TERRAIN_AND_MAPS.md](docs/TERRAIN_AND_MAPS.md) |
| anything in `scripts/ui/`, prompts, the input map, palettes, options, shop, credits, a layout audit | [docs/SCREENS.md](docs/SCREENS.md) |
| either fight resolver, `CombatDef`, enemies, spells, party, statuses, the balance gate | [docs/BATTLE.md](docs/BATTLE.md) |
| movement, `GameConfig`, NPCs, items, gear, money, shops, inns | [docs/WORLD_AND_ITEMS.md](docs/WORLD_AND_ITEMS.md) |
| `AudioBus`, music, cues, voices | [docs/AUDIO.md](docs/AUDIO.md) |
| `LpcImport`, `LpcCompose`, `data/imports/`, licences, sheet clips | [docs/IMPORTED_ART.md](docs/IMPORTED_ART.md) |

New detail goes in the topic doc, never here: this file loads in every session and holds at most
40,000 characters (`wc -m CLAUDE.md`).

## 3. Testing

**Every gate ships with a proof that it fails on the input it exists to catch.** A
validator that has only ever passed is decoration.

- Pure logic (`spritegen/`, `Locomotion`, `DialogRunner`, `MapData`) is `RefCounted` and
  tested with no scene tree. Node behaviour uses gdUnit4's `scene_runner`.
- Mutants are mandatory: a rule with no row in `tools/mutants.tsv` is a rule nobody has
  proven is tested. `NOT APPLIED` means fix the pattern, never delete the row. A pattern must
  match exactly ONE line, and `tools/mutants_aim.sh` checks every row on every `check.sh` run —
  because writing NEW code is what breaks an old mutant's aim: repeat a line one anchors on and
  sed silently retargets it at your function. Fix by making the two lines differ (rename a
  local), never by loosening the pattern.
- Gates run **unpiped** — `cmd | tail` exits with `tail`'s status, so a failing gate
  reports success.
- Autoloads outlive a suite: call `GameState.reset()` in `before_test`. **So does the root
  WINDOW**, which a 32px style grows to 640x360 - `world_scene._exit_tree` puts it back as the
  scene leaves the tree, because eleven suites boot a world and the one that remembered to
  restore it in `after_test` was the only one where the rule was true. A shared global asserted
  at an arbitrary point in a run is order-dependent by construction, and suite order is sorted
  on APFS and hash-ordered on ext4: that combination passed locally every time and failed on the
  runner about half the time.
- Assert on simulated frames, never wall-clock time. In a suite with no `scene_runner` that
  means `await get_tree().physics_frame`, not `await_millis()`: under load a millisecond
  spans no physics frame at all, and "the player did not move" becomes a fact about how busy
  the machine is. It fails as a mutation BASELINE FAILURE, which reads like a broken test.
- A simulated `InputEventAction` needs its matching RELEASE, the way `Qa.press` inserts one.
  An action left held is still held at the next press, and the engine sees no change.
- **`pad_press`, `stick` and `key_press` press REAL events through the input map**, and
  `assert_prompt` reads what is drawn; `press` is an action and says nothing about a device.
  `play_from_the_pad.json` is the one session that proves a pad button reaches the game, and it is
  in `pack_check.sh`'s list because the pack's input map is the deployed one.
- **Never navigate a menu by counting presses.** `move(PauseMenu.Row.SAVE)` and not `move(1)`:
  inserting a row re-aims every counting test at whatever now sits there, silently and while
  still passing. M12 turned a "refuse to load" test into one that SAVED a slot that way. The
  two places that DO count - `_to_the_third_slot()` and the QA sessions, which drive real
  keys and have no enum to name - write the count out with the row list in a comment above
  it, so inserting a row moves them deliberately. M20 inserted Equipment and then Status,
  and paid exactly that price, in three files, twice, on purpose.
- **A rule the shipped content cannot distinguish belongs in a suite of its own.** Two driver
  rules survived mutation against the content suite and neither was dead code: the shipped bag
  EMPTIES, so a driver that only ever wants the first row still exhausts that stack and reaches
  the next, and one that drinks at full health still stops when there is nothing left. Read a
  survivor as "the content masks it" before "the guard is decoration" - `test_battle_driver.gd`
  exists for exactly that, and pins those rules against a bag that outlasts the fight.
- **Select the last row of a page with one press UP, not N presses down.** Counting is what
  CLAUDE.md already warns about for suites, and it is worse here: a QA script has no enum to
  name, so a miscount is silent. Wrapping onto the last row is one deliberate press.
- **A QA leg is held until a WALL or a BODY stops it**, never for a computed number of tiles.
  An arriving hold carries the player onward into the next map, so a leg that follows a warp
  must re-anchor against geometry rather than assume where the last one left off. The one
  legitimate count is "enough frames to reach the row a door is on" - past it is fine, because
  a warp fires on arrival.

Before writing a play session or photographing the game, read [docs/QA_SESSIONS.md](docs/QA_SESSIONS.md):
`fight_well`, `assert_foe_hp`, `assert_status`, and why a `screenshot` is never the last step.

### GDScript rules that are not optional here

- `--check-only -s <file>` is a parse, not a compile: it cannot resolve types from other
  scripts, and it cannot run at all for a script naming an autoload. `tools/compile_all.gd`
  and `tools/smoke_boot.gd` cover those two holes.
- gdUnit4 exits **100** on a failed assertion, and **0** when a discovery-time parse error
  crashes it — so `check.sh` greps for `handle_crash` and compares suites-ran against
  suites-on-disk.
- Never alias a project class in a `const` inside a test suite; it crashes the scanner.
  Aliasing an **enum** (`const D := Dir.D`) is fine. Typed helpers live in `tests/helpers/`.
- `Image.flip_x()` returns nothing and mutates in place. `var left = right.flip_x()` binds
  null and mirrors the original.
- Use `Image.create_empty`, `set_pixel`, and compare colours as `to_rgba32()` ints.
  `blit_rect` overwrites alpha; `blend_rect` blends floats and produces off-palette values.
- JSON has no integers. Cast every number you read, and `Array.assign()` into typed arrays.
- **`Array[StringName].sort()` orders by the interned POINTER, not the text.** Four style ids
  "sorted" that way came out `dusk16, nes16, lpc32, gb16`, and Sprite Lab cycled them in that
  order for months with nothing to notice. Sort ids with a `String` comparator
  (`ArtFixtures.by_text`), or keep them as the `String` paths `ContentScan` already ordered.
- **`str()` of an array of strings ESCAPES the quotes inside them**: `["it's"]` prints as
  `["it\'s"]`, so `assert_str(str(problems)).contains("'psd'")` can never pass and reads as the
  rule not firing. Join the array (`"\n".join(problems)`) before asking what it contains.
- Adding an autoload changes what the parse gate skips: `check.sh` and `compile_all.gd` both
  derive that list from `project.godot`, so add the singleton there and cover it in
  `smoke_boot.gd` — never by editing a list in a tool.
- A new `class_name` script is invisible to gdUnit4 until `--import` has run — the failure is
  `Could not find type "X" in the current scope` at discovery, which reads as a typo. Run
  `Godot --headless --path . --import` after adding one. `check.sh` does this as step 1.
- Running gdUnit4 by hand needs `--ignoreHeadlessMode -c`, or it refuses with `Abnormal exit
  with 103` and no test output at all.
- `mutants.tsv` patterns are EXTENDED regexes, so `+` is a quantifier: `_index + delta` matches
  nothing and fails as `PATTERN-NOT-FOUND`. Escape it. **A bare `)` is worse than wrong, it is
  wrong somewhere else**: a lone paren with no group open is undefined in an ERE, so BSD sed
  (macOS) takes it as a literal and matches while GNU sed (the runner) does not - the row aims
  perfectly here and goes STALE in CI twenty minutes later. `mutants_aim.sh` now refuses a bare
  paren on either platform, which is the only reason this is a note rather than a recurring bug.
  **A literal TAB in a pattern is the same class of hazard one layer up**: the file is
  tab-separated, so a tab inside the sed expression silently ends the column and the rest of the
  row becomes the suite and the label. Anchor on text rather than on leading indentation -
  `mutants_aim.sh` reports it as STALE, which reads as a rotted pattern rather than as a
  mis-parsed row.
- **`LintCore.SOURCE_ROOTS` is the one list of directories this project owns.** The linter
  and `compile_all.gd` read it; `check.sh`'s parse gate keeps no list at all and excludes
  what is not ours. A new top-level source directory goes there and nowhere else, and
  `test_lint_core.gd` fails until it does.
- **Content is discovered through `ContentScan`, never a hand-rolled `DirAccess` walk.**
  Four of those existed and disagreed about recursion, so content one directory down was
  registered by the game, never generated, and the art-drift gate passed having compared
  nothing. Results are sorted because the generator's output order must not depend on the
  filesystem.
- **Ask the loader, not the filesystem, whether an imported or remapped asset exists.** An export
  carries a `.wav` or `.png` as its `.import` sidecar plus the engine's converted copy, and a `.tres`
  as a `.remap` to a binary one - never the file itself - so `FileAccess.file_exists` on those paths
  is false in every shipped build while `load()` works. `GameManifest.problems()` and
  `QuestHooks.problems()` asked it that way, and every web boot printed six errors about sounds and
  an item the sessions were using. `ResourceLoader.exists` is the question for anything imported;
  `FileAccess` is right for JSON, which is packed as-is, and for `user://`. **No res:// test can tell
  the two apart**, so `Qa` ends every session by asking the running game's own `problems()`
  (`_end_of_session_checks`, beside the unknown-sound check), and `pack_check.sh` plays sessions from
  the pack.
- **The deployed web build cannot be driven by browser automation.** Godot maps web input
  from `KeyboardEvent.code`; the automation available here sends trusted events with an empty
  `code`, and hand-built events with a correct `code` arrive untrusted and are ignored. A
  screenshot proves it renders and the console proves it booted — playability needs a human.

## 4. Commands

```bash
tools/check.sh                 # import, lint, parse, compile, tests, boot, art drift, play
MUTANTS=1 tools/check.sh       # + prove every gate bites (milestone close)
tools/mutate_check.sh --list   # what each mutant claims to cover
tools/mutants_scope.sh         # the mutants THIS branch's diff could have broken
tools/ci_changed.sh            # would this change run the gate? (the docs rule, runnable)
tools/pack_check.sh            # export the .pck and PLAY it - the artifact, not the source tree
tools/fetch_godot.sh           # the pinned engine, checksummed - what all three CI jobs run
```

Before changing a tool, a workflow, the export preset or the engine version, or using the
`godot-live` MCP server (its addon is never committed), read [docs/CI_AND_TOOLING.md](docs/CI_AND_TOOLING.md).

```bash
tools/map_io.sh --out=tiled --dir=build/maps
tools/map_io.sh --out=ldtk  --dir=build/maps
tools/map_io.sh --in=build/maps/quest_village.tmj
tools/map_io.sh --verify                       # check.sh step 6d
tools/lpc_compose.sh docs/lpc_designs/the_road.json --preview=build/hero.png
tools/lpc_compose.sh docs/lpc_designs/the_road.json --out=data/imports/lpc32/quest_wanderer
tools/fetch_tiles.sh data/tiles/lpc32.json      # the art an imported bank cuts from
tools/new_game.sh --id=<name> [--style= --movement=grid --save=at_point --combat=turns --hooks]
```

**Through the `.sh` wrapper, like `check.sh` and `pack_check.sh`** - it resolves the engine
through `_engine.sh` (honouring `GODOT_BIN`), so nobody types the app's path and nothing breaks
when the app moves. `build/` is gitignored, so an export leaves the tree clean. The underlying
`-s tools/map_io.gd` form still works if you want to name your own engine binary.

**Write every flag as `--flag=value`.** The space form is REFUSED out loud rather than ignored,
which is the 2026-08-04 lesson made into a guard: a value written after a space lands in a
positional slot while the option keeps its default, so the run reports on a configuration nobody
chose.

**Do not re-raise "go and open one in LDtk" as work.** It was weighed and declined; the Tiled
pass is the evidence the shared design is sound, since both translators are the same shape and
the one bug found applied to both.

**Anything driven by frames gets `$GODOT_FRAMES` (`--fixed-fps 60`), from `_engine.sh`.**
Headless does not mean fast: the engine still paces its main loop against the wall clock, so a
play session that takes a player three minutes took the gate three minutes. The flag pins every
delta at 1/60 AND stops waiting for real time between frames. It changes nothing a gate can
see - these harnesses count physics frames, never seconds - which is why the ten play sessions
give byte-identical logs with it and without, the suite returns identical verdicts on all 595
tests, and all 226 mutants are still killed. The whole gate went 7m35s to 27s. Do NOT add it to
the generators; they quit in their first frame.

**A WINDOWED run of a QA script needs the flag too, or it is a different session.** Driving a
play script with `--rendering-driver opengl3` to photograph it, WITHOUT `--fixed-fps 60`,
diverged from the headless run and failed assertions the gate passes - the waits count physics
frames, and an unpinned main loop spends them differently. Pass it whenever a session is
watched or screenshotted, which is also the answer to "why does the player walk so slowly in
that window".

**`mutants_scope.sh` reads the COMMITTED diff against `origin/main`**, so uncommitted work selects
nothing and says `no changes against origin/main`: commit first, or pass `--files`. Before pushing,
prove every row it selects, not only the rows you added - M50.1's depth order made an EXISTING mutant
equivalent, and only CI's sweep noticed.

**Open the PR and walk away.** `gh pr merge --auto --squash` merges it when CI goes green;
polling is how a session gets spent. This needs a required status check on `main` - without
one, `--auto` merges immediately, which is the trap. The repository is squash-only (merge
commits and rebase merges are off), so a bare `gh pr merge` or a click in the UI cannot land
something the history was not written for.

**Write a commit message or a PR body to a FILE and pass `-F`, never `-m "..."`.** Every message
here is multi-paragraph prose full of backticks, `!=` and `${}`, and a double-quoted shell string
eats all three: backticks RUN as a command substitution and `!` history-expands under zsh. The
failure is silent and lands in history - two clauses vanished from a commit message here before
anyone looked, and the amend is only cheap while the branch has no PR. `gh pr create --body-file`
is the same rule for the same reason.

```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . -s tools/gen_sprites.gd
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . -s tools/gen_sounds.gd
```

Drive the real game from a script, or photograph it. QA scripts live under
`tests/fixtures/qa/<game>/` and `check.sh` runs every one with `--game=<that directory>`, so
a new script needs no edit to the gate. A directory that names no game runs with no `--game=` at
all, which is the deployed page's shape and the only way a session meets the title's Switch game row
(none does since M51 retired the second game); `pack_check.sh` and `mutate_check.sh` apply the same
rule:

```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . -- --qa-script=res://tests/fixtures/qa/quest/talk_to_npc.json --game=quest
```

Other headless tools: `setup_input_map.gd` (the readable spec of the input map - NEVER re-run, since
`ProjectSettings.save()` strips every comment from `project.godot`; edit the `[input]` text by hand,
and `test_prompts` holds it), `lint_rules.gd`, `compile_all.gd`, `smoke_boot.gd`, `screenshot.gd` (needs a real
rendering driver, so not headless and not in CI). `tools/_engine.sh` resolves the engine;
`GODOT_BIN` overrides it. The Godot MCP is an accelerator for interactive work, **never** a
dependency of the build.

Anything that needs the running game — the world, the player, the router — must be driven by
a `Qa` script rather than by `-s tools/x.gd`: in `-s` mode the autoload singletons are not
registered as identifiers, so a scene whose script names one will not even load.

## 5. Generated art and sound

`assets/generated/**` is output. Edit the rig (`data/rigs/*.json`) or the style
(`data/styles/*.tres`), re-run `gen_sprites.gd`, and commit both together — `check.sh`
regenerates and fails if the committed PNGs disagree with what the generator now produces.
Sound works identically: edit `data/banks/*.json` or `data/sounds/*.tres`, re-run
`gen_sounds.gd`, commit the WAVs.

**Imported art is regenerated the same way, from the generator's own files.** Replace
`data/imports/<style>/<id>/sheet.png` + `character.json` (the recipe is in
`data/imports/lpc32/README.md`), re-run `gen_sprites.gd`, and commit the folder together with
what it produced - the sheet, its JSON, `credits.json` and `LICENSE.txt`.

**Commit the `.import` sidecar with every generated file.** An imported asset ships as its
sidecar plus the engine's cached copy; the original file is not packed, so a `.wav` or `.png`
without one works locally and is simply absent from the web build.

**The generator may not call `sin`, `pow` or `exp`.** IEEE-754 pins `+ - * /` to the same
result on every machine and libm pins nothing, so a transcendental anywhere in the render path
can make the committed bytes differ between this Mac and the Ubuntu runner — turning the drift
gate red for a reason nobody can reproduce. Waveforms are built from arithmetic and integer
noise, deliberately.
