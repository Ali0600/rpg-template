# New games

How a game is chosen, scaffolded, hooked and gated. Read before touching `GameSelect`, `GameScaffold`,
`tools/new_game.*`, `games/<id>/`, a `GameManifest`, or a gate that walks a game's content.

Part of the engineering contract in [CLAUDE.md](../CLAUDE.md), and as binding as it is.

## Which game runs

**When nothing chooses, a person does — never a guess.** `GameSelect.choose()` returns `""` when
there is more than one game and nothing picked between them, and the world then OFFERS them
(`GameSelect.unresolved()`, `world_scene.offer_games`): the title gains a Switch game row, appended
last, that reopens it on the next game - name, look, voice, music and slots all come from `_offered`
already - with the cursor still on the row. `resolve()`, which has nobody to ask, still refuses, and
the world does not call it while offering, or every boot would print that refusal. The shipped
`config/game` is empty, so a build carrying one game boots it and a build carrying two asks; naming a
game there boots it and hides the row, and `--game=` beats both, which is why no scripted session in a
game's own directory ever meets it. A guessed game presents as the game you meant to run behaving
strangely, which is the whole reason for any of this. **Since M51 the build ships ONE game**, so the
deployed page opens its title with no Switch game row, and how to fight is a row on the Options page
instead (`docs/SCREENS.md`). The rule is kept, and proven on two fixture manifests under `tests/fixtures/games/`:
`test_title` points `GameSelect.root` at them BEFORE it instances the world, because `_ready` reads
them. A suite about the chosen-game boot still names its game in `application/config/game`, so it
keeps proving that boot the day a build carries two again. In M50, while two shipped, `test_title`
went through the picker while claiming the one-game boot, and only the full mutation sweep noticed.

## Scaffolding a new game

**A NEW GAME IS A COMMAND, AND `GameScaffold` DECIDES IT WITH NO DISK IN SIGHT.** `plan(options,
known)` answers project-relative path -> TEXT and `problems(options, known)` refuses by name;
`known` — the styles, the cast each one draws, the voices, the ids already taken — is gathered by
`known_from_disk()`, the one impure function, which the tool AND the boot gate both call so that
two readings of "which characters does this style have" cannot drift. The planner takes `known`
rather than fetching it, because a planner that scanned for itself could never be shown a project
it must refuse.

**`.tres` is emitted as TEXT, never through `ResourceSaver`**, which drops the comments and
re-orders the fields: a scaffolded manifest should diff like `data/games/quest.tres` and read like
something a person wrote. Three rules the planner is built around, each of which has its own
mutant. The starter room is **walled all the way round**, because `MapData.problems` refuses a
perimeter tile that is neither solid nor a warp. A scaffolded game **shares
`data/game_config.tres` unless an axis genuinely differs** — `--movement=grid` or
`--save=at_point` — which is M11's control-instance lesson as code: a game that varies a knob its
design did not ask about turns every difference a player feels into a suspected defect. And it
**always** writes `tests/fixtures/qa/<id>/boots.json`, because `check.sh` runs every
`tests/fixtures/qa/<dir>/*.json` with `--game=<dir>`, so the new game joins the play gate the day
it is made with nobody editing the gate.

**The claim is GATED, not asserted.** `test_scaffolded_game_boots.gd` plans into `user://`, boots
`world.tscn`, and starts the scaffolded game — the player walks, and the greeter stops them. It
needs no second manifest on disk and no engine spawn, because `start_game` takes the manifest it is
handed (the `test_game_switch` seam) and `MapData.root` is a var. **The order is the world, then
the redirect, then the game**: `_ready` boots the shipped game as the node enters the tree, so
moving `MapData.root` first sends that boot hunting for `quest_village` in a directory without it,
which leaves half a map behind and every assertion still passing.

**`new_game.sh` writes a game and REFUSES to choose it.** It never edits `project.godot` -
`ProjectSettings.save()` strips every comment out of that file - so the last thing it prints is the
`application/config/game="<id>"` line to add by hand, or the `--game=<id>` to run with instead.
Every path is checked before any file is written, because a refusal half way through leaves a game
that is neither there nor absent while its id is already taken. And it LOADS the manifest it just
wrote and runs `problems()` on it, the gate `smoke_boot` applies to every shipped game: a wizard
whose output the game refuses is worse than no wizard, and the only way to know is to ask the game.

**A `--title` is one line, and the manifest spells it the way the engine's own writer does.** The
title is written into three `.tres` comment headers and the hooks file's first doc line, where a
line break would end the comment and turn the rest of the title into code, so `problems()` refuses
any control character. Inside the manifest it is a string, escaped as `String::c_escape_multiline`
does at the 4.7.1 tag: every backslash doubled, THEN every quote escaped - the other order doubles
the backslash a quote was just given. Measured against the old unescaped writer: a quote loaded as
a title cut short at it, a backslash vanished, and a trailing backslash made a manifest that did not
load. `test_new_game_tool` sends a backslash through the real command and never a quote, because
`OS.execute` with captured output passes its arguments through a shell and the quote is gone before
the tool runs; a real shell delivers it, and `test_game_scaffold` proves quotes on the planner.

## Hooks and content gates

**A hook DECLARES the conversations it opens, because nothing can read a branch.** `dialog_ids()`
is the fourth overridable, and it exists because a content gate finds out what a game owns by
walking its maps: the warden's map record names `warden_asks`, and the three lines she says once
you have the key, once the Keeper is down and once the lantern is lit are reached only from
`on_interact`. Measured 2026-09-05: 19 files in `data/dialog`, 16 named by map records, and
exactly those three left over. `quest_hooks.problems()` and `test_quest_hooks` both read that one
list rather than keeping copies — there were three copies, and the oldest of them was two ids
short.

**A CONTENT GATE IS ABOUT A GAME, NEVER ABOUT THE GAME.** Two rules in `test_map_content.gd` were
written while one game shipped and were wrong the moment a second one could exist: the map walk
loaded `data/games/quest.tres` by literal path and demanded its reach equal every map on disk, and
the portrait check crossed EVERY game with EVERY conversation in the repo — so a second game drawn
in another style would have demanded this game's whole cast be redrawn in it. They go through
`ContentReach` now: `reachable_union` over every manifest, and `dialogs_of` per game, with the
membership rule that every conversation on disk belongs to somebody. **The helpers are pure and
their suite hands them TWO manifests over three fixture maps**, because with one game shipped
"the union over every manifest" and "quest.tres, hardcoded" are the same function — the shipped
data equalises mutant and original, and only a fixture that breaks that property can tell them
apart.
