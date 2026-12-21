# CI and tooling

Read before touching `tools/*.sh`, `.github/workflows/`, `export_presets.cfg` or `.mcp.json`, or bumping Godot.

Part of the engineering contract in [CLAUDE.md](../CLAUDE.md), and as binding as it is.

## The engine

**The engine version and its checksums live in `tools/fetch_godot.sh` and nowhere else.** They
used to be duplicated VERBATIM in `ci.yml` and `pages.yml` with nothing gating that the two
copies agreed, so a bump that edited one file would gate on one engine and deploy from another -
a difference with no symptom. Bumping Godot is now one edit to that script; the workflows ask it
for the version (`--print-version`) to build their cache keys, and `hashFiles` on the script is
in those keys too, so a CORRECTED CHECKSUM with the version unchanged cannot restore the binary
the old sum let through. `test_ci_paths.gd` refuses a workflow that names `GODOT_VERSION`,
carries a 128-hex string, or reaches `godot-builds` itself, which is what stops the duplication
coming back. A composite action was the alternative and is rejected on the CI audit's own
principle: a rule written in YAML cannot be run.

**The engine exits 0 when `-s` names a script that is not there.** Measured 2026-09-04: two
`ERROR` lines to stderr, exit 0. So every `-s tools/x.gd` step in `check.sh` is fail-open on a
renamed tool, and four of them used to make that worse by printing `SKIP  <tool> does not exist
yet` - a third verdict, touching neither `result` nor `fail`, so the run still ended
`ALL GATES PASS`. Those guards are gone, and deleting them is NOT the fix, because the exit code
still cannot be trusted: `test_ci_paths.gd` reads `check.sh`, derives every tool it names, and
fails by name if one is missing. One implementation of that rule, in the suite, never a second
copy in the shell.

Both scoping scripts carry a `--selftest` and `test_ci_paths.gd` runs them, because a rule whose
only witness is a step inside `check.sh` has no suite for a mutant to be judged by.

## The pack check

**Every gate except one runs against `res://` in the project directory. `pack_check.sh` runs
against the `.pck` a player downloads**, because that is where a whole class of defect lives: an
asset that is not packed, an exclude filter that grew, an importer that did not run. M14 shipped
one of those - the audio seam's drop-in half had been broken in exports since the day it was
written, and no gate could have seen it.

**A pack that plays can still carry what nobody meant to ship, so `pack_check.sh` reads what it
CONTAINS before it plays it.** The web preset's exclude filter never named `addons/`, so every web
build carried gdUnit4's 260 files - its TCP server and its runners among them - past a gate that
only asked whether the game played, which it always did, because nothing loads them. The filter now
names `addons/gdUnit4/*` and `reports/*` (gdUnit4 writes its reports into the project, which in CI
is the checkout the pack is exported from), and the pack went from 7.45 MB to 5.75 MB. **Not
`addons/*`**: a game may add a plugin it really runs, and a filter that swallowed it would ship a
build without it and nothing red. The check spells the development trees out ITSELF - `tests`,
`tools`, `docs`, `reports`, `addons/gdUnit4`, `data/imports` - rather than reading the filter,
because a check that read the filter would agree with it by construction. It reads the pack's FILE
TABLE: 4.7.1 writes each path there without `res://`, straight after a 32-bit length, so the check
splits the pack on NUL and matches only where a field begins. **The first version grepped for `res://`
paths anywhere, and was reading references** - the uid and class caches name every script that has a
uid - so it caught gdUnit4 only because those scripts carry uids, and a development file nothing refers
to would have passed; matching bare paths anywhere instead refused a clean pack over prose inside
packed JSON. It refuses a pack with no `data/games/` entry at a field start, since a table it cannot
find would otherwise pass as clean. `--selftest` drives the verdict
over packs written by hand, and `test_ci_paths.gd` runs it.

`--export-pack` needs no export templates and `--main-pack` boots the pack with the stock
binary, so the whole thing costs about five seconds and runs in `check.sh` as step 7b. The QA
scripts are read from an ABSOLUTE host path, because `tests/*` is excluded from the pack - the
shipping preset is never modified to make itself testable.

**A missing or truncated pack HANGS rather than failing.** Measured, both of them, with no output
at all. Every packed run is `timeout`-wrapped, and any path handed to `--main-pack` is made
absolute BEFORE the run changes directory - a relative one stops resolving and presents as that
same hang.

**An expected crash must not print like an unexpected one.** The pack exporter aborts during
shutdown after writing a complete package; bash reports that as `Aborted (core dumped)` from the
shell that WAITED on it, so redirecting the command's own streams does not stop it. Both export
sites run through a wrapper shell whose stderr is discarded and which exits normally. Note bash
3.2 (macOS) never prints it and bash 5 (CI) does — not reproducing it locally proves nothing.

**A swallowed exit code needs a stated reason.** `pages.yml` ignores the exporter's status for a
real, measured one (it aborts during shutdown after writing a complete package) and says so. It
used to ignore `--import`'s status for no reason at all, which was a fail-open in the step that
builds what ships.

## The mutation sweep

**The mutation sweep is split by WHERE it runs, never weakened.** A pull request proves the
mutants its own diff could have broken (`mutants_scope.sh`: rows that mutate a file it touched,
name a suite it touched, or were added by it); every merge to `main` re-runs all of them, where
nobody is waiting. `mutants_aim.sh` still runs over the WHOLE file on every run of both -
that is the check that catches new code stealing an old mutant's aim, and it costs under a
second. Both CI paths pass `--assume-green`, which is sound because `gate` has just proven every
suite green ON THAT COMMIT; a shard shares nothing with it but the checkout, the binary and the
import cache, and rebuilds all three from the same inputs.

**THE HARNESS IS A LIST OF FILES, NOT A DIRECTORY, AND THAT IS WHY.** Touching the machinery
that RUNS mutants (`check.sh`, `mutate_check.sh`, `mutants_scope.sh`, `mutants_aim.sh`,
`_engine.sh`, `.github/`, `addons/gdUnit4/`) selects EVERY row, because such a change can
invalidate all of them at once. It used to be "anything under `tools/`", which swept in
`tools/mutants.tsv` - and `CLAUDE.md` requires every new rule to add a row there, so nearly
every pull request that OBEYED the contract ran the full sweep. Measured 2026-09-02: nine of the
last ten pull request runs selected 513 to 579 of 579, the "fast" lane and the full sweep were
the same eighteen minutes, and the documentation in three places said otherwise. A change to
`mutants.tsv` needs no blanket: `added_rows()` already selects exactly the rows it added.

**The sweep is four shards, and `fail-fast` is off.** The default cancels the other shards the
moment one reports, which throws away three quarters of the answer to save minutes of a run
nobody is waiting on - and a surviving mutant is precisely when the rest of the list matters.
The list is chosen ONCE in `changes` and handed down as an artifact, so four jobs cannot become
four answers to one question and only one list is printed.

## Workflows

**One workflow, and the required status is a job that ALWAYS runs.** `check` is a REQUIRED
status, so a pull request that produces none can never merge; GitHub also reports a SKIPPED
required check as success, so a status job with any condition other than `always()` turns "the
gate never ran" into a green merge. The `check` job therefore accepts exactly two shapes -
everything succeeded, or nothing needed to run - and fails on anything else, including an empty
answer from `changes`. `tools/ci_changed.sh` holds the docs rule, once, where it can be RUN and
tested; `test_ci_paths.gd` calls it rather than parsing YAML, and derives the `docs/FLOW.md`
exception from the generators so the next drift-gated doc cannot be forgotten.

This replaced `check-docs.yml`, a second workflow with the same name answering the required
status on the inverse paths. That is GitHub's own documented pattern and it worked; it went
because two workflows named `check` made the Actions tab unreadable (which is how the scoper
bug above hid in plain sight), because `pages.yml` matches its trigger BY WORKFLOW NAME, and
because re-running the no-op by hand on a red pull request overwrote the real verdict - a
fail-open on the merge gate, one click away, documented in its own header.

**A merge runs `check` twice, and that is the design.** `pull_request` proves the gate plus the
mutants that diff could have broken; `push` to main proves the gate plus ALL of them, is the
green signal `pages.yml` deploys from, and is the only run that tests the SQUASHED tree - the PR
run tested a merge preview, which is a different tree the moment main moves. Skipping `check.sh`
on the main run does not save it either: `--assume-green` needs a suite run on that commit.

**`pages.yml` deploys only from a PUSH to main.** `branches: [main]` on a `workflow_run` filters
the triggering run's HEAD BRANCH, and a fork's pull request from a branch named `main` has
exactly that - so the event is checked too. It caches only the `web_*` export templates: the
engine finds a template by looking for one file by name, so the other platforms' were 1.3GB
restored on every deploy. A cache entry is immutable for its key, so trimming what goes in
does nothing until the KEY moves.

## MCP servers

**Two MCP servers, two jobs.** `godot` (`@coding-solo/godot-mcp`) scaffolds - create a scene,
add a node, load a sprite - by spawning a headless engine per call (250ms, 835ms for
`create_scene`). `godot-live` (`@satelliteoflove/godot-mcp`) reads and drives a RUNNING editor
over a WebSocket bridge at a flat 7ms: live scene tree, tilemap edits, input injection,
deterministic `freeze`/`step`. Measured in `tools/mcp_bench` - re-run it rather than trusting
these numbers. Neither does the other's job: `godot-live` cannot create a scene or add a node
at all.

**`godot-live` needs an addon this repo deliberately does NOT commit.** Enabling
`addons/godot_mcp` costs two things that were measured, not guessed. Its `plugin.gd` calls
`ProjectSettings.save()` to force an `MCPGameBridge` autoload, and **that save strips every
comment out of `project.godot`** - the QOA-importer note and the `config/game` refusal note
both vanished, and restoring them by hand did not survive the next build that loaded the
plugin. The forced autoload then either ships (+1MB in the pack, `exec_commands` included) or,
if excluded, makes every packed boot print three `Failed to instantiate an autoload` errors.
`--import` alone is safe; anything that loads the plugin is not. So install it on demand, use
it, and revert:

```bash
npx -y @satelliteoflove/godot-mcp --install-addon .   # then enable it in project.godot
/Applications/Godot.app/Contents/MacOS/Godot --headless --editor --path .   # bridge on :6550
git checkout -- project.godot && rm -rf addons/godot_mcp                    # when done
```

The bridge runs headless - no editor window, despite what the addon's README says. With no
editor up, `godot-live` simply reports "not connected" and costs nothing.
