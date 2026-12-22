# Imported art

The Universal LPC cast: recipes, conversion, licences. Read before touching `LpcImport`, `LpcCompose`,
`data/imports/`, `docs/lpc_designs/`, `sheets_from` or a sheet's clips. Imported ground is in
[TERRAIN_AND_MAPS.md](TERRAIN_AND_MAPS.md); the credits screen is in [SCREENS.md](SCREENS.md).

Part of the engineering contract in [CLAUDE.md](../CLAUDE.md), and as binding as it is.

## The import

**A style's sheets come from the rig or from an IMPORT, and `sheets_from` is the whole switch.**
`SpriteStyle.sheets_from` is `rig` (the procedural generator, composed per `CharacterSpec`) or
`lpc` (sheets the Universal LPC Spritesheet Character Generator exported, converted by
`LpcImport`). The `save_policy` shape exactly: a StringName checked against `SHEET_SOURCES`, a
typo fails the build, and the two arms are stated as a PAIR - an imported style must name NO rig
and MUST list its `licenses` - because "an empty rig_id means imported" is the decode nobody
remembers. Both arms run inside `tools/gen_sprites.gd`, so `--verify` drift-gates imported output
with no new check.sh step, and the tiles are drawn the same way for both.

**The input is the generator's own two files, and the folder is the spec.**
`data/imports/<style>/<character_id>/sheet.png` + `character.json` - "Download PNG" and "Export
JSON", unmodified - under a `.gdignore`, so the editor never imports an 832x3456 input and the
exporter never packs one (`test_imported_art` pins the marker; `pack_check.sh` refuses a
pack whose file table has a `data/imports` entry). No `CharacterSpec` for an
imported character: the folder's name is the id, the way a `.tres`'s id is for a rig one.
Everything known about LPC's layout is a CONSTANT in `LpcImport`, measured from the generator's
source rather than remembered: 64px frames, 13 columns, every animation at a FIXED row whatever
was enabled (walk is always rows 8-11, so a sheet is addressed and never searched), rows within a
block running up, left, down, right - NOT this template's order, so the walk block is RE-CUT into
canonical rows rather than relabelled - and frame 0 the standing pose. The slash, LPC rows 12-15,
is cut into the six columns after the walk only when a sheet draws it facing all four ways, as a clip
that plays once, and nothing is MEASURED from it: a lunge must not move the ground line the whole
cast is placed by, so the anchor stays the walk's. Idle is that standing
frame, as the rig's is: the generator's own idle rows are drawn for only some assets, and a hat
that vanishes when a character stops walking is worse than no breathing.

**A clip may be drawn on a grid of its own** (M50.2). An animation can carry `cell`, `origin` and
`anchor`, read through `SheetMeta.cell_of`/`origin_of`/`anchor_of`, because an LPC sword swings on
frames bigger than the walk. `SpriteView` sets its offset per clip in `_play()`, so the feet stay on
the node's origin in every clip, and its `cell_size()`/`anchor()` answer for the clip being SHOWN -
which is what a layout audit has to measure, since it is the swing that must fit. `ArenaScreen` takes
the floor's margins over every clip for the same reason. The texture must be EXACTLY the box the grids
make, never at least it: a minimum lets a sheet pass with the part that matters never read. Every key
is optional and absent means the sheet's own, so a sheet without one reads and writes back as the same
text (`test_sprite_contract` holds that over every committed sheet) and `VERSION` did not move.

**An imported style leaves the rig gates and enters its own, and membership is asserted as a
SET.** `ArtFixtures.rig_style_ids()` and `imported_style_ids()` together must equal every style
on disk (`test_gates_consistency`), so a third kind of source cannot opt out of both. The
consistency gates draw every frame through the rig and cannot draw an import; `test_imported_art`
asks what CAN be asked of art the template did not draw - output that describes itself, one
ground line across the cast, every layer credited under an accepted licence, the inputs kept out
of the pack, and committed output matching what the converter produces NOW (the drift gate as a
test, which is also what makes a mutant of the converter visible). A palette rule would be
meaningless there: the pixels are the artists', not the style's.

## Licences

**A licence is a GATE, and a family never prefix-matches.** Every layer file the export names
carries the licences its artist chose; `LpcImport.problems()` refuses a file offering none of the
style's `licenses` families, naming the file and the licence. Families are matched with the
version dropped (`"CC-BY-SA 3.0"` -> `CC-BY-SA`) and compared WHOLE, because `CC-BY` is a prefix
of `CC-BY-SA` and share-alike is exactly the term a prefix would wave through. The generator
writes `credits.json` beside the sheets (every file, artist and URL, merged and SORTED so the
drift gate can compare it; it is a resource, so it ships in the pack for a credits screen to
read) and `LICENSE.txt` (repository-facing; a `.txt` is not packed). One CC-BY-SA layer makes the
composed sheets CC-BY-SA and the notice says so. **The demo's `lpc32` accepts both buckets** -
CC0/CC-BY/OGA-BY and CC-BY-SA, the user's call with the terms explained - so its sheets ship
share-alike and an in-game credits surface is owed - **paid by M43**
(`docs/SCREENS.md`, the credits).

## The cast, and composing a character

The cast is eleven recipes under `docs/lpc_designs/` plus the wanderer. **A creature is a human
body wearing a beast head**, because LPC has no non-human body at all: the Slink is the CHILD
body with a lizard head and tail, the Gloom an ordinary body in the palette's own zombie green
under a charcoal cape. The first Gloom used the zombie BODY and was wrong on sight - pale, bare
chested and blood spattered. **Look at a composed character before it ships**; three of the
twelve were re-cut after their previews and none of the three was visible to any gate.

**A definition may be DRAWN off its material's base**, and says so with its own `base`
(`ulpc.green` for the lizard, `ulpc.zombie` for the undead, `lpcr.ivory` for the farm heads).
`LpcCompose` reads it: remapping those from the material's default takes human skin as the
source, finds almost none of it in the art, and changes almost nothing - a recolour that
silently does not happen, on exactly the layers a monster is made of. A scheme this composer
does not fetch is refused BY NAME rather than treated as a variant of the one it did.

**An imported cast shares a ground line PER BODY TYPE, not across the cast.** Every sheet
carries its own measured anchor and every character is placed by it, so their feet land on the
origin whatever row that is; demanding one row across the cast asks the LPC artists to draw four
bodies identically, and they do not - the female and teen bodies sit one pixel lower. So the
rule is the two halves that bite: exact within a body type, and within `MAX_GROUND_SPREAD`
across all of them, which is what catches a trailing cape measured as the ground.

**A hero can be a text recipe.** `tools/lpc_compose.sh <recipe> --out=<dir>` fetches the layers a
recipe names from the generator's repository into `build/lpc/` (gitignored and `.gdignore`d) and
composes them the way the browser does. `LpcCompose` is the generator's rendering contract,
measured from its source: per-body-type paths, zPos order, palette-by-index recolour at the
generator's own +/-1 tolerance, file-variant items named by colour. It writes the SAME two files
the web app downloads plus the recipe beside them, and runs `LpcImport.problems()` on what it made
before writing anything. A recipe may ask for `"animations": ["walk", "slash"]`, and a layer may say
`"only": ["slash"]` - a weapon drawn in the swing and nowhere else, which the browser cannot express;
a recipe naming neither plans exactly what it always did, byte for byte. **A sword whose swing the
generator draws on bigger frames** - a layer whose `custom_animation` is `slash_128` or
`slash_oversize` - is composed the browser's way: the sword's file drawn whole as a block under the
universal sheet, every 64px slash layer centred in its cells, and rows 12-15 left holding the unarmed
body. The export gains the one fact the browser's leaves out, a `customAnimations` record of where
that block is, because without it nothing can find the swing: `LpcImport` refuses a sheet past the
universal size that carries no record. It cuts the swing from the block onto a clip grid of its own,
CROPPED to the pixels its 24 frames draw - an uncropped 128px cell asks the arena for a floor wider
than the screen, and the crop loses nothing drawn, which a test counts. An authoring convenience,
never a gate: the drift gate still compares
committed inputs to committed outputs and never reaches the network. `--preview=<png>` draws the
four directions through `LpcImport.build`, so what is looked at is what the game loads - and LOOK
FOR PROBLEMS: two of the first four designs were re-cut after their previews, one for a fringe
that read as speckle at 64px and one for three same-value colours that merged into a single
mass; both previews had rendered perfectly well. A layer with no art for the body type, no walk
cycle, or a licence outside the style is refused BY NAME, because the browser draws nothing and
says nothing. The path logic lives ONCE, in `LpcCompose`: the wrapper fetches the definitions a
recipe names, asks `--list` which files the plan resolves to, fetches those, and composes.
**The generator is read at a COMMIT**, the one `master` was when the committed cast's 75 layer
files were fetched, and all 75 were checked byte for byte against it on 2026-09-13 - so the next
push to that repository cannot change what a recipe composes. No per-file sums on top: git's
content address already is one. A layer path from a recipe or from `--list` that climbs out of
`build/lpc/` is refused before anything is fetched.
