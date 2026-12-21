# Terrain and maps

Read before touching a `TileBank`, `TileGen`, `TerrainEdges`, `MapData`, `MapBuilder`, a file under
`data/tiles/` or `data/maps/`, or the Tiled and LDtk translators.

Part of the engineering contract in [CLAUDE.md](../CLAUDE.md), and as binding as it is.

## Tile banks

**A BANK says where its pixels come from, and that is the whole switch.** `pixels_from` is
`rows` - authored in the rig's alphabet, drawn in the style's ramps - or `files`, where each tile
is a CELL cut from art an artist drew. The `sheets_from` shape one layer down: a StringName
checked against a list, a typo refused BY NAME, and the two arms stated as a pair rather than
inferred from an absence. The bank is the right home for it because a bank already IS the recipe,
the ordered list of ids with `solid` and `decor` on each; a style stays "which bank", so one game
paints hand-drawn ground and another the rig's own with no third concept. A `files` bank lists
the art it cuts from in `character.json`'s own credit shape, so it is handed to `LpcImport` as one
more recipe and the ground lands in `credits.json` beside the cast with no second reader.
`TileGen.problems` holds what needs both the bank and the art: the image present, the cell inside
it, a hole in a non-decor cut refused by tile name, and every file offered under a licence the
style accepts - through `LpcImport.license_allowed`, because a second opinion about licence
families is how share-alike ships as credit-only.

**`credits.json` and `LICENSE.txt` exist exactly when something imported went into them**, so
they are emitted after BOTH arms rather than inside the import one: a style can draw its own
characters and still stand on somebody else's ground. The notice names both routes, because one
sentence claiming the character generator drew the ground too is the wrong-genre-claim-in-a-
comment failure M32 already paid for.

**A palette rule cannot speak about imported pixels**, so the palette gate skips an imported bank
and COUNTS what it checked; membership is asserted as a SET over the banks the way it already is
over the styles, so a third kind of pixel source cannot opt out of both lists. And "no tile is
one flat colour" runs over every style, because the usual way to get a flat tile from a cut is to
pick the middle of a transition block - LPC's ground sheets have exactly one, and it is one
colour.

**A tile names a ramp, never a colour, and `solid` is art data.** `TileBank.problems()`
refuses a ragged row, a typo'd pixel, a duplicated id, a tile that is not the bank's declared
size, and a transparent pixel in anything not marked `decor` - a hole in the ground shows the
window's background through the world, and it is invisible while authoring because the tile
looks right on its own. A tile's `ramp` is a DEFAULT: `SpriteStyle.tile_ramps` overrides one
where a style wants it different, which is what stops adding a tile from being a mandatory
edit to every style. `TileGen.problems(bank, style)` holds the checks needing both, the way
`CharacterSpec.problems(rig, style)` does.

## Edges between materials

**A cell stays ONE tile id, and the edge between two materials is composed for it.** A tile in
a bank may carry a `ring` - LPC's twelve transition pieces - and an `over` list saying which
ground it is an edge against; `TileGen` then appends a block of the 47 blob shapes per group to
the atlas, and `MapBuilder` picks one per cell from that cell's eight neighbours. So a map file
and `MapData.problems` are untouched: they still see one character per cell, and the shapes live
in atlas columns no map may name. The editor translators are the one place those columns are
spelled out - below.

**The shapes are built from QUARTERS of those twelve pieces**, which is RPG Maker's autotile
scheme and the reason this is possible at all. Thirteen whole pieces draw thirteen shapes, and
the demo's ponds are ONE tile tall and its paths often ONE tile wide - cells needing a north
edge AND a south edge at once, which no whole piece has. Widening the maps instead would move
the walls and water twenty-three play sessions are anchored against.

`TerrainEdges` is the whole scheme, pure and integer: `normalise` drops a diagonal that an edge
already covers (256 readings collapse to 47), `quarter_source` is the five-case table per
quarter, and `compose` lays the pieces over the OTHER material's plain tile - which is why a
piece's clear half is a feature and the ground hole rule is off for it and on for the composite.
No float arithmetic anywhere in it: the drift gate compares the committed PNG byte for byte on
two operating systems. **A line an anchored mutant needs cannot contain `|`** - it is
`mutants.tsv`'s delimiter - which is why `FLANKS` and `SIDES_MASK` add their bits.

**The interior shape is the plain tile, and that is what makes this additive.** `c` defaults to
the tile's own art, so the shape at `first` is pixel-for-pixel what shipped before the ring
existed; a bank with no ring produces the atlas it always did, byte-identical. Feature off is
the old behaviour exactly, which is how gb16, nes16 and dusk16 carried on unchanged.

**Every shape in a block IS its block's tile**, so `TileSetFactory` gives it that tile's
collision - without which a pond keeps its middle and opens up all the way round its rim.

**An editor is shown the shapes the game draws, and the sheet travels whole.** Both translators
write each ground cell as `TerrainEdges.cell_index` over `MapData.around` - the lookup the world
paints with, moved out of MapBuilder so there is exactly one - and fold any column back to its
block's tile on import with `TerrainEdges.tile_of_column`, so wearing a shoreline in the editor
changes nothing about which tile a cell holds. Every count either format declares is
`TerrainEdges.column_count`, derived once. `map_io` used to CROP the sheet down to the plain
tiles, and every pond opened in Tiled with hard edges the game never draws.

**Tiled gets a terrain brush per edge block, and the brush paints the GROUND.** Measured before it
was written: Tiled 1.12.2's own filler was driven through `TileLayerWangEdit` and every tile it
picked was judged by `TerrainEdges` (one-off scripts, not a gate - Tiled is not on the runner). A
side or corner of the grid is ground's colour whenever any cell touching it is ground
(`TerrainEdges.touching`), and painting grass around a pond put the game's own shape in 108 cells
of 108. **Painting the water cannot work for a bank where one side draws the edge**: the brush
claims a painted cell's whole border, so every water cell reads alike and 40-45 cells flipped
every way it was tried. **A single-tile pool cannot be painted at all**, because its colouring is
plain ground's exactly - no shipped map has one, and export and import still carry it, since they
write and fold columns rather than asking the brush. The two one-colour shapes and every `over`
variant past the first are at Tiled probability 0, because the filler settles a tie at random:
without that it scattered single-tile ponds over a third of painted grass and `grass_alt` over
half of it. Tiled's `wangid` order IS `TerrainEdges`' bit order, read from `wangset.h` at the
installed tag and confirmed 8 of 8 by asking the binary which positions are edges. LDtk gets the
shapes and the fold, and no brush.

**A boundary between two RINGED materials IS drawn, and ONE side draws it.** Water names grass and
`path` in its `over`; path names grass only - so at the cave pool, the one place in the demo where
two ringed materials meet, water composes the shoreline and path composes nothing. Which side
draws it is decided by which one names the other, and by nothing else: `TerrainEdges.pick_group`
ranks a single tile's OWN `over` groups and cannot see a neighbour's ring at all. Water meeting a
wall is a hard edge, as is anything a bank gives no ring. See `docs/GENRE_CONVENTIONS.md` §15.

**That one-sidedness was an authoring convention until M48, and `TileBank.problems()` now refuses
the pair.** Name both sides and both compose - a two-cell-wide transition where each material
fades into the other - and the half drawn on the WALKABLE tile is water-coloured ground the player
walks over, which is a legibility fault rather than a matter of taste. It is the only rule in this
project that reads two tiles at once, and the shipped bank cannot express the fault, so its mutant
is judged against a synthetic reciprocal bank.

**This paragraph used to say the opposite, for six milestones.** It read "transitions between two
RINGED materials are still not drawn" - added by #131 and falsified by #132, the very next PR of
the same milestone. **A doc that says a feature is missing is the one kind nothing can test**, and
two other documents copied it. The data file was right the whole time: `data/tiles/lpc32.json`'s
own `_readme` says "where a path meets water it is the WATER that draws the boundary".

## Imported terrain

**Imported TERRAIN is the same loop one directory along.** The sheets live at
`data/imports/tiles/<bank>/<file>` - under the same `.gdignore`, and NOT under
`data/imports/<style>/`, where the character arm reports any png that is not a `sheet.png`;
`data/tiles/<bank>.json` names a file and a CELL per tile plus the artists and licences;
`tools/fetch_tiles.sh` fetches whatever a bank's `url` fields name. **Choose the cells by
LOOKING** - the first pass here gave the inn a cold green stone floor and a table that sat high
in its cell like a stool, and both were re-cut against a screenshot. And after regenerating, run
`--import` before photographing anything: the game loads the IMPORTED texture, so a fresh
`tiles.png` behind a stale import reads as the change not having happened.

**Every credited sheet names its `sha256`, and `TileBank.problems()` refuses one that does not.**
It is `fetch_godot.sh`'s rule one noun along: the sum sits in the repository beside the url,
because a sum served by the host that serves the file cannot notice that host serving a different
one. `fetch_tiles.sh` puts no download in place that fails to match, reports a committed sheet that
no longer does, and prints the sum of a download whose entry has none rather than trusting it -
so adding art is a decision somebody makes after looking at it. `test_imported_art` holds every
committed sheet to its sum, which turns replacing art into a changed line in a JSON file rather
than ground that quietly moved. The urls read the LPC repository at a COMMIT, checked against the
committed sheets on 2026-09-13, and a file name or bank id with a slash in it is refused before the
script touches the disk. `--into=<dir>` fetches somewhere else, to see what the urls serve today.

## Maps

**A game's maps must agree about `world_scale`, and `test_map_content` refuses it.** Two scales in
one game is a window that resizes under the player as they walk through a door, and every screen
would be correct on both sides of it. The same suite carries the NPC half of the per-placement art
check - enemies have had one since M13 and the people standing still never did. A character with
no sheet under the map's style is not an error a player sees as one: the body is still there,
still solid, still stops them walking north, and invisible.

**`MapData.path_of` is the one place a map id becomes a path**, and `MapData.root` is a var so a
suite can point the world at `tests/fixtures/maps` without a 32px room shipping as content nobody
plays. Move it AFTER instantiating the scene, never before: `_ready` boots the shipped game, and
with the root already moved that boot hunts for the quest's start map in the fixture directory,
fails, and leaves the half-built map it had already made behind. Six orphan nodes, no error, and
every assertion still passing - caught only because the suite's orphan baseline is zero.

## Map editors: the design

**A map can be authored in an EDITOR, and the conversion is build-time.** `TiledMap` (and LDtk
beside it) translates between this template's legend-and-ASCII map format and an editor's, both
ways, as pure Dictionary-to-Dictionary with no file access - which is what lets the round-trip be a
unit test over the six maps the game already ships rather than over an invented fixture.

**Nothing new ships.** The committed artifact stays the native JSON, so a map authored in Tiled
arrives as the same file every other map is and still diffs as a picture in a pull request. That is
the sprite generator's shape exactly: author in the tool, run the generator, commit the output, and
a drift gate proves the committed output is what the tool now produces. Parsing an editor format at
RUNTIME would put a second shipped format behind `MapData.load_from` and give up the readable diff
for nothing, since the editor never reads the committed file anyway.

**THE TILESET IS A COUPLING AND IT IS CHECKED.** An editor stores a tile as an INDEX into a tileset
image, so a map painted against one bank and read against another is not a broken file - it is a
map full of the wrong tiles, and every other gate here would pass it. `problems()` refuses a
mismatch by NAME and by COUNT, so reordering `data/tiles/*.json` is a loud failure rather than a
silently redecorated map. Mutants cover both, plus dropping `firstgid` (every tile off by one).

**THE GRID IS THE SAME COUPLING IN ANOTHER UNIT, and it was wrong for four milestones.** Every
coordinate in either editor's file is in PIXELS - a record is written at `tile * tile_size` and
read back by dividing - so a file painted on one grid and read on another puts every record at a
fraction of its own tile, on a map that still parses. `map_io.gd` held a `const TILE_SIZE := 16`
and handed it to BOTH directions, so `--verify` round-tripped every map back to itself while every
exported file declared a 16px grid over the demo's 384x32 atlas: an editor slices that into quarter
tiles. **A constant both directions of a round trip share is invisible to that round trip.** The
size now comes from the generated `tiles.json`, beside the ids and for their reason, and
`problems()` refuses a declared grid that disagrees with the size the caller will read at (zero
means "no table to hand", the only case that skips the check).

**`tests/unit/test_map_io.gd` runs the COMMAND and reads what it wrote.** `--verify` is a step
inside `check.sh`, which no mutant can be judged by; this suite spawns the engine the way
`test_ci_paths.gd` spawns bash, exports both formats to `user://`, and asserts the declared grid
and the atlas beside them. Five mutants ride on it - the table's size, both translators' refusals,
and both writers' declared grid. No `--fixed-fps` on that spawn: `map_io` quits in its first frame.

**Tiled has no array property** - its types are string/int/float/bool/colour/file/object/class - so
a record field that is an array (a patrol `path`, a formation's `group`) travels as JSON behind a
marker. Scalars deliberately do NOT: they become real typed properties, which is the entire point,
since editing `dialog` or `dwell` in the side panel is what the editor is for.

**The round-trip is checked TWICE**, because equal-to-the-original is necessary and not sufficient -
both directions could be wrong the same way. Once that what comes back describes the same map, and
once by asking `MapData` itself whether it parses and puts every tile where it was.
`MapData.from_dictionary` (split out of `load_from`) and `JsonFile.of` exist for that second check.

**Compare the RESOLVED map, never the bytes.** An editor file carries no legend, so the importer
assigns characters as it meets tiles; two legends can spell the same map differently and both be
right. And **JSON has no integers** - a coordinate read off disk is `5.0` and the same one built in
code is `5` - so the comparison normalises the numeric TYPE on both sides rather than the
translator faking floats.

## Map editors: the command

**Maps go out to a visual editor and come back.** `tools/map_io.gd` is the command; `TiledMap`
and `LdtkMap` are the translators behind it, and they answer the same four function names
(`problems`, `style_of`, `from_native`, `to_native`) so the command picks between them from a
table rather than branching - a third editor is a translator plus a row.

**The atlas travels WITH the maps.** Both editors resolve their tileset image relative to the map
file, so an export directory has to contain it: `map_io.gd` copies each style's sheet in as
`tiles_<style>.png`, the name both translators write. Named per style because one directory may
hold maps from different banks. The first export wrote a bare `tiles.png` and every tile opened
BLANK - found by opening one in Tiled, and findable nowhere else, because the round trip never
reads the image and only an editor does.

**Tiled's own CLI is an independent reading of a file**, and it is a one-off rather than a gate
(it needs Tiled installed, which CI does not have). `tiled --export-map csv <map>.tmj out.csv`
makes Tiled PARSE the file and re-emit its tile data; comparing that against the source map is an
independent reading. Measured 2026-09-01 on `quest_village`: 352 cells over both layers, zero
mismatches, all five object layers present with their counts, and NPC fields arriving as real
typed Tiled properties. Note Tiled's CSV writes 0-based LOCAL ids where the `.tmj` stores GIDs
(`firstgid + index`), so a uniform off-by-one between the two is the format's convention and not
a bug - it looked like 176 failures for a moment.

**Tiled's filler can be driven from a script, and for anything a brush does that out-ranks the CSV
check.** `tiled --evaluate <script.js>` runs the scripting API with no window, and
`TileLayer.wangEdit(wangSet)` hands back the same `WangFiller` the terrain brush uses - `setEdge` and
`setCorner` spread paint onto neighbouring cells the way a whole-tile stroke does, `setWangIndex`
does not - so a script can paint a map and record every tile the editor picked. Judge those picks
with a GDScript run as `-s /absolute/path/judge.gd` beside `--path .`: a script outside the project
still sees every `class_name`, so the verdict comes from the real `TerrainEdges` rather than a copy.
That is how #164's brush was designed, and the scripts were not kept - rebuild them before changing
the Wang set. Two traps that each cost a round: a `TextFile` opened `WriteOnly` is a save-file and
writes nothing until `commit()`, and a `-s` script that errors before `quit()` never exits - time-box
every run and `quit()` on bad input.

**The editor file is a WORKING file and is not committed.** The map that ships is still the
hand-readable legend-and-ASCII JSON, so it diffs as a picture in a pull request; a second
committed description of one map is two files that eventually disagree. `--verify` is the gate,
and it is the only one that runs the COMMAND: the suites round-trip in memory, Dictionary to
Dictionary, which says nothing about a path, an extension, a directory or an argument.

**`MapData.differences()` is the ONE place this project asks whether two maps are the same one.**
The Tiled round-trip, the LDtk round-trip and `--verify` all ask it there. It compares the GAME's
reading rather than the bytes, because a legend is a SPELLING choice - `#` and `w` are the same
wall, and a converted map assigns its own characters - and it normalises whole floats, because
JSON has no integers and a coordinate read off disk is `5.0` where the same one built in code is
`5`. `test_map_data.gd` proves it DETECTS, which is what stops three gates being vacuous at once.

**TILED IS VERIFIED; LDTK IS DELIBERATELY NOT.** A generated map was opened in Tiled on
2026-09-01 and read back through its own CLI: 352 cells over both layers matching the source
exactly, all five object layers with their counts, NPC fields arriving as editable typed
properties. That pass is also what found the atlas-path bug above, which no gate here could see.

LDtk has no Homebrew cask and checking it means a manual download, so it stays unopened by
choice rather than by oversight - a recorded state, not an open task (`docs/DECISIONS.md`). It is
still fully gated: 20 tests, 11 mutants, every shipped map round-tripped, and all six generated
`.ldtk` files validated once against LDtk's published 1.5.3 JSON schema with zero errors. That
validation is NOT in `check.sh`, because it needs a Python package the runner would fetch on
every run and a gate that reaches an external index is a flaky gate.

**LDtk is stricter than its schema reads, and the difference was measured from its source.** The
schema's `required` list means "LDtk always WRITES this", not "the loader REFUSES without it" -
its own 0.9.3 test file, which current LDtk opens, is missing eleven fields the 1.5.3 schema calls
required. What the loader actually refuses is narrower and sharper: it reads `gridTiles`,
`entityInstances` and `intGridCsv` RAW on every layer with no null guard, so a layer missing any
of the three aborts the whole file; a field instance whose `defUid` resolves to nothing is dropped
silently when it carries no values and CRASHES when it does; and `iid` duplicates are accepted and
silently collapse entity references. Hence: every field instance gets a matching definition,
derived from the records rather than hand-listed, and every `iid` is a sha256 of its own name -
deterministic, because a drift gate cannot survive an id drawn fresh on every export.
