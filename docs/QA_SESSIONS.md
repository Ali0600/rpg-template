# QA sessions and photographs

Read before writing or editing a play session under `tests/fixtures/qa/`, or photographing the game. The rules
every session obeys (hold until a wall, never count presses) stay in `CLAUDE.md` section 3.

Part of the engineering contract in [CLAUDE.md](../CLAUDE.md), and as binding as it is.

## Fights in a session

- **A fight cannot stage "nobody is hurt", and a deep bag is deeper than you think.** A move with
  zero power still lands the enemy's ATTACK stat, so there is no harmless foe to fight - pin such
  a guard on the DECISION rather than on how a whole fight comes out. And 99 of an item was not
  enough: the fight outlasts them, so "both were eventually used" is satisfied by a driver with
  nowhere else to go. Assert the CONSECUTIVE pair - the second use differs from the first - which
  no fight length can mask.
- **`assert_foe_hp` is how a session proves HOW MUCH a blow was worth.** An element's whole
  effect is the size of a number, and every other reading is blind to it: the magic spent is the
  same whatever it hit, the fight is won either way, and no session reads a caption. So a shipped
  weakness with no `assert_foe_hp` behind it is a feature nothing would notice the loss of.
  **It reads whichever resolver is fighting** - the arena's `ArenaSim.foe_hp` as readily as the
  turn fight's `BattleLogic.enemy_hp` - because "how much was that blow worth" is the same question
  with a sword in hand; it read the turn fight only until 2026-09-19, so in an arena it
  refused with "outside a battle" while the state WAS battle. **A missing `expect` is REFUSED, by
  name**: it used to read as nought, which is "assert this foe is down" and passes on any foe that
  already is - a silent default in the one op whose whole job is the size of a number. That refusal
  is ordered BEFORE the screen is looked for, which is what makes it the one thing about this op a
  unit suite can prove, since a suite has no fight in the tree and every other refusal it can make
  is "there is no fight". **A foe index nobody is standing in is refused on both sides**: neither
  `foe_hp` nor `enemy_hp` bounds-checks, so it used to be an engine error in the middle of a play
  run. The wiring is proven by `fall_at_the_keep_by_the_sword.json`, which names three foes with
  three DIFFERENT health, and **aim it by reading the map's record**, not by
  assuming: `the_pair` names a slink AND a gloom, so foe 0 is the slink - a first draft aimed
  there and failed with the slink's arithmetic (10 - 7 = 3), which is correct behaviour and the
  wrong target.
- **`assert_status` is how a session proves WHICH spell was cast.** A cost cannot: three of the
  demo's spells cost 3 magic, so "the pool went down by three" is satisfied by whichever row the
  cursor happened to land on - a mutant moving the spell under test past the level cap passed a
  session asserting only that. Assert the effect that is UNIQUE to the path, and note the read needs
  a TURN fight rather than any fight: a status cannot outlive the fight it was got in, and an arena
  has no statuses at all - the word appears nowhere in `ArenaSim`. The refusal says both rather than
  reporting an arena as "no battle", which is a sentence a session author standing in one would
  reasonably disbelieve. It is a wording rather than a branch on purpose: an arena arm would need a
  findable `ArenaScreen`, which no unit suite can stage and no session can assert a refusal from.
- **A scripted fight is won with `fight_well`, never with counted waits.** The op confirms
  through every menu and presses inside every timing window - the scripted twin of
  `BattleDriver.Policy.PERFECT`, reading `BattleScreen.cue_on()`/`choosing()`. Landing timed
  hits by waiting a computed number of frames between presses is chained arithmetic over the cue
  and message lengths, and it describes ONE fight shape: M29 changed the Keeper from a duel to a
  trio and every such chain stopped ending the fight, half a script away from what moved.
  `press_until_state` is the opposite and is still right for playing BADLY on purpose - only the
  first press of a cue counts, so mashing never lands one. **In an arena `fight_well` plays
  ArenaDriver's PERFECT through the real keys** - holding the move actions and pressing `interact` -
  and states that choice a second time, in `Qa._arena_choice`, because `Qa` ships and
  `tests/helpers` does not: an autoload naming `ArenaDriver` would not load in a packed build.
  `test_qa_ops` holds the two to one answer on every branch the choice takes. `assert_game` is how a
  session that picked its game proves which one it got; none does while one game ships (M51).

## Authoring by slicing

- **Authoring a session by SLICING another one cuts on the step that opens the leg**, never on a
  repeated marker. Taking "everything up to the last `assert_state battle`" kept the source
  script's own spell leg, so the new script's cursor landed two rows off and cast the wrong
  spell - and every assertion still passed, because the two spells cost the same. Slice on the
  note or the walk that BEGINS the part being replaced.

## Photographs, and the README's pictures

**The README is a landing page, not a changelog, and it was rebuilt from 546 lines to 181 on
2026-09-03 because nobody had read it top to bottom since the demo changed art.** Its shape is
the house rule for every repo now - the global agent config's *Repo docs* section, checked by
`/docs-audit`: a milestone's line goes in `docs/MILESTONES.md` and never here, and "Experience
Gained" is at most seven bullets a milestone SHARPENS or REPLACES, never appends. The part that is
this project's own: every picture shows the demo as it currently is, and when the art changes the
shots are retaken from scripted sessions (the `screenshot` op, windowed with `--rendering-driver
opengl3 --fixed-fps 60`; the dialog box types a character a frame, so wait about 260 frames for a
line to finish). The old pictures showed a procedural cast the game had not worn for three
milestones, and every gate was green the whole time. **Stage a screen for a picture through a session, not a `-s` script**: a
`-s` SceneTree that mounted an `ArenaScreen` in a 32px style photographed only the top-left quarter
of the window, measured 2026-09-15 with the window size set both ways, while a session's
`screenshot` op captured the whole 640x360 frame. **A counted wait between screenshots drifts**: each
`screenshot` op waits for a drawn frame while the physics keeps running, so three shots timed for
pictures 1, 3 and 5 of a 24-frame press window caught the damage message instead (2026-09-15). To catch
a moment, take a BURST - a shot, a one-frame wait, repeated across the span - and pick from the pictures.
**A `screenshot` op must never be a session's LAST step**: it awaits a drawn frame, and the run quits
before that await resumes, so the file is never written and nothing says so - the step simply logs
nothing. Put a `wait` after it. And a session that navigates a MENU by counting presses photographs
whatever the cursor is actually on: the equipment page lists candidates in the BAG's own order, so the
Keeper's drop landing in the bag moved every sword one row down.
