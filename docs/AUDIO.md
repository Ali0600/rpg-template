# Audio

Read before touching `AudioBus`, `Tune`, `Synth`, a file under `data/music/`, `data/banks/` or `data/sounds/`,
or a manifest's music fields.

Part of the engineering contract in [CLAUDE.md](../CLAUDE.md), and as binding as it is.

## Tracks and jingles

**Music is authored notes performed by the cue synthesiser, and a track is a GAME's content.**
A tune is `data/music/<id>.json` - bars of `<note><octave>:<steps>` tokens - rendered per
`SoundStyle` into `assets/generated/<style>/music/`, so three voices play one melody the way
three sprite styles draw one rig. `Tune` obeys everything `Synth` does and one thing more:
pitch is a 12-entry INTEGER Q20 ratio table with octaves applied by doubling, because
`pow(2, n/12)` is exactly where a naive version reaches for libm, and a decimal float literal
would lean on `strtod` instead. A track LOOPS, so it gets a note envelope with a flat sustain
and NO fade tail - a ramp at the end is a dip on every pass - and looping is set on the stream
in `AudioBus` at bind time, because `project.godot` pins WAV looping off project-wide and a
sidecar is build output the drift gate regenerates.

**A fight scores itself, and a jingle is a property of the CALL.** `GameManifest.battle_music`
takes the room over when a fight opens; `victory_music` plays ONCE on a win and then hands the
room back, through `AudioBus.play_music_then(id, then_id)`. Both empty is the default and is
the old behaviour exactly - a fight then sounds like wherever it happens. What makes a tune a
one-shot is that call, never a flag in its JSON: the same file could be somebody's title theme,
so "played once" is a fact about the playing. The one-shot is a DUPLICATE of the bound stream
with looping off, because `_play` hands the table's own instance to every later caller and
switching its loop off in place would leave the next map's theme playing once and stopping.

The chain is counted in PHYSICS FRAMES, not driven by `AudioStreamPlayer.finished`. That signal
is free and unconnected and would still be the wrong clock: headless runs on a dummy driver that
never reports a stream as playing, which is the measurement that made `music_starts()` exist.
Any new music call disarms a pending hand-back, so a second fight starting mid-fanfare is not
interrupted by the last one's chain firing into it - and a jingle asked for twice STINGS twice,
bypassing the no-restart guard, because a jingle is an event where a theme is a state.

**`AudioBus.play_or_silence(id)` is what a PLACE sounds like** - its track, or silence when it
names none. FOUR callers need that exact answer (entering a map, a fanfare handing back, a
fight ending, and a defeat), and written out four times it is four copies of "a map states its
music or states silence, never inherits" with one of them eventually stale.

**A defeat plays `GameManifest.game_over_music`, and the fact that it used to play NOTHING is
the cautionary tale in this file.** The branch called `stop_music()` under a comment reading
"every game this borrows from cuts the music at a game over". That is false - Final Fantasy I
ships "Dead Music" in 1987, and each Final Fantasy since has its own game-over scene; the
references CHANGE what is playing at a death rather than falling silent. A wrong genre claim in
a code comment is more durable than a gap, because a gap invites work and a claim invites
citation, and this one sat exactly where anyone would look before touching the branch. The rule
that would have caught it is already in `CLAUDE.md` section 1: research the surface before building it. Empty
is still legal and is still the old behaviour precisely, which is why every session recorded
before M32 hears the same silence.

**A fight's music can be named by the ENEMY, and the first foe that states one wins.**
`EnemyDef.music` outranks the manifest's `battle_music`, scanned in the formation's own order -
so a boss escorted by mooks is a boss fight wherever the escort was written down. On the enemy
rather than behind the `boss` flag because the references disagree about which fights get a
second theme (Dragon Quest I reserves one for the Dragonlord, Final Fantasy I has none and plays
one theme even for Chaos, Final Fantasy IV plays one for nearly every boss), and a template that
decided would decide for every game built on it. `boss` means "cannot be fled" and fusing the two
would make a themed duel unfleeable to get its music.

**A cue is named by the template and a track is discovered.** `Sfx.Cue` is an enum so a typo is
a compile error; a track is named in a manifest (`title_music`) or a map record (`music`) and
found by `ContentScan`. They share ONE table in `AudioBus`, which is what lets a game drop
`theme.ogg` into `data/audio` and replace either - so `MusicTrack.problems()` refuses a track
named after a cue. **Music keeps its own request log**: `unknown_requests()` fails a play
session for anything `Sfx` does not name, and the first tune would otherwise have failed the
scripted sessions - intermittently, since a 64-entry ring buffer and every `sound_mark` can age
the id out. A map states its music or states silence, never inherits.

## Voices

**A VOICE is bound wherever a manifest is presented, and the bus only claims what it started.**
`use_style` used to be called by `_build_game` alone, so the title - which opens at `_ready`,
before any game is built - asked for its theme through a bus with nothing bound and played
nothing at all, on every platform, for four milestones. `open_title` binds it too. Three checks
watched that happen and each asked a question one step short: `assert_music` reads the request
LOG and the request is made either way; `music_id()` was set whether or not the track could be
played, so even the check that reads the live track to avoid trusting the log inherited the
lie; and `assert_audio_ready` reads `missing_cues()`/`missing_tracks()`, which `reload()` fills
only when a voice is bound - so with none bound both are empty and the one gate built to catch
a silent artifact reported green precisely because nothing could make a sound.

So: `play_music` records a track only if `_play` SUCCEEDED, and leaves `_music_id` alone on
failure rather than clearing it - `_play` returns before touching the player, so whatever was
playing still is. And `assert_audio_ready` fails outright when no voice is bound; a game that
is deliberately silent simply does not write that step. **A gate that reports on a set it never
populated is worse than no gate**, and this is the third time that shape has shipped here.

## Drift

**The drift gate checks what `load()` returns, not just the file.** Godot's WAV importer
defaults to lossy QOA; `project.godot`'s `[importer_defaults]` pins it off, and
`gen_sounds.gd --verify` compares the imported stream too, because a file that matches while
the imported asset does not is a game whose every player hears something unchecked.
