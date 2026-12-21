# Screens

Every player-facing surface except the fight itself ([BATTLE.md](BATTLE.md)). Read before touching anything
under `scripts/ui/`, a palette, a help line, the input map or a layout audit.

Part of the engineering contract in [CLAUDE.md](../CLAUDE.md), and as binding as it is.

## Dialog

**A dialog line has a SIZE, and the build enforces it.** `DialogBox` shows two lines of text
with the choices in a band of their own below them, and the box grows only while a choice is
up. Those numbers are constants on `DialogBox`; `test_dialog_fit.gd` measures every shipped
line with the real font against those same constants and fails the build on anything that
would not fit, naming the file and node. It exists because the opposite is silent: a
`RichTextLabel` with scrolling off does not wrap, scroll or complain past its height - it
CLIPS, so a fact written into the data never reaches the player and every headless gate still
passes. A line that needs more room is another node on a `next` chain.

**A dialog choice line cannot be escaped.** `cancel` closes a dialog only while a line is
being shown; on a line with choices the box routes input to the choice list instead, because
the point of a choice is that one gets picked. So a conversation that loops back THROUGH a
choice node has no way out of it - both branches of a choice must eventually end the talk.

## Scale

**The WORLD grows and the INTERFACE does not.** `SpriteStyle.world_scale` says how many world
pixels one interface pixel is; the window becomes `UiScale.DESIGN_SIZE` (320x180, pinned against
`project.godot` by `smoke_boot.gd`) times that, and every `CanvasLayer` is drawn at it. So a 32px
style shows the same twenty tiles across as a 16px one while every screen, font size, `DialogBox`
constant and layout audit keeps measuring against 320x180 - untouched, and still true. The
alternative was scaling the LAYOUTS, which would have re-tuned every constant in `scripts/ui/`
and left every gate measuring a window nobody is shown.

`UiScale` is pure and names no autoload, because the world scene and Sprite Lab both call it.
`world_scene._bind_style` is the ONE place a style is bound - `enter_map` and `open_title` both
go through it - and it does three things that must not come apart: the style, the letterbox
colour, and the window. M40's own cautionary tale is a partial bind (the title asked for music
through a bus with no voice for four milestones). `_mount_ui` is the one way an interface layer
joins the tree, and `UiScale.rescale` is its pair: the dialog box and the controls hint are built
in `_build_game`, BEFORE any map has said which style is running, so mounting alone cannot reach
them. A screen mounted around the helper is a quarter-size menu in the corner, which reads as a
broken screen rather than as a missed line - `test_world_scale` asserts membership over whatever
CanvasLayers it finds, so a new screen fails there without anybody remembering to add it.

`_ui_size()` returns the DESIGN size and never the live viewport. A screen that measured the
viewport would space its rows twice as far apart in a 640x360 world and put its help line off the
bottom - and every layout gate, which measures at 320x180, would still pass.

## Hints, prompts and devices

**A hint is drawn only while the keys it names do something, and it had to be TOLD.**
`world_scene._physics_process` hands `ControlsHint.show_while(Router.player_can_move())` at its
head - ABOVE the player guard, so the rule is about all twelve states rather than only the ones with
a game behind them. The LAYER's visibility is the whole switch and the fade is untouched beside it:
`visible` answers "do these keys work" and `_band.modulate.a` answers "has this player already
learned it", so a faded hint in the world is still SHOWN, which is what lets the rule be stated in
both directions. Told rather than asking, because a view naming `Router` drops itself AND every
suite depending on it out of the per-file parse gate. Nothing hid it at all until 2026-09-19, when it
was photographed in each state and differenced rather than reasoned about: 1,544 pixels change under
the pause menu, where the hint's whole line printed THROUGH that menu's own help line (the "seems cut
off" the 17/255 measurement was taken of, `docs/DECISIONS.md`), 36 under a conversation, where
`DialogBox` covers all but a sliver, and NONE at a save point, because everything reached by walking
has already dismissed it. The visible win is small, and saying so is the point - what the change buys
is the RULE and a gate that holds it in every state. Checked by `test_flow_model` after every arrival and
every walk step rather than declared on a vertex - a rule true of the whole machine belongs to the
whole machine, and state thirteen is covered with no edit to the model - and pinned one layer down by
`test_engine_assumptions`: a hidden `CanvasLayer` really does stop its child being drawn, while the
child's own `visible` stays true, which is why the gate reads `is_visible_in_tree()` and not the
property that was just set.

**A hint drawn outside a window brings its own ground** (M52.1). The line is in `dim`, a colour
chosen to be read against `panel`, and it was drawn straight onto the world: over the village's grey
bottom row that measured 1.3:1, and everything right of the letterbox could not be read. It sits on
a band now - the style's `panel`, opaque, the full width of the window and down to its bottom edge,
which is the colour the letterbox is painted, so the two join. Opaque because it was measured: at the
pause backdrop's 0.85 the worst pixel of the village frame still gave 3.02:1, where solid is `dim` on
`panel` whatever the map draws. The words are the band's child, so they fade with it, and `setup`
paints through `restyle`, so a recolour and a fresh build cannot differ. `test_controls_fit` holds the
band's rect as a literal, because "the words are inside it" is also true of a band that floats.

**A pad plays the demo, and every word on screen follows the device in hand** (M52). The input map
has bound an Xbox pad since the first commit - the D-pad and the left stick on the four moves, A on
`interact`, B on `cancel`, Start (the pad's "Menu" button) on `menu` - and nothing exercised it until
M52: the harness presses ACTIONS, which name the action and skip the map, so the bindings were
written for pad index 0 alone (`"device":0`; the engine fires a stored pad event only for that index
or for the `-1` "all devices" sentinel, `InputMap::_find_event`) and no test could see it. **The map
is edited by hand and never through `tools/setup_input_map.gd`**, whose `ProjectSettings.save()`
strips every comment from `project.godot`; that file is the readable spec, and `Prompts.STANDS_FOR`
with `test_prompts` is the drift gate it never had - every word a help line prints names the event
on the action it stands for, held against the map in both devices, and every pad binding is held to
`device == -1`.

**Prompts are templates, and the device is the last one that spoke.** Every help line is written in
`Prompts`' tokens - `{choose} to choose    {confirm} to pick    {back} to go back` - and `fill()`
writes the words for the device in hand: W/S, E and Esc, or D-pad, A and B (Xbox letters, since
Godot's own `JoyButton` constants are that layout; a PlayStation or Switch table keyed by
`Input.get_joy_name` is the hook, `docs/DECISIONS.md` M52). `{pause}` is the one verb whose action
differs by device: Esc on `cancel`, Menu on `menu` - and a pad's B, on `cancel` too, does NOT pause:
the world refuses a `cancel` that arrived as a pad button, by class, so B is only ever "go back". `GameManifest.controls_hint` is data in the same
tokens, and `problems()` refuses a hint naming a token no device has a word for, or naming none.
`fill` is applied to help templates and the hint ONLY - never to an item's description, a
candidate's effect or anything from data; the pause screen fills each template at its own return.
`world_scene._input` classifies every event by its CLASS (never its device id: a key is 16 since
4.7), a stick only past the map's own deadzone read once at `_ready`, and a harness
`InputEventAction` says nothing, so a scripted session stays where it was. It is a READING that
consumes nothing and never goes through `_gate`, which would swallow the press `_unhandled_input`
is about to read. On a change it runs `reprompt(device)` over every CanvasLayer child that answers
it - the `_rebind_style` driver - and `_mount_ui` does the same at mount, so a screen opened after
the switch opens in the right words with no call site per screen; `test_prompts_follow_the_pad`
asserts membership over whatever is up. `ControlsHint` has a width now (`text_width`, the window
less a margin either side), clips and ellipsises to it, and `test_controls_fit` measures every
manifest's hint on disk in both devices' words: the shipped hint drew 356 design pixels on a 320
window, "pause" off the edge, from the first commit until it was measured.

**A stick matches an action by AXIS, and a menu reads it through the gate.** `is_action()` is
membership - a motion on the Y axis "is" `move_down` whichever way it points - and only
`is_action_pressed()` carries the sign; a motion event's own `is_pressed()` is the engine's 0.5
toggle point, never the action's deadzone; and a held stick sends one event per value change
(`core/input/input_event.cpp` at the 4.7.1 tag, pinned by `test_engine_assumptions`). Every cursor
here read the first and tested `move_down` first, so a stick pushed up moved the cursor DOWN, once
per wobble - measured on the shipped pause screen through a real motion event, and invisible to
every test because every test pressed actions. So a screen opens its handler with
`InputGate.is_press(event)` (a motion event always passes, or its release never reaches the latch)
and reads a cursor through `_gate.pressed(event, action)` and nothing else - `test_prompts` reads
`scripts/ui/` for any other cursor read. One walking speed past the map's deadzone:
`Locomotion.read_input()` hands the game a DIRECTION, never a fraction, and it lives at that seam
rather than in `step()`, which is also what an NPC's brain walks by. `ArenaSim.AXIS_THRESHOLD` is
therefore a sector over a unit vector - thirty degrees off an axis - and not a strength.

## Windows and layout audits

**EVERY screen is a window now, and the audits are what keep them honest.** `test_battle_layout`,
`test_pause_layout`, `test_shop_layout`, `test_slot_layout` and `test_dialog_box_layout` all ask
the same three questions - unrelated things must not INTERSECT, a thing inside a window must be
enclosed by that window's CONTENT rect (`UiChrome.inner_of`, never its outer one), and a cursor
covers a whole row or none of one. The shop and the pause menu had NO layout gate before M42, and
each grew one the day it was rebuilt - written first, against the version that shipped, so it is
proven to measure something before the screen moves underneath it. Both found real defects that
way: a shop help line naming a key nothing binds, and a price column drawn across its own name.

**A Label with no width does not clip, wrap or complain - it draws straight out of the window.**
Two screens shipped that: an item name ran under its price, and a member's name ran off the
screen. Both are bounded and `OVERRUN_TRIM_ELLIPSIS` now. A trimmed name still reads; a name with
a number printed through it does not. The audits measure the DRAWN width, so a clipping label is
measured at its box rather than at the string it would have been.

**Everything a screen is drawn WITH lives in `UiChrome`, and every colour it uses is a ROLE.**
One font (Pixel Operator 8, CC0, named by `gui/theme/custom_font` so no screen has to ask and
none can forget), at one size, because a pixel font is drawn for one and a heading that scales it
is the blur the font replaced - a title is told apart by a header band and capitals instead. A
window is a `frame()`: fill, a one-pixel rule, square corners, an optional band carrying its name.
The cursor is a `select()` bar drawn UNDER the row, which replaced a `"> "` glued to the front of
the row's own text - a marker inside the string is one every reader has to parse back out, and it
shifted the text sideways to hold itself. `SpriteStyle.UI_ROLES` is the eight names a style must
define and `problems()` refuses a style missing one; `test_ui_chrome` reads every
`ui_color("...")` out of `scripts/ui/` and requires it to be on that list, because a role is a
STRING and a typo draws a colour nobody chose. **`hp` and `mp` are the only colours on a screen**,
which is Persona 5's own stated rule and what makes a bar read at a glance rather than parse.

**A slot list has a CAPACITY, and it is the third thing MAX_PARTY's rule asks for.**
`GameConfig.MAX_SAVE_SLOTS` is 12: two screens draw one row per slot down a 180px window, and at
16 BOTH the pause menu's slot page and the save point walk their last rows off the bottom of it -
measured, silently, with every other gate green, because nothing headless looks at where a Label
ended up. So the data DECLARES the ceiling, `GameConfig.problems()` refuses more, and
`test_slot_layout.gd` measures both screens AT it. Any two of those three without the third is
the hole the pattern exists to close, which is what M27.1 found for the party.

Twelve rather than the fifteen that measurably still fits, because every reference game offers
one slot or three - the ceiling is nowhere near a real game's need, and the headroom means a font
or padding change cannot quietly push the last row off. The pause menu's half of this was
PRE-EXISTING and untested; the save point did not introduce it, it made it visible.

**Containment is never the whole assertion.** `test_slot_layout.gd` also requires every slot to
get a row, the rows to be DISTINCT, and them to go down the screen in order - because a screen
that drew nothing, or stacked all twelve rows on one line, is comfortably inside any window. That
is M36's lesson applied before the bug rather than after it.

## Palettes and options

**A PALETTE is the player's half of that, and `_bind_style` is the only place it is laid on.**
A `UiPalette` under `data/palettes/` is a named set of all eight roles, and
`SpriteStyle.with_ui_colors` returns a DUPLICATE wearing it - never in place, or recolouring one
style would recolour it for the Sprite Lab and every suite in the process. `_style_source` is kept
beside `_style` because a palette composes over the STYLE: composing over the last composed result
works once and never gets back. The eight move together or they do not move - FF6 offers three
colour bars because its window is one colour, and here `text` has to stay legible on `panel`;
*Parchment* inverts the value order and only reads because all eight went with it. `Settings`
stores the ID ONLY and the world resolves it, so "a palette this build no longer ships" falls back
in exactly one place.

**A recolour is a DRIVER over every layer that answers `restyle`, never a list of the ones that
need it.** `_rebind_style` recomposes the style and then calls `restyle(_style)` on every
`CanvasLayer` child that has one. It shipped as a list - the dialog box and the controls hint, by
name - and the title was not on it: the first person to play the options page recoloured from the
title, pressed Esc, and found the title behind still in the old palette while everything after New
game was in the new one. Each screen answers its own way: the hint in place (a fresh one would put
"use the arrow keys" back on the screen of somebody an hour in), the dialog box, the title and the
options page by rebuilding (a StyleBox made once in `setup()` is made again, and a second way of
applying colours is a second thing to keep in step). No conversation can be open when a recolour is
asked for, since the pause menu opens from `WORLD` only. `test_options_palette` asserts the
MEMBERSHIP - every window any layer is drawing, over both bases - so the next long-lived screen
fails there without being named. **`open_title` must hand the screen `_style` and never the style
that came in** - it did the latter until M46, so all four palettes drew a byte-identical title, and
only a photograph found it. **A test that proves a property at boot says nothing about it after a
live change**: the title-at-boot test was green throughout.

**OPTIONS IS ONE SCREEN AND TWO STATES, and the walks are what proved it has to be.** The page is
reached from a title row and a pause-menu row; the pause menu is CLOSED on the way through,
because no overlay in this game opens over another - so the trace is `paused -> world -> options`,
the `lose_battle` two-hop, and the open is deferred, the `OP_SHOP` rule. `Router.State` therefore
carries `OPTIONS` **and** `OPTIONS_AT_TITLE`: a game runs behind one and not the other, and leaving
them goes to different places. It shipped as one state with two exits and the seeded walks
minimised it to five steps on the first run that reached it. **A state whose legal exit depends on
something nobody wrote down is not one state** - and the tell was already in the model file, whose
entry declared neither `game_running` nor `no_game_running` because neither was always true.

**Rows about how the game PLAYS go on the same page, and a row that would offer one value is not
drawn** (M51). `PlayChoices` is the one list of axes (fights, movement, saving): what a manifest
offers on each, what it declares, which value is in effect (`effective`, the ONE fallback for an
unknown or unoffered word, and a silent one, because the settings file is the player's across every
game), and the word a row shows. The world hands `OptionsMenu` a dictionary of axis -> word for every
axis the game in view offers two or more values on - the game on OFFER at the title, the running one
over the world (`_manifest_in_view`) - and the menu draws a row for each axis it has a row for,
appended after Window. A press emits `play_requested(axis)`, the world writes `PlayChoices.next` of
the value in effect, and a pick takes hold the next time it is read: a fight style when the next
fight opens, movement and saving as the page closes over a running game, where
`_apply_play_choices` binds the config again (`_effective_config`: the choices laid over the `at()`
copy, never the manifest's own resource) and rebinds the player and every NPC to it.

**A row that carries a VALUE and a row that opens a PAGE are different rows.** `PauseMenu.Row.SOUND`
was the volume, so the menu had to be handed the word "Normal" and `PauseScreen` needed a special
case in `_label_for` to draw it. It is `Row.OPTIONS` now, the label table has a word for every row,
and `of()`/`refresh()` lost an argument - which is the v10 rename lesson again: the compile gate
enumerated all five call sites, and a positional argument removed from a nine-argument list is not
something to find by eye.

## Shop, equipment and status

**A shop is a COUNTER, not a list.** The screen is the anatomy every classic shop converges
on, and M18 shipped without most of it: an item list with prices RIGHT-ALIGNED in their own
column and the owned count beside them, a purse panel that becomes the running total while a
deal is being sized, a description bar in the item's own words (`ItemDef.description`, which
existed since items did and no screen showed), and the keeper's window along the bottom in
the DialogBox's shape. Windows over the LIVE WORLD, never a full-screen dim - a shop is a
place you walked into. The buy flow is pick -> **how many** -> confirm: the count step is what
lets a player buy three of something, and the total travels on the Deal so the number they
agreed to is the number the purse moves by. The keeper's words are `ShopDef` fields with
template defaults, so a game re-voices a merchant without touching a script, and a refusal is
SAID as well as thudded.

**A description is drawn in a bar, and the bar is a Label with no width.** Every shipped item
description overran it and ran off the screen until M50.4 measured them - in the real game only, because
every shop audit measured fixture rows. `ShopScreen` bounds and trims that label now, and
`test_shop_layout` holds both halves: every shipped description fits the bar with room to spare, and a
fixture sentence too long for it is trimmed rather than drawn across the screen. The shipped words
cannot exercise the trim, which is why it has a case of its own.

**Equipment is a menu command of its own, and the flow is SLOT-FIRST.** `Row.EQUIP` sits
between Items and Save, which is the order every classic command menu uses and the one thing
a player navigates by muscle memory. It opens a slot list built from `ItemDef.SLOTS` -
"Weapon: Bronze sword", "Armor: (nothing)" - and a slot opens the carried gear that FITS it
plus a `(take off)` row. M19 shipped this as a confirm-toggle inside the bag instead; it was
fully tested, fully green, and the first person to play it said it should be its own screen,
because that is where every game it was modelled on keeps it. See `docs/GENRE_CONVENTIONS.md`.

The filter is what makes the page safe: a slotless item is never a candidate, so a tonic
cannot be offered as armour - the offer is never made, rather than refused at confirm time.
The take-off row is always drawn (so no slot can strand a cursor) and taking off an EMPTY
slot is refused, the empty-slot-load rule. Both answers pop back to the slot list before the
world hears them, so every refresh lands on a page whose rows are the template's own
vocabulary rather than on a candidate list built from a bag that is about to change.

**The preview is a SWAP, and the readout is what makes it one.** `_candidate_effect` words
the delta against what the slot already holds, so wearing what is already worn reads "no
change" rather than promising its stats a second time; `_stats_label` puts "Atk 5+3 Def 1+0"
beside the purse, because a delta needs a number to be a delta OF. Both are worded by the
WORLD - naming a stat is a Registry question and `PauseMenu` may not ask one. A game with no
`CombatDef` gets no readout at all rather than a screen inventing a stat it does not have.

**The band draws ONE of those readouts at a time, and the layout audit asks the third question now.**
Both are laid against the band's right edge and bounded with an ellipsis, and the purse steps aside for
the gear readout on the two pages that equip - a slot's title, a purse and a 98-pixel readout together
need more band than a window beside the party panel has. They were two hand-written offsets on unbounded
labels, drawn through each other and out under the party panel for four milestones, found by
photographing a session rather than by any gate (`docs/DECISIONS.md`, the stats-readout entry). What hid
it is the part worth keeping: `test_pause_layout` never opened an Equipment page, so the readout was
invisible in every test; its containment rule skips anything whose parent is not a window, and a header
BAND is not one; and the file's own notes promised "nothing unrelated shares pixels" while never
implementing it. It asks that now, at the candidate page - and found a second fault the same minute, so
`PauseScreen.READOUT_CAPACITY` is the widest figure a member's bars are laid out for: declared there,
measured by the layout audit, refused past by `test_battle_content`.

`Kind.UNEQUIP` carries the slot rather than an EQUIP carrying an empty item: a verb spelled
as the absence of its opposite is one every listener has to remember to decode, and the one
that forgets equips nothing and reports success.

**The bag keeps the marker and loses the verb.** An `(E)` on the row still finds what is worn
at a glance, but `confirm()` on the ITEMS page answers NONE again - a potion heals in every
RPG ever written, where "use the rope on the well" is a puzzle, so a use verb stays a game's
business. **What is worn is not on the sell counter**, and that refusal lives in the world
rather than in ShopMenu: the counter has no business knowing what equipment is, and a spare
copy stays sellable while one is worn.

**The status page is a READOUT, and every line of it is worded by the world.** `Row.STATUS`
sits after Equipment - Item, Equip, Status is the genre's order - and opens a page with
nothing on it to press: `confirm()` answers NONE, and the view draws no cursor, because a
cursor on a page with no verb points at something that does not exist. The lines come from
`world_scene._status_lines()`, because knowing that "Level" is what this game calls one, and
whether it HAS one, is a manifest question a pure menu may not ask. A game with no
`CombatDef` gets the gear lines only, and a game with nothing at all gets "(nothing to
report)" rather than a page of blanks. At the top of the xp curve the page says so instead of
promising a level that is not coming.

## Credits

**The credits are a SCREEN, because the licence says so and the genre does not.** The references
put no credits option on a title at all and roll staff after an ending, which a template with no
ending cannot do; what decides it is the LPC generator's own README, which requires the credits be
"accessible from within your game or app and can be reasonably discovered by users ... shown on the
'Credits' screen directly, or provide a visible link". So a Credits row sits on the title, and
`CreditsMenu` (pure) pages the notice and then every artist by name while `CreditsScreen` paints.
The world reads `assets/generated/<style>/credits.json` and hands it in, because knowing where a
style's art lives is a question about the running game and a view may not ask one; a style that
draws its own art has no such file, and the notice SAYS that rather than erroring. No cursor at
all - there is no verb on the page, which is the status page's rule.

**Artists in full, never one row per work.** The payload is 43 artists over 42 works and the LPC
character layers carry up to eleven authors each, so a per-work row would ellipsise exactly the
entries with the most people to attribute. Paged rather than scrolled for a harder reason than
room: every layout audit here collects four node classes by EXACT class, so a list inside a scroll
container is a screen no gate can see.

**A page never splits a paragraph, and only looking found that.** The first build broke page one
in the middle of "Some layers are share-alike, so the" - inside every bound, distinct, in order,
correctly wrapped, and green everywhere. `_paginate` takes BLOCKS now, and a name and a sentence
are the same shape to it: a run of rows that means nothing in halves.

**`CHARS_PER_ROW` is set from a measurement and kept honest by one.** The wrap is a character
count because a pure class has no font; at 46 it put the two source URLs at 296 and 301 pixels in a
292 pixel row. `test_credits_layout` measures EVERY line the menu can produce with the real font,
so a name trimmed to "William Thomps..." fails the build - a truncated artist is a failed
attribution, not a cosmetic loss, and no other gate here can see it.

**`read_the_credits.json` is in `pack_check.sh`'s list**, and that is the point of it. The whole
failure mode of this feature is "credits.json did not get packed", which every gate running against
`res://` is structurally blind to - the shape M14 shipped in the audio seam.
