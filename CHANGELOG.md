# Changelog

All notable changes to dhancha are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.17.2] - 2027-01-01 — letters that are kept, and what can be switched off

For salai, whose frames were letters for the most part, and which had to dress its buttons itself. A frame of its window with a menu
open takes 0.9 ms now at 1280 x 720, from 5.8, and 4.6 at 3840 x 2160, from 15.7. **It needs sadish 0.12.3.**

### Changed — a letter is filled once, and then kept

The outline of every letter in view was read and filled anew in every frame. What a letter covers of each pixel is kept now, by
face, em and character (`src/letters.cyr`), and a run joins the masks and lays its ink over them. MEASURED on x86_64, Liberation
Sans at 16 px:

| | 0.17.1 | 0.17.2 |
|---|---|---|
| 60 letters | 5.3 ms | 0.21 ms |
| the same, for the first time | 5.3 ms | 1.2 ms |

- ⛔ **No pixel moves.** 43,100 random runs in the 2,155 faces of a desktop, at ems from 6 to 145, with clips, off the edge, and
  with the axes of variable faces moved, are the same to the bit as the way it was. `programs/letters_test.cyr` holds that in CI
  on a face that it builds itself.
- **What a hostile face may cost is bounded as before**, and at the same letter: one that is kept is charged to sadish's budget
  what it cost when it was filled.
- ⚠ **It takes 378 KB of the heap once**, at the first text in a face, and never more: when that is full it begins anew. A frame
  takes less of the arena, 66,152 B for the twelve labels of `text_arena_test` from 92,120.
- A letter wider or higher than 128 px is filled each time.

### Added

- **`dh_widget_set_enabled(w, on)`** and **`dh_widget_enabled(w)`**: any widget, and all that is in it, can be switched off. It is
  there to be read, in rupa's `faint`, and does nothing: Tab passes over it, and a press, a wheel or a key goes to what it stands
  on. If it had the focus it has it again when it is switched on. A row that is off is stepped over like an inert one. What is
  seen in it can still be scrolled.
- **`dh_text_forget()`**: for an app that changes the bytes of a face or puts another in its place. A face is known by where it
  is and where its axes are.

### Fixed

- **A BUTTON and a COMBO show that they have the keys**, by their edge in the accent. Nothing did, and Tab went through a row of
  buttons without a sign of where it was. An edge of the app's own (`dh_widget_set_border`) stays as it is.
- **A ticked box in the chosen row of a list, a menu or a grid can be seen.** Its tick was drawn in the ink for the accent, and
  the box stands beside that: on a dark theme it was dark on dark, and looked as if it weren't ticked.

### Worth knowing

- The one cost that a warm frame can still have, sadish's line of sums, is as wide as a letter and no longer as a run: 136 B where
  `text_arena_test` had 6,176. A gate that wants 0 B warms up with the letters that it will draw.
- `programs/letters_test.cyr` (35 checks) and `programs/enabled_test.cyr` (258) are new, and `accent_test` holds the button, the
  drop-down and the ticks.

## [0.17.1] - 2027-01-01 — numbers that are moved, and boxes that are ticked

For salai, whose panels move numbers, tick boxes and can be sized, and which is being ported from egui.

### Added

- **`dh_slider_new(min, max)`**: a knob on a track. It is taken where it is pressed and does not jump, and beside it a press
  brings it to the pointer. With a step it stops at each, and its `max` is always a stop.
- **`dh_number_new(decimals)`**: a number that is dragged sideways, a step for each pixel. 150 with two decimals is shown as
  `1.50`. A click that drags nothing, and Enter, are ACTIVATE, for an app that lets somebody type there.
- **`dh_divider_new(side, size, min, max)`**: a bar between two panes of a BOX_H or BOX_V that sizes one of them. It stays in
  its box, and lights up under the pointer.
- **`dh_check_new(text)`**: a box that is ticked by a click, also on its text, or by Space.
- **`dh_value`, `dh_value_set`, `dh_value_set_range`, `dh_value_set_step`** for the first three, **`dh_check_on`** and
  **`dh_check_set`** for the last.
- **`DH_EV_DONE`**: an edit is over, and the value is not the one that it began with. DH_EV_CHANGE comes for each value on the
  way, for a preview; DH_EV_DONE once, which is one step of an undo history.
- All four are worked by the keys as well, and the one that has them shows it in the accent.

### Worth knowing

- **The numbers are whole, and the app says what one of them is**: a strength from 0.01 to 1 is a slider from 1 to 100. Nothing
  is rounded while somebody drags, and a drag is counted from where it began, so that it gives the same in one event and in a
  hundred, and comes back from beyond a bound.
- ⚠ In a frame arena they need a key (`dh_widget_set_key`), as everything that is held for more than one frame does.
- ⚠ A widget is 440 B, from 392. Every offset above is where it was. An arena of a fixed size has to be larger.
- ⚠ A press on a DIVIDER gives it the focus, and Tab stops at it: a pane that only a mouse can size is no use without one.
- `programs/value_test.cyr` is new, 269 checks. 400 sliders of any range, step and width are held against a second copy of the
  rule that looks at every stop.

## [0.17.0] - 2027-01-01 — pictures

For the icons of AGNOS, which crab shows first: a folder before the name of a folder, in the ink of the theme.

### Added

- **`dh_tree_set_picture(record, pic, wide)`**: a picture before each name of a TREE. `pic(ctx, i, at)` draws the one of node `i`.
  A `DhTreePic` at `at` says where, by what it may not be drawn beyond, in which ink, and whether the node is open. Only nodes
  in view are asked for theirs, and a frame still costs the heap nothing. A press on the picture is one on the name.
- **`dh_draw_mask(sds, mask, mw, mh, x, y, clip…, ink)`**: a shape in one colour, from a byte of coverage a pixel. Made once, it
  can be drawn in any ink of any theme. rekhachitra's `rkc_coverage` makes such a mask out of an SVG.

### Worth knowing

- Nothing is different without the two: the record of a TREE is 16 B longer, which `dh_tree_state_new` takes care of.

## [0.16.0] - 2026-12-31 — a tree of nodes that open and close

TREE, for the scene of salai, whose panel is an egui tree until now, and for the folders of crab.

### Added

- **`dh_tree_state_new(node, name, ctx, open)`**: the record an app keeps. In it are which nodes are open, which are chosen,
  and how far it is scrolled. So an app that makes its widgets anew for every frame loses nothing with the frame. `open` says
  how nodes begin: 1 for a scene, 0 for folders.
- **`dh_tree_new(record, row_h)`**: the widget that shows it. It asks two functions of the app for its nodes, a flat list in
  tree order with a number and a depth for each. The number is the app's own, and any is allowed, 0 and -1 too.
- **The mouse**: an arrow opens and closes. A click on the rest of a row chooses one, with Shift it adds one, with Ctrl it adds
  one or takes it away. The wheel scrolls down, and with Shift sideways. The other buttons are the app's, for a menu.
- **The keys**: Up, Down, Page Up, Page Down, Home and End; Right opens and goes in, Left closes and goes out. With Shift they
  add. Enter and Space are ACTIVATE.
- **`dh_tree_event(w, ev, id)`**: which node an event is for, and whether it is on the arrow or the name. It answers for a
  dragged node and for the one it is dropped on, too.
- **`DH_EV_TOGGLE`**: the user opened or closed a node. An app that reads a folder when it is wanted reads it then. Until it
  has, `DH_TN_BRANCH` gives a folder its arrow.
- `dh_tree_reveal` opens what is above the node chosen last and scrolls to it. `dh_tree_forget` is for a node that is gone and
  `dh_tree_reset` for other nodes. A hint is shown while there is no node.

### Changed

- **A double click is found by the widget's key, if it has one.** It was by its address, which in a frame arena is another
  widget's by the second press.

### Worth knowing

- **A frame costs the heap 0 B**, with widgets that are kept and with ones made anew, and the arena holds as much for five
  thousand folders as for ten. A row is no widget: only rows in view are drawn, and only their names are asked for.
- ⚠ **Every node of the list is still asked for its number and depth in each frame.** Measured with a window of 300 x 600 and
  the system font: 1.56 ms a frame for 20 nodes, 1.70 for a thousand, 2.30 for ten thousand, 7.1 for a hundred thousand.
- ⚠ In a frame arena a tree needs a key, or it loses the focus and a click with the frame.
- A widget is 392 B as before, and no dep moves. abacus, crab, puka and settle pass their suites on this release as on their
  own, and build for AGNOS. A tree has not run there.
- `programs/tree_test.cyr` is new, 324 checks: as salai's panel, as crab's folders, and next to a slow second copy of the rules
  on 150 trees made at random. Of 59 faults put in on purpose it misses one, another order in a hash table that changes
  no answer.

## [0.15.0] - 2026-12-29 — the accent is where the keys go

The desktop's rule (aethersafha, 2026-12-26): the accent marks where the keys go, and nothing else.

### Changed — what looks different

- **The text of a GRID's chosen cell can be read.** It is in `dh_theme_on_accent`, as a LIST's row has been since 0.9.20. It
  was in the ordinary ink, 1.27:1 on MUDRA dark.
- **In a window without the keyboard there is no accent.** The chosen row or cell and selected text have the muted ground
  they have in a list without the focus, and a field shows no caret. `dh_dispatch` learns it from the FOCUS event. An app with
  a loop of its own calls `dh_window_focus_set`; one that does neither looks as before.
- **The caret is in the accent.** It was in the ink of the text.
- **A PROGRESS bar is filled with `mute`.** It was the accent, and a bar has no keys.

### Added

- `dh_window_focus_set`, `dh_window_focused`, and `dh_has_keys(w)`: `w` has the focus and the window has the keyboard. An app
  that colours something for the keys asks this and not `dh_focus_within`.
- **A mark on a row or a cell**, `dh_widget_set_marked`: a bar of 2 px at its left edge, for what the user picked out, which is
  not the row the cursor is on.
- `dh_widget_set_indent`: px at the left edge of a LABEL or a BOX that stay free. Text, cells and the highlight begin after
  them, and a press on them is one on the row. With 3, a mark stands beside the highlight and is seen on every row.

### Worth knowing

- ⚠ A widget is 392 B, from 384. A frame arena of a fixed size needs that much more room.
- rupa moves 0.2.2 → 0.2.3, whose colours clear 4.5:1 for text, and setu 0.10.0 → 0.11.0, of which dhancha uses nothing new.
- `programs/accent_test.cyr` is new, 222 checks: in each of the four themes, for each thing that can have the keys, no pixel of
  the accent is outside it. 21 faults put in on purpose each make it fail.

## [0.14.0] - 2026-12-28 — copy, cut and paste in a text field

A TEXTINPUT takes Ctrl+C, X and V, for an app that says where they go. An app that does not is not changed: the keys
reach its handlers and nothing else, as before.

### Added

- **`dh_clipboard_set(ctx, copy, paste, due)`**: three functions of whoever has the connection. The toolkit has no
  clipboard and no protocol for one. cylander's `cyl_copy`, `cyl_paste` and `cyl_due` fit as they are, on aethersafha
  and on Wayland. `dh_clipboard_copy` copies for a widget that is no field.
- **`DH_EV_PASTE`**, the text that was asked for. It comes when the other program has given it, which may be later, and
  it goes to the widget that asked if that still has the focus. A handler may take it. Otherwise a field puts it in.
- `dh_text_copy`, `dh_text_cut`, `dh_paste_ask`, `dh_text_paste` and `dh_text_paste_len` for the app.
- `dh_loop_run` waits no longer than `due` says.

### Worth knowing

- **A paste goes in whole or not at all.** One that has no room changes nothing, the selection included, and
  `DH_EV_PASTE` stays unconsumed, so an app can say so. A number cut in half is another number.
- **A field has one line**: a line's end and a tab become a space, line ends at the very end go, and so do control
  characters.
- **What was not copied is not cut.**
- KEY from `dh_setu_map_input` has 1 or 0 in `b`, also where setu 0.10.0 says in a second bit that Ctrl is held.

setu moves 0.9.2 → 0.10.0. Nothing of this has run on AGNOS. `clip_test` is new.

## [0.13.1] - 2026-12-28 — an app that keeps its tree: keys as characters, a field to edit in, a loop

What a program needs that builds its widgets once and changes them in handlers. abacus is the first, and
until now there was none: crab and puka drive their own loops and call neither `dh_dispatch` nor `dh_run`.
Both pass their suites on this release as they did on 0.13.0, and crab's rendered frames are byte-identical.

### Changed — read these if you call `dh_dispatch`

- **A handler hears three more events**: `DH_EV_FOCUS_IN` and `DH_EV_FOCUS_OUT` when input moves the focus,
  and `DH_EV_CHANGE` when it changes a text or a choice. A handler that counts events without looking at
  their kind counts these too.
- **An event the toolkit makes itself lasts until its handlers return.** Each was 56 B of the heap, never
  freed; it is on the stack now. A handler that keeps one takes a `dh_event_copy`.
- **A press and a key that no handler takes do more**: a press on a row or cell chooses it, the arrows, Page Up
  and Down, Home and End move the choice of a focused LIST or GRID, and Enter or Space there is `ACTIVATE`. A
  GRID can have the focus. The wheel scrolls what is under the pointer, and what is around that once it is at
  its end.
- **A TEXTINPUT is cut at its own box.** A longer text ran on over what stood beside it. It scrolls instead, so
  that the caret is in view.
- **A widget is 384 B**, from 328. A frame arena of a fixed size needs that much more room.

### Added

- **Keys as characters** (`src/keys.cyr`): `dh_key_sym` from a HID usage to a character or a DhKey, for the US
  layout; `dh_keys_feed` and `dh_keys_repeat` for the modifiers held and the repeat, which the desktop does not
  send. New names: `DH_KEY_ESC`, `_INSERT`, `_PGUP`, `_PGDN`, `_F1`, and `DH_MOD_*`. ⚠ `dh_setu_map_input` still
  hands out usages, because crab and puka read those.
- **A selection in a TEXTINPUT**, by Shift and the arrows, by the pointer, by a double and a triple click, and by
  Ctrl+A; Ctrl goes and deletes by words. `dh_text_select`, `dh_text_delete_sel`, `dh_text_insert_str` and
  `dh_text_key_mods` for the app. A hint while the field is empty: `dh_widget_set_hint`. ⚠ aethersafha keeps every
  Ctrl chord, so on AGNOS those do not arrive yet.
- **COMBO** (`src/combo.cyr`), a box that opens a list to choose from: `dh_combo_new(items, count)`. The root has to
  be a `NONE` container. An opening costs the heap nothing once its rows are made.
- **A loop** (`src/loop.cyr`): `dh_client_run(c, surf, font)` waits, dispatches, lays out and presents until
  `dh_quit`, a closed window or a lost compositor. It waits with `fd_wait_ready`, so an idle app sleeps, on an AGNOS
  from 1.57.18 too. `dh_loop_run` takes any source of events and not only setu, for an app that also runs elsewhere.
- **Text of any size**: `dh_widget_set_text_em`; the system font is enlarged by whole steps. A face for a widget and
  what is below it: `dh_widget_set_font`. `dh_widget_set_text_align`, and an ellipsis with `dh_widget_set_elide`.
  `dh_text_width`, `dh_text_width_n` and `dh_text_fit` measure as the draw draws.
- `dh_scroll_by`, a BOX that scrolls (`dh_widget_set_scrolls`), a thumb (`dh_widget_set_scrollbar`),
  `dh_widget_remove`, `dh_surface_invalidate`.

### Not proven

- Nothing here has run on AGNOS. It builds for it, and the suites that need no socket pair do. The waiting there is
  the kernel's and was not tried.
- On aarch64 six of the suites were run, under qemu.

Six suites are new: `keys_test`, `select_test`, `combo_test`, `label_test`, `routing_test`, and `loop_test`, which runs
the loop over a real setu socket. `event_test` skips the three new kinds in its counts, and `progress_test`'s pin on the
size of a widget was moved by hand.

## [0.13.0] - 2026-12-24 — the system font is built once, not once per label

A label under the system font rebuilt kashi's whole font before it drew. It is now built once, and with the
new toolchain a short label takes about a tenth of the time it took at 0.12.0. Routing an event to a widget
cost 2,048 B of a heap with no `free`, and costs nothing now; each event it causes, for a hover or a click,
still costs 56 B. The toolchain moves 6.7.18 → 6.7.24 and all five deps move to the tags cut for it. It is a
minor release because three answers change, and they are listed first.

### Changed — read these if you consume dhancha

**On agnos, `dh_client_next_event` waits for an event.** setu's default read gives up after 8 s there and
never on Linux, so on agnos 8 s without input came back as -6, "the compositor is gone", and a loop that
ends on a negative ended an idle app. It now waits as long as it takes on both targets, and -6 means what
its comment says. crab and puka call neither it nor `dh_setu_read_event`. ⚠ The wait itself is setu's and
still spins on agnos. ⚠ Proven on Linux, with setu's deadline cut to 30 ms to stand in for agnos's, and
not run on agnos.

**The system font draws 135 more characters.** kashi 1.4.0 gave cells to dashes, curly quotes, bullets,
arrows, check marks and CP437's pictures, and lets one cell stand for several characters: '╭' is drawn
as '┌'. All of them drew '?' until now. ⚠ A name with an en dash or a curly quote now looks nearly like
its ASCII neighbour, so text a user is asked to approve should not rely on the picture alone.

**A TrueType glyph is placed by its side bearing** (rekha 1.2.2), as FreeType does. By rekha's count on
this host's fonts it moves 4 % of the outlines, each by one font unit. ⚠ A face built by hand for a test
needs its `hmtx` bearings filled in. Three suites here had zeros under outlines that start at 10 and 100,
and two of them failed on it. With the bearings those outlines have, `text_arena_test` prints exactly what
it printed at 0.12.0.

⛔ **The setu floor is 0.8.12**, the first with `setu_read_msg_ms`. crab and puka are on 0.9.1.

### Fixed

- **The bitmap arm builds the font once** (`dh_draw_text_ink`, `src/surface.cyr`) and looks a glyph up
  once, not once per row. An empty label paid the rebuild too.
- **The one event and the one message are static** (`src/event.cyr`, `src/setu_input.cyr`). They were heap
  blocks made on the first poll and kept in globals. Since cyrius 6.7.19 a program can send every `alloc`
  to a scope of its own (`alloc_push`), and a first poll inside one left both globals pointing into memory
  the scope then gave back. SHOWN before the repair: the second poll wrote 136 B over the caller's data, 56
  for the event and 80 for the message. A first event is also no longer lost when the heap is full.
  ⛔ **A scope still has to open after the first poll and the first frame.** Four more blocks are made on
  first use, kept, and lost with the scope they were made in: setu's input buffer for a client, sadish's
  scratch for a scalable label, rupa's default theme, and dhancha's own render target for a surface. The
  roadmap has what each one does and what it waits for. After one poll and one frame outside, as large and
  as detailed as any to come, the same in a scope loses nothing: 0 B overwritten and the same pixels. crab
  and puka cannot meet it, since their cyrius 6.7.18 has no such scopes.
- **Routing an event costs the heap nothing.** `dh_propagate` and `dh_focus_advance` each took a 2,048 B
  list from the heap per call, and `dh_canvas_blit_rgb24` 32 B per blit. All three are on the stack. A
  comment in 0.12.0 called the polled event the last allocation on the input path; it was not. ⚠ Each event
  that a dispatch causes still costs 56 B: one for Enter on a focused button, two for a motion from one
  button to the next. `dh_emit` and `dh_emit_drag` allocate it, and the roadmap says why.
- **The programs end in `SYS_EXIT`.** 17 of them ended in a literal 60, which is `winsize` on agnos. The 16
  that build for agnos each ran `main` a second time there and took that result, and 0.12.0's `event_test`
  and `text_arena_test` fail for it. Every suite that exits with its failure count now holds it at 255,
  since 256 leaves as 0.
- **`font_render_test` checks something**: each label must draw. It writes its picture to `build/`.
- **CI and the release download cyrius's installer before running it.** Piped into `sh`, a failed download
  was an empty script that passed.

### Changed — each dep to its latest tag

| dep | from | to | what reaches this repo |
|---|---|---:|---|
| sadish | 0.12.1 | **0.12.2** | no pixel moves |
| rupa | 0.2.1 | **0.2.2** | its version stamp |
| rekha | 1.1.2 | **1.3.1** | the side bearing above; the five names called here keep their arity |
| kashi | 1.3.0 | **1.5.0** | the characters above; no glyph that drew before moves |
| setu | 0.9.1 | **0.9.2** | a client record is 320 B; on Linux a resize is refused with -45 while 32 replaced buffers wait |

**39 lock entries, 5 commit-pinned** — sadish `df1e858`, rupa `8865e0a`, rekha `5d83b7a`, kashi `e175547`,
setu `17ad8bf`. cyrius's `alloc_scope` and `mmap` modules are new in it. cyrius prints one `note:` that
sadish 0.12.1, which rekha names, is not used: this manifest's 0.12.2 is.

**308 installed faces draw the same.** Every seventh TTF and OTF file under `/usr/share/fonts`, those of 20
MB and more left out (250 and 58), a 40-character ASCII run at 12, 16, 24 and 32 px, 0.12.0 on its own pins
against this tree: 1,232 frames, none blank, all byte-identical.

### Measured

`dh_draw_text_ink` with the system font on a 400x44 surface, `CYRIUS_DCE=1`, fastest of 75 batches of
2,000 calls over five alternating runs. ⚠ The machine was busy, so read the ratios.

| label | 0.12.0 | 0.12.0's source on the new pins | 0.13.0 |
|---|---:|---:|---:|
| empty | 45.5 µs | 30.0 µs | **0.03 µs** |
| `Settings` | 57.9 µs | 37.0 µs | **5.5 µs** |
| 40 characters | 108.3 µs | 61.3 µs | **27.9 µs** |

A label with an accent, '…', an unmapped character, DEL and a control byte, clipped mid-glyph, gives the
same pixel digest in all three.

| | 0.12.0 | 0.13.0 |
|---|---:|---:|
| heap to route one event to a widget, before what the event itself causes | 2,048 B | **0 B** |
| smoke, `CYRIUS_DCE=1` | 43,760 B | **12,808 B** |
| smoke for agnos, `CYRIUS_DCE=1` | 44,200 B | **12,760 B** |
| `text_test`, no DCE | 715,560 B | **598,776 B** |

The sizes come from the new pins: 0.12.0's source on them gives the same figures for the smoke and for
`text_test`.

### Tests

All 20 suites pass, with no compiler, lint or format warning. `text_utf8_test` counts 210 scalars that
reach a CP437 cell where it counted 128: 82 of kashi's 91 aliases name one. Built for agnos, 19 of the 20
run under the mirshi emulator and pass; `poll_test` needs Linux sockets and does not build there, as
before. The changes in `src/` were undone or turned round one at a time, 23 mutants, and a suite failed on
every one. `poll_test` also measures the two static stores now: one a word too short is written past, over
the global behind it, and passed every other check. `event_test` holds the length of the two 256-slot lists
that moved to the stack, on x86_64, where CI runs it. With either one 16 B shorter, the smallest cut that
changes the binary, it fails: the route faults, and a Tab forward steps back. ⚠ Two things no suite holds:
the zeroing of the polled message, which setu's own makes redundant, and the size of the four words a blit
keeps on the stack.

**CI's `No lone ! in src/` step is retired**, by its own rule: it guarded consumers below cyrius 6.7.3, and
crab and puka are both on 6.7.18. `src/` still has to compile there, so nothing newer can be used in it.

### Consumer proof

The released crab 0.11.4 and puka 0.7.3, each on its own pin (cyrius 6.7.18), built against this bundle
through a local `path` override: once with the dep tags they declare, once with this release's.

| consumer | as released | this bundle | and this release's dep tags | tests |
|---|---:|---:|---:|---|
| crab, Linux | 390,456 B | 390,584 B | 426,040 B | all pass, 251 + 2,536 checks and `render_test`'s 55 |
| crab, agnos | 663,408 B | 663,536 B | 699,000 B | built, not run |
| puka, Linux | 1,436,232 B | 1,453,000 B | 1,463,688 B | all 20 files pass |
| puka, agnos | 1,423,024 B | 1,439,784 B | 1,450,472 B | built, not run |

crab's 640x220 render dump is byte-identical in all three. puka's released build is on dhancha 0.11.1.

## [0.12.0] - 2026-11-08 — what crab's audit found in the toolkit

crab 0.11.2's P(-1) audit traced four of its findings into this repo: a permanent screenful for every
window size, 56 B for every input event, an append that walked the child list, and a label drawn at a
different size from the one it was measured at. All four are fixed here. It is a minor release because
two contracts change, and both are listed first.

### Changed — read these if you consume dhancha

**A polled event is valid until the next poll.** `dh_setu_poll_event` and `dh_setu_read_event` (and so
`dh_client_poll_event` and `dh_client_next_event`) now return one event, re-used. An event kept past
the next poll must go through the new `dh_event_copy`. crab uses each event at once, and puka calls
none of these. `dh_emit` and `dh_emit_drag` still allocate their own, because propagation can nest.

**A widget's text draws at 16 px, or at its box height in a box shorter than that.** Through 0.11.1
the scalable arm took the em from the box height, so a label's width was a side effect of layout. A
consumer that measured at 16 and laid out a 26 px row had every string drawn 1.6x wider than it had
just measured, and past the cut it had made to fit. `dh_text_em_for(h)` now decides, the run is centred
on that em, and the caret takes its advance and its rows from it. The bitmap arm's pixels do not move,
and a test pins that. `dh_draw_text` and `dh_draw_text_ink` still take `h` as the em, so a caller that
wants another size draws the run itself: a taller box is no longer a way to get larger text.

`DhSurface` is 56 bytes and `DH_WIDGET_SIZE` 328. Both new fields are appended, so no offset moved.

### Fixed

- **A size change re-uses the render target** (`_dh_surface_target`, `src/surface.cyr`). Any new extent
  used to abandon the target and allocate another, in a heap with no `free`. The buffer now stays when
  the frame fits and is re-pointed with `stride = w * 4`, so a shrunk frame is still packed. Growth
  doubles. The first frame is exact, so a window that never changes size pays what it always did.
  ⛔ `dh_surface_resize` accepts any positive pair, so `w * h` can wrap: the edges are bounded before
  the room is consulted, or 2^35 x 2^29 would read as an area of 0 and fit.
- **A polled event no longer allocates** after the first. Out of memory for that first one now drops
  the frame instead of writing through 0.
- **`dh_widget_add_child` no longer walks the list.** A tail pointer makes each append constant.

### Added

`dh_event_copy`, `dh_text_em_for`, `DH_TEXT_EM`.

### Measured

| | 0.11.1 | 0.12.0 |
|---|---:|---:|
| retained by a drag through 500 sizes, 400x300 to 900x700 | 683,850,400 B | **6,720,096 B** |
| one polled input event, after the first | 56 B | **0 B** |
| 50,000 appends to one parent | 2.29 s | **0.004 s** |
| crab, Liberation Sans: pixel columns of a name past its own cell | 69 | **0** |

Every fix was removed in turn and the suites went red, 29 mutants in all, including the wrap bounds, the
room recorded after an out-of-memory fallback, and the tail seed on a recycled arena. One further mutant
survives by being equivalent: seeding `DH_S_ROOM`, since `alloc` always returns zeroed memory. The seed
stays with its sibling fields.

### Consumer proof

Built against this tree through a local `path` override, each on its own pin (cyrius 6.7.18).

| consumer | Linux | agnos | tests |
|---|---:|---:|---|
| crab | 390,400 B | 663,336 B | both suites and `render_test` (55) pass; render dump byte-identical to 0.11.1 |
| puka | 1,436,264 B | 1,423,056 B | all pass |

Every crab QEMU harness ran on that exact agnos binary, with the same verdict on each as crab 0.11.2 on
dhancha 0.11.1: 10 pass, including `face` on the kernel's real font. `door` and `drop` arm 2 stay
UNMEASURED, as they were. ⚠ `resize` is PARTIAL as before: QEMU cannot back a larger extent, so it proves
the refusal path only. The reuse of a target through a real grow is proven on the host, not on the target.

## [0.11.1] - 2026-11-07 — cyrius 6.7.18, and every dep on its latest tag

The toolchain moves 6.7.9 → 6.7.18 and all five deps move to their latest tags, each of which is that
repo's cut for 6.7.18, so nothing here is pinned ahead of the toolchain. No file under `src/` or
`programs/` moved, `dist/dhancha.cyr` differs from 0.11.0's in its version stamp alone, and crab and
puka build to byte-identical binaries against it. Unlike the last two moves this one carries real
code underneath: rekha 1.1.2 is a full audit, so it was tested on real fonts, not only on the suites.

### Changed — each dep to its latest tag

| dep | from | to | what moved in the code this repo vendors |
|---|---|---:|---|
| sadish | 0.12.0 | **0.12.1** | `sadish_version`'s return, nothing else |
| rupa | 0.2.0 | **0.2.1** | nothing |
| setu | 0.9.0 | **0.9.1** | two agnos refusal messages write their newline |
| kashi | 1.2.0 | **1.3.0** | one clamp in `kashi_cp437_from_unicode`'s search, which only bounds a read |
| rekha | 1.1.0 | **1.1.2** | the audit: 702 code-diff lines, no public signature |

**37 lock entries, 5 commit-pinned** — sadish `8671900`, rupa `fc3d461`, rekha `5cdf0fc`, kashi
`8821447`, setu `959cd1e`. 27 of the 37 hashes change.

### rekha 1.1.2 — what reaches this repo

The audit fixes three out-of-bounds reads reachable from a font alone, and refuses inputs 1.1.1 took.
Its surface file is byte-identical, and rekha swept every refusal against this host's 2,155 faces.
Two changed answers meet dhancha's code, and both were read at the call site:

- **`rekha_units_per_em` is 0 for a `unitsPerEm` outside 16..16384.** `dh_draw_text_ink` already
  returns on 0, and every face the suites hand-build uses 1000.
- **`rekha_char_to_sdpath` is 0 for a refused glyph.** `src/surface.cyr` passes that to
  `sd_canvas_fill_union` unchecked, which looked like a new null dereference. It is not: `sd_fill_impl`
  guards a 0 path, so the glyph draws nothing and the pen still advances.

**Output does not move, measured two ways.** Every frame the suites draw, 0.11.0 on 6.7.9 against this
tree on 6.7.18: **969 frames across 12 suites, byte-identical**, and all 20 suites match on exit code,
stdout and stderr. ⚠ Those frames use hand-built TrueType faces, which reach little of what the audit
changed. So **320 real faces**, an even spread of this host's 2,155 (259 TTF, 61 OTF), were drawn
through both trees at four sizes, with a 40-character mixed run and three advances: all open, and all
are identical, with 274 distinct pixel hashes and none blank.

| consumer | cyrius | Linux | agnos | binary against 0.11.0 |
|---|---|---:|---:|---|
| crab | 6.6.6 | 524,312 B | 790,520 B | byte-identical |
| puka | 6.7.18 | 1,423,536 B | 1,410,368 B | byte-identical |

### Changed — toolchain `6.7.9` → `6.7.18`

| | smoke (`CYRIUS_DCE=1`) | `text_test` (no DCE) | RUN suites |
|---|---:|---:|---|
| 6.7.9, old pins (0.11.0) | 47,656 B | 698,976 B | 20 / 20 |
| 6.7.18, old pins | 43,584 B | 699,000 B | 20 / 20 |
| 6.7.18, latest pins (this release) | **43,728 B** | **715,528 B** | 20 / 20 |

No lint warning, no fmt drift, and no compiler warning in any build. Agnos DCE smoke 43,896 → 44,168 B.

The 6.7.10 – 6.7.18 migration notes are 591 KB and 1,554 bullets, most about shapes this repo has none
of (no struct, trait, closure, generic or typed pointer, as the 0.11.0 audit measured). They were read
by filter, not whole: every bullet naming one of the 30 stdlib names this repo calls, plus the tooling
ones. What the filter left that could reach untyped code, each checked:

- **`var x = fncall2(fp, ..)`** stays one word: the 6.7.13 rule is for a callee written `&f`.
- **The declaration-zone rules** (6.7.14, 6.7.15) need a global declared after an initialiser that
  writes it, or declared twice. Every top-level `var rc = main();` here is the program's last line.
- **New refusals** (a statement headed by `load8`, an enum with no separators, a top-level `return`)
  and **new lint rules** (a literal write length, `load*(&a + K)` past a local) report nothing here.

### Fixed — the roadmap called a cyrius design a defect

0.11.0's roadmap said cyrius keeping a moved tag's old `commit` row was *"the defect"*. It is deliberate:
fail-closed since 6.6.20 (CYRIUS-2026-0030), and from 6.7.12 every resolve prints a `note:` naming the
row and the remedy, which is to delete `cyrius.lock` and re-resolve. That is what the 0.10.5 and 0.11.0
locks did, so both are right; the diagnosis was not. The manifest now states the rule, and the item
leaves the roadmap, as does *The 6.7.18 pin move*, which this release is.

### Verified

The final tree was replayed through CI's whole build job in a fresh clone holding only the 6.7.18 slot,
with an empty deps cache, so all five tags resolved from GitHub; neither `cyrius.lock` nor `dist/` moved
under it. All 32 vendored stdlib files are byte-equal to the 6.7.18 snapshot, `dist/dhancha.deps` stays
absent, and `cyrius deps --locked` is clean with no note. The bundle's `--no-deps` closure holds for
`smoke` and six suites, all 8 non-test programs build for Linux and `--agnos` with no undefined name, the
lone `!` gate still fires on a planted one, and a plain `cyrius deps` over a stale `lib/` refreshes it.

## [0.11.0] - 2026-11-07 — onto cyrius's 6.7 line, and nothing moved

The toolchain moves 6.6.20 → 6.7.9, onto cyrius's language minor, where the language itself changes
meaning, and all five deps move to the tag their repos cut for it. That move is why this is a minor,
as it was for sadish 0.12.0, rekha 1.1.0, rupa 0.2.0, kashi 1.2.0 and setu 0.9.0. **dhancha's API, ABI
and output do not change.** No file under `src/` or `programs/` moved, `dist/dhancha.cyr` differs from
0.10.5's in its version stamp alone, and crab and puka build to byte-identical binaries against it.

### Changed — each dep to its 6.7.9 tag

As at 0.10.5 the selector is the pinned language version, not the latest tag: all five have since
moved to cyrius 6.7.18, so each pin is the one tag whose own `[package].cyrius` is `6.7.9`.

| dep | from | to | what moved in the code this repo vendors |
|---|---|---:|---|
| sadish | 0.11.3 | **0.12.0** | `sadish_version`'s return, nothing else |
| rekha | 1.0.0 | **1.1.0** | nothing |
| rupa | 0.1.9 | **0.2.0** | nothing |
| kashi | 1.1.1 | **1.2.0** | nothing; the floor stays 1.1.0 |
| setu | 0.8.14 | **0.9.0** | nothing |

- rekha 1.1.0 names sadish 0.12.0, so the two agree by tag again as well as by code. Under the old
  pins 6.7.9 says so itself: `note: sadish 0.11.2 (wanted by rekha) not used`. That line is gone.
- The lock is regenerated from no lock, for the reason 0.10.5 found, which still holds on 6.7.9:
  `cyrius deps` over an old lock keeps the old tags' `commit` lines, `cyrius deps --lock` keeps them,
  and `cyrius deps --locked` passes on the result. **37 entries, 5 commit-pinned** — sadish `1e0f344`,
  rupa `4511b15`, rekha `d00190a`, kashi `d3f7307`, setu `06742f1`. 22 of the 37 hashes change.

### Changed — toolchain `6.6.20` → `6.7.9`

Each row is a fresh clone with only that toolchain installed and an empty deps cache:

| | smoke (`CYRIUS_DCE=1`) | `text_test` (no DCE) | RUN suites |
|---|---:|---:|---|
| 6.6.20, old pins (0.10.5) | 47,640 B | 698,960 B | 20 / 20 |
| 6.7.9, old pins | 47,656 B | 698,976 B | 20 / 20 |
| 6.7.9, new pins (this release) | **47,656 B** | **698,976 B** | 20 / 20 |

No lint warning, no fmt drift, and no compiler warning in any build. Agnos DCE smoke 43,880 → 43,896 B.

⛔ **A build catches what 6.7 refuses. It cannot catch what 6.7 compiles with a different meaning**, so
the 6.7.0 – 6.7.9 migration notes were checked against the source, not only the build: all 46 files
under `src/` and `programs/`, with comments, strings and character literals stripped. Zero sites each:

- **6.7.3, a lone `!`.** The lexer dropped it before 6.7.3, so `if (!ok)` meant `if (ok)`.
- **6.7.9, unary `-` / `~` on a constant before a literal operator** (`-K + 10` was 15, is 5). Zero `~`,
  and zero unary `-` on a name. The two unary `-` in this repo are on numeric literals
  (`DH_BORDER_INHERIT`, `DH_BORDER_NONE`), which 6.7.9 leaves alone.
- **Reserved or contextual:** `trait`, `const`, `true`, `false`, `do`, `dyn`, `loop`.
- **6.7.8 / 6.7.9, typed pointers:** narrow `*p`, the pointer-step and `&q` rules. Zero `*T`.
- **`bool`, `struct`, `impl`, `self`, slices, `u128`, `f32`, sized typed arrays, `OP=`:** zero of each.
- **6.7.6, `fncall8`'s argument order:** this repo calls `fncall2`, and nothing past it.
- **`#bounds` lines**, a directive since 6.7.8: zero. **`exec` family, `callptr`:** zero.

What 6.7 newly refuses (an unmatched module-scope `}`, a `for` step on an undeclared name, forward-call
arity, a top-level pair bind) the build would report, and it reports nothing.

### Output does not move, and that is measured

The two draw entry points and the widget walk were hooked in scratch copies, so every frame the suites
draw was hashed and written out, then 0.10.5 on 6.6.20 was compared with this tree on 6.7.9:
**969 frames across the 12 suites that draw, byte-identical**, and all 20 suites match on exit code,
stdout and stderr. The only difference anywhere is two wall-clock microsecond lines in
`text_budget_test`. **Negative control:** drawing bitmap text one pixel to the right moves 8 suites.

crab and puka, each on its own toolchain, built against 0.10.5 and against this tree, with the vendored
`# Version:` line read to confirm which dhancha each got:

| consumer | cyrius | Linux | agnos | binary |
|---|---|---:|---:|---|
| crab | 6.6.6 | 524,312 B | 790,520 B | byte-identical |
| puka | 6.7.18 | 1,423,536 B | 1,410,368 B | byte-identical |

⚠ crab's declared kashi `tag = "1.0.10"` is still below the floor 0.10.5 set. It builds through its live
`path`, as it did at 0.10.5.

### Added — CI refuses a lone `!` in `src/`

This pin is not the only compiler that reads `src/`. Consumers compile `dist/dhancha.cyr` on their own
pins, and crab is on 6.6.6, so `src/` can use no 6.7 syntax yet. Most of it would fail loudly there, but
`!` does not, and nothing in this repo could see it, because 6.7.9 reads `!` correctly. Measured, one
source: exits **7** on 6.6.6 and 6.6.20, **3** on 6.7.9, no warning on any. The new step fails on one,
and fires on a planted `if (!x)`. Retire it once no consumer is below 6.7.3.

### Fixed — "`path` wins over `tag`" stopped being true

From cyrius 6.7.6 a default build always builds the tag and checks its commit pin, and a `path` beside
a `tag` is a dev override used only under `--local` or `CYRIUS_LOCAL=1`. The manifest said otherwise in
five places and the README in one. They now give the current rule, and keep the old one as history,
since it still holds for a consumer below 6.7.6. The `path` lines stay commented out in a commit.

### Verified

The final tree was replayed through CI's whole build job in a fresh clone holding only the 6.7.9 slot,
with an empty deps cache, so all five tags resolved from GitHub; neither `cyrius.lock` nor `dist/` moved
under it. All 32 vendored stdlib files are byte-equal to the 6.7.9 snapshot, and `dist/dhancha.deps`
stays absent. The bundle's `--no-deps` closure holds for `smoke` and six suites, and all 8 non-test
programs build for Linux and `--agnos` with no undefined name. CI's installer was run against a
throwaway home and installs a `cycc` byte-identical to that slot.

## [0.10.5] - 2026-11-06 — toolchain 6.6.20, every dep on the tag cut for it, and one CP437 map

The toolchain moves fourteen releases to the close of the 6.6.x line, and all five deps move to the
tag their repos cut for that toolchain. One thing dhancha does changed, on purpose: the bitmap arm's
Unicode map is now kashi's, not a copy of it here, which makes **kashi >= 1.1.0 a hard floor for
every consumer of this bundle**. Everything else a consumer sees is what the deps fixed underneath
it: a poll that reports a dead compositor on Linux, a present that cannot strand an ATTACH, and
88 KB back in every binary.

### Changed — each dep to its 6.6.20 tag

The selector is the pinned language version, not the latest tag. All five repos have since moved to
cyrius 6.7.18, so each pin is the newest tag whose own `[package].cyrius` is `6.6.20`. The later
lines are in the roadmap.

| dep | from | to | code lines changed in its bundle | reaches dhancha |
|---|---|---:|---:|---|
| sadish | 0.11.2 | **0.11.3** | 5: requires block, `sadish_version` | nothing |
| rekha | 0.9.0 | **1.0.0** | 0 | nothing; its sidecar is gone (rekha ADR 0010) |
| rupa | 0.1.7 | **0.1.9** | 1: requires block | nothing |
| kashi | 1.0.10 | **1.1.1** | glyph-buffer sizes, a Unicode map, two cells | −88,576 B; see below |
| setu | 0.8.9 | **0.8.14** | the client's read, present and buffer paths | see below |

- **kashi.** The three glyph buffers declared their byte counts as u64 slots and reserved 8× what
  they use, 88,576 B of zeros in the image of every binary linking the core. That is why smoke fell
  (below). No glyph, signature or accessor result changed. 1.1.0 also added
  `kashi_cp437_from_unicode` to the vendored core, which this release adopts (below).
- **setu**, what reaches dhancha, all checked against its call sites:
  - **0.8.11: `setu_client_poll_input` reports a dead peer on Linux.** EOF and read errors read as
    "nothing pending" until then, so a client whose compositor died without `SETU_CLOSE` polled
    forever, and crab's *connection closed* exit, reached through `dh_client_poll_event`, could not
    fire. It now can. This is the one change that broke a test here (below).
  - **0.8.11: the inline-pixel fallback is gone.** `setu_client_present` fills the shared buffer
    before it sends anything, so a failed present leaves the wire untouched. `-43` is retired for
    `-45` (no buffer) and `-46` (write failed). No caller here matched `-43`.
  - **0.8.11:** a resize makes the new buffer before freeing the one the compositor reads.
  - **0.8.12:** every socket is close-on-exec; deadline reads exist (`setu_read_msg_ms`). The Linux
    default stays unbounded, and setu says why: `dh_client_next_event` relies on it.
  - **0.8.13:** the per-message allocations are gone, `setu_client_present` at a held buffer going
    416 B → 0, and the client no longer follows a symlink planted at its next buffer name.
- ⚠ **rekha 1.0.0 still names sadish 0.11.2 in its own manifest.** The rule here has been that the
  two move together, and it holds in substance: 0.11.3's bundle is 0.11.2's code but for
  `sadish_version` and the requires block, so rekha sits on the same sadish in every line it calls.
- The lock is regenerated from no lock at all. `cyrius deps` over the old one keeps the old tags'
  `commit` lines beside the new ones (10, not 5), which still resolves but pins nothing true:
  **37 entries, 5 commit-pinned** — sadish `f851906`, rupa `4cf24e2`, rekha `426d6fd`, kashi
  `435c3be`, setu `710ccc4`. `lib/poison.cyr` joins (6.6.18's seam) and `lib/net.cyr` leaves (setu's
  sidecar stopped naming it); 32 of the 36 carried files change hash.

### Changed — toolchain `6.6.6` → `6.6.20`

The toolchain and the deps were isolated from each other, each row a fresh clone with only that
toolchain installed and an empty deps cache:

| | smoke (`CYRIUS_DCE=1`) | `text_test` (no DCE) | RUN suites |
|---|---:|---:|---|
| 6.6.6, old pins (0.10.4) | 134,160 B | 760,904 B | 20 / 20 |
| 6.6.20, old pins | 135,560 B | 799,168 B | 20 / 20 |
| 6.6.20, new pins | 48,672 B | 699,992 B | 20 / 20 |
| 6.6.20, new pins, kashi's map (this release) | **47,640 B** | **698,960** B | 20 / 20 |

So the toolchain alone costs +1,400 B on the DCE smoke and +38,264 B without DCE, and passes every
suite with no source change, no lint warning and no fmt drift. The drop is the deps, kashi's fix
above all. The 6.6.7 – 6.6.20 notes were read for shapes that reach this repo, and each was checked:

- **6.6.20 binds a call to a redefined fn's LAST definition**, where it bound the first. That could
  move behaviour silently, so it was checked first: 0 of 1,455 fn names in the compile closure are
  defined twice, in or across files.
- **Reserved at 6.6.20:** `sizeof`, `mulh64`, `fncall0`..`fncall8`: 0 declarations here. **6.6.16**
  (`struct` arguments copy): 0 `struct` declarations. **6.6.13** (`f64_le` / `f64_ge` / `f64_trunc`):
  0 uses.
- **6.6.18: a sidecar is what the compile-verify proves, nothing more.** See the next section.

### Changed — the CP437 map is kashi's (`dh_text_cp437`)

0.10.4 carried its own 128-slot table, and kashi 1.1.0 then put the same map into the core this repo
vendors. The table and its init are gone, and `dh_text_cp437` is a thin seam over
`kashi_cp437_from_unicode`: one implementation per concern, a binary search where this was a linear
scan, and −1,032 B on the DCE smoke.

- **Three scalars draw differently, and only three.** The removed table against the new function,
  over every scalar: U+2026 `…` is now extension cell 0x100, U+FFFD is 0x101, and U+2302 `⌂` is cell
  0x7F. All three drew '?'. The other 1,114,109 scalars answer exactly as they did, all 128 high
  cells included.
- **A scalar with no cell still draws '?'.** kashi suggests its U+FFFD glyph as that fallback. That
  would change how every unmapped character looks, so it is not part of this.
- **It is a seam, not an alias, for two reasons, both pinned.** kashi answers 0 for the C0 controls
  and DEL, where this name has answered them with themselves since 0.10.4. And kashi's high half
  answers 0 until `kashi_font_init` has built its table, where the old table built itself, so a
  caller asking before the first draw would quietly have got 0.
- ⛔ **kashi >= 1.1.0 is a hard floor for every consumer, and crab's declared tag is below it.**
  crab builds today only because its `path = "../kashi"` is live; `tag = "1.0.10"` must move when it
  takes this release. Below the floor the build is refused, not a binary that faults: the name has
  one call site, so the first-call-site rule in `[deps.sadish]` cannot misjudge it. puka pins 1.3.0.

| consumer (Linux / agnos) | before the map | with it |
|---|---:|---:|
| crab, `path` kashi, on 6.6.6 | 525,352 / 791,560 B | 524,312 / 790,520 B |
| crab, tag 1.1.1 | | 524,312 / 790,520 B |
| crab, tag 1.0.10 | | **refused**: `1 reachable undefined function(s)`, both targets |
| puka, tag 1.3.0, on 6.7.18 | 1,428,672 / 1,411,408 B | 1,423,536 / 1,410,368 B |

`text_utf8_test`'s group B no longer has a table to round-trip against, so it sweeps every scalar
and requires each high cell to be reached exactly once; which scalar goes where is kashi's to pin.
It now asks for a cell before anything has drawn, pins the controls, and draws all three new scalars
by pixel identity against kashi's cells, with ink checks and one cell of width. **Negative controls,
each red:** no self-init, no ASCII line, extension cells dropped, U+2302 dropped.

### Removed — `dist/dhancha.deps` and `scripts/sync-deps-sidecar.sh`

`cyrius distlib` now deletes the sidecar: *"no stdlib leaves remain"*, because the bundle needs nothing
its five named deps do not already bring in their requires blocks. The script existed to overwrite a
`kashi_font_data` line distlib no longer writes, and the old CI step would have fought distlib on
every run, so both go, as setu's did at 0.8.11. CI now gates `dist/` with `cyrius distlib --check`,
which measured red on a stale bundle and on the old bad sidecar put back.

⚠ **A consumer could have felt this, because 13 stdlib leaves used to reach it through this file, so
it was tested on the real consumers.** The bundle's closure: `smoke` and six suites
(`poll`, `draw`, `text`, `text_utf8`, `textinput`, `key`) were rebuilt against `dist/dhancha.cyr` and
the five named deps' bundles under `--no-deps`, and all link and pass. crab and puka, each on its own
toolchain (6.6.6, 6.7.18), built control vs no sidecar in scratch copies, with the vendored
`# Version:` line read to confirm which dhancha each got:

| consumer | with the sidecar (0.10.4) | without it | `lib/` delta |
|---|---:|---:|---|
| crab, Linux / agnos | 525,352 / 791,560 B | 525,352 / 791,560 B | 0 files |
| puka, Linux / agnos | 1,428,672 / 1,411,408 B | 1,428,672 / 1,411,408 B | 0 files |

### Fixed — `poll_test`'s "idle" was an accident

Its clients held fd -1, and "nothing pending" held only because setu read `-EBADF` as idle, so
setu 0.8.11's fix turned 3 checks red, as setu's own changelog predicted. Expecting -6 there would
have kept the suite green and tested nothing. ⛔ And the 3 were the lesser problem: the idle-allocation
gate ("200 idle polls, zero bytes") never read the poll's answer, so it would have stayed GREEN while
measuring the error path. Every client now shares a real `SOCK_SEQPACKET` pair whose peer stays open
and silent, which is what idle is, and the gate asserts the polls were idle.

New group, *a compositor that goes away is reported*, over a real pair: live and silent is 0; a frame
in flight still arrives, then a non-input frame is consumed, then -6; -6 is final; the blocking read
sees it too; a reset and a bad fd read the same.

**Negative controls, each red:** against setu 0.8.9, 4 checks fail; with `dh_setu_poll_event`
swallowing the -6, 4; with the fixture back on fd -1, 5.

### Fixed — comments the new pins made false

- **`dh_client_poll_event` said to loop "until it returns 0".** -6 is final, so that loop now spins
  forever on a dead connection, on Linux too. It says WHILE > 0, and why. No caller here loops that
  way; a consumer who copied the old wording should check.
- **`dh_client_present` listed `-43`** and described pixels sent after ATTACH. It lists `-45` / `-46`.
- **`dh_client_next_event` said it blocks until a frame arrives.** On agnos, 8 s of silence is -6.
  That predates this release and the behaviour is unchanged; the header now says so, and the fix is
  pinned in the roadmap because waiting and surfacing a timeout are different designs.

### Removed — `include "lib/net.cyr"` and `"lib/result.cyr"` from `src/lib.cyr`

They served the TCP transport setu retired at 0.8.4, and nothing here calls `net`. Once setu's sidecar
stopped vendoring it, the include resolved only through the toolchain's snapshot. `result` still
arrives through `io`. Every non-test program was built for Linux and `--agnos` with no undefined name.

### Added — `[coverage] programs`

The roadmap's 6.6.17 note, taken: `cyrius coverage` went from 0/272 to **189/272 fns, 15/17 files**.
⚠ References, not execution. The note leaves the roadmap with this.

### Verified

The final tree was replayed through CI's whole build job in a fresh clone holding only the 6.6.20
slot, with an empty deps cache, so all five tags resolved from GitHub with no `path` line live; neither
`cyrius.lock` nor `dist/` moved under it. All 32 vendored stdlib files are byte-equal to the 6.6.20 snapshot. CI's
installer was run against a throwaway home and installs a `cycc` byte-identical to that slot.
`dist/dhancha.cyr` 249,318 → 247,763 B (4,855 → 4,811 lines); apart from comments, the only code lines
that moved are the map's. Agnos DCE smoke 43,880 B.

## [0.10.4] - 2026-09-21 — the draw reads characters, not bytes; and nothing is blocked on a sibling

The roadmap's top pinned item, taken: every walk over a label's text decodes UTF-8 and draws one
glyph per CHARACTER, in both arms and the caret. And a correction to the roadmap 0.10.3 opened: it
listed two items as *blocked on a sibling*, and a check before filing them found neither is.

### Fixed — one glyph per character (`dh_text_decode`, `dh_text_cp437`)

Through 0.10.3 every walk took `load8` as the codepoint: the bitmap arm drew one kashi cell per
BYTE, the scalable arm one glyph per BYTE, and the caret under a face summed advances per BYTE —
while `TEXTINPUT` stepped, deleted and counted whole UTF-8 characters (`dh_text__next`,
`dh_text_char_index`). "Ä" (C3 84) was two cells under kashi ('├' then 'ä') and two `.notdef`s under
a face; a file named "Über.txt" in a file manager drew as "Ãœber.txt"; and the bitmap caret, which
was already per character, sat one cell short of the draw after every non-ASCII character. crab's
help text carries "—" and "⚠" today, and its file names come from the filesystem.

- **`dh_text_decode(s, at, cpp)`** (`src/textinput.cyr`, beside the encoder it inverts) — stores the
  scalar at an 8-byte slot, returns the bytes consumed (>= 1), reads nothing past the terminator.
  ⚠ Invalid input is decoded the way the editor already treats it, so the draw, the caret and
  `dh_text_char_index` agree byte for byte on every string: a stray continuation byte (0x80..0xBF
  where a character should start) belongs to no character — `-1`, one byte, and a draw advances
  nothing for it; an invalid lead (0xC0/0xC1, 0xF5..0xFF, missing continuations, overlong,
  surrogate, > U+10FFFF) is one character, its RAW byte, one byte consumed — a caller tells a raw
  0xC4 from a decoded U+00C4 by the length it got back.
- **`dh_text_cp437(cp)`** (`src/surface.cyr`) — the CP437 cell for a scalar, or 0. kashi's built-in
  face is a BYTE font (its Unicode tables exist only for runtime PSF fonts in the library face this
  repo does not vendor), so the bitmap arm needs the map: ASCII is itself; the upper half is the
  Unicode Consortium's CP437.TXT — Latin-1 accents, box drawing, the Greek and maths cells — as 128
  eight-byte slots built once (nothing allocated) and searched linearly, a cost only a label's
  non-ASCII characters pay; a scalar the page has no cell for draws **'?'**, one cell, so the
  caret's character count still lands. ⚠ `var _dh_cp437_uni[128]`, not `[1024]`: a module-global
  `[N]` is N EIGHT-BYTE slots (setu's *N\*u64 footgun*), MEASURED — the `CYRIUS_DCE=1` smoke binary
  is 141,328 B at `[1024]` and 134,160 B at `[128]`, 8 B a slot exactly, with a probe writing all 128
  slots and reading its neighbouring globals back intact.
- **`dh_draw_text_ink`** — the bitmap arm decodes and maps (an invalid lead is drawn as the raw cell
  it always was; a stray continuation byte draws and advances nothing); the scalable arm's advance
  pre-pass and glyph loop decode, and rekha's cmap takes the scalar (a face without the character
  answers `.notdef`, as it answered every high byte before); the caret in `dh_draw_widget_ink` sums
  advances over the CHARACTERS in the first `cbytes` bytes. ⚠ **Raw CP437 is not an input to this
  path any more.** Its bytes 0xC0..0xFF survive only because they happen not to spell a sequence;
  0x80..0xBF are continuation bytes and draw nothing. Spell the cell in UTF-8 — that is what the map
  is for. No consumer passes raw CP437 (swept crab and puka: none).

**MEASURED** (`programs/text_utf8_test.cyr`, new, **126 checks**; a face whose cmap maps U+00C4 to
A's glyph and advance, so the scalable arm is checked by pixel identity): "ÄB" draws exactly as "AB"
under the face (0.10.3: two empty `.notdef`s, then B 2 px early) and exactly as the cells 0x8E 'B'
painted straight from kashi (0.10.3: B in cell 2); twelve Ä's then B draw as "AAAAAAAAAAAAB" — the
case that proves the advance PRE-PASS decodes too, because a byte-wise extent there is 24 px short
and cuts B off the canvas, where one Ä is 2 px short and the em of slack hides it; "ΔB" is "?B"
under kashi and " B" under the face (`.notdef`'s 5 px is a space's); a stray 0x84 between A and B
is invisible in both arms; raw box-drawing bytes draw cell for cell and equal their UTF-8 spelling;
the caret after Ä sits where the caret after A sits — column 44 under the face, 42 under kashi;
twenty frames of UTF-8 text under a warm arena cost the global heap 0 B in both arms. The decoder is
pinned at every length boundary (U+0080, U+07FF, U+0800, U+FFFF, U+10FFFF) and refusal (overlong at
each length, a surrogate, U+110000, 0xF5, 0xFF, a lead cut off by the terminator, a 3-byte lead with
one continuation). `text_arena_test` G moves with it: the caret after 'AB' + C3 84 is at column 69,
not 74 — one `.notdef` for the one character, 93 → 95 checks. **Ten mutations, each proven to fail**:
the bitmap arm back to bytes (13 checks), the glyph loop back to bytes (6), the pre-pass back to
bytes (1 — the twelve-Ä case, added when the first nine did not catch it), the caret back to bytes
(2 here, 2 in `text_arena_test`), overlong accepted (4), surrogates accepted (2), a stray
continuation drawn as a raw cell (6), two table cells swapped (3), '?' replaced by a blank (1), a
stray byte still advancing (1). ⚠ The suite's first cut used raw 0x8E as the oracle for the Ä cell
and read 0 == 0 pixels of nothing — 0x8E alone IS a stray continuation byte; the oracle is now the
cell painted directly from kashi, and that corner is pinned.

### Fixed — the roadmap, README and manifest: nothing is blocked on a sibling

- **"A proportional face on the target — agnos-owned."** Filed by crab on 2026-09-13 and **resolved
  by agnos 1.57.2 the same day**: a kernel-owned `/fonts/default.ttf` (Liberation Sans Regular 2.1.5
  via rekha 0.3.8, FNV-1a-verified at boot), archived at
  `agnos/docs/development/issues/archived/2026-09-13-no-proportional-face-on-the-target.md`, with
  crab's mirror closed the same way. dhancha's 0.10.0 filing named it in *Related* at its unarchived
  path and 0.10.3's roadmap copied the path without looking.
- **"GPU present — needs setu to carry a buffer handle."** setu has carried it since its shared-
  buffer bite: `setu_buf_create` asks **`shm_create_gpu#86`** — a GPU-visible kernel slot — before
  falling back to system-RAM `#71` (`setu/src/buf.cyr`, *"GPU-VISIBLE FIRST, and this is THE line
  that gates hardware compositing for the whole desktop"*), `setu_client_present` uses it
  (`setu_attach_buf`), and aethersafha composites that slot on the GPU (`gpu_shader_op#92` op 0x01
  with the `#87` blit as fallback; proven on archaemenid at its 0.11.1). aethersafha has also
  **ruled mabda out** for compositing. So the hardware half of the present path is the buffer's and
  the compositor's, and dhancha's CPU draw is the design, not a first cut. The roadmap moves the
  item to *Out of scope — committed* (*Drawing on the GPU*), the README's two "a GPU upload waits on
  setu" sentences say what the path is, and `cyrius.cyml`'s `[package] description` no longer
  claims dhancha *"draws via … mabda"* and *"emits Wayland client surfaces"*.
- The roadmap's *Blocked on a sibling* section is gone, its *GPU present* reopen trigger with it,
  and its top pinned item — *the draw reads bytes, not scalars* — leaves, closed by this release;
  what remains under kashi is the code page's own limit (*Only what CP437 has*), pinned with the
  reopen trigger that names it.

`dist/dhancha.cyr` 239,592 → 249,318 B (4,697 → 4,855 lines); `dist/dhancha.deps` unchanged;
`cyrius.lock` unchanged (`37 deps locked, 5 commit-pinned`). The `CYRIUS_DCE=1` smoke binary
133,120 → **134,160 B** (+1,040: the 128-slot table and its flag — `smoke` never draws text) and the
plain one 751,616 → 756,752 B. All **20** `programs/*_test.cyr` pass; `lint` 0 warnings,
`fmt --check` clean, `vet` clean, `distlib` in sync, sidecar in sync — in a scratch checkout with no
sibling repos.

## [0.10.3] - 2026-09-21 — the lock pins commits, the count is exact, and the roadmap has a file

Two repairs the last two releases noted and left, the README cut down to what the toolkit IS, and a
roadmap that lives where the stack keeps one. Both repairs are filed and archived in one move —
`docs/development/issues/archived/2026-09-21-*` — since this is the release that closes them.

### Changed — every `[deps.*]` resolves from its tag; `cyrius.lock` pins the commit

(`issues/archived/2026-09-21-live-path-overrides-keep-commit-pins-out-of-the-lock.md`.) All five
`path = "../sibling"` lines are **dormant** — commented out, one note each, the rule and its history
in the `[deps]` header. `cyrius deps` prefers `path` to `tag` and a `path` dep pins no commit, so
while any was live the lock could not carry that dep's `commit` line and a green build proved
nothing about the tag — the ⛔ each block carried, and the step 0.10.1 did by hand. Now:
`cyrius.lock: 37 deps locked, 5 commit-pinned` — sadish `d9f41f3`, rupa `aa1a2d7`, rekha `47aabba`,
kashi `f8f9c97`, setu `cc4161f` — regenerated from a clean `lib/`, which is the state CI builds from
(`rm -rf lib && cyrius deps`); the 115–116-entry full-snapshot lock of 0.10.0–0.10.2 was the dev
box's `lib sync --full` hygiene, and CI never had it. MEASURED both ways: uncomment `../sadish` and
the lock reads `4 commit-pinned`; comment it back and `5`. Uncommenting one is the documented move
for cross-repo work on a sibling that is not yet pushed, and it goes back before the commit. No
byte of `src/` or of any vendored bundle moved (0.10.1 verified the tag resolve byte-identical to
every sibling checkout).

### Fixed — `dh_text_degraded_runs` counts the run in which an operation crossed, once

(`issues/archived/2026-09-21-degraded-run-count-inflates-under-a-consumer-scope.md`.) 0.10.2 counted
a run if sadish's degraded flag read 1 after its scope closed — right when dhancha's scope is the
outermost (every run its own operation), inflated under a consumer's enclosing
`sd_flatten_op_begin` / `_end`, whose flag is sticky until it closes: every run after the one that
spent the consumer's budget counted too, and 0.10.2 said so. `dh_draw_text_ink` now reads the depth
`sd_flatten_op_begin` returns; at depth > 1 it reads the standing verdict at entry and counts only a
0 → 1 transition across its own loop. At depth 1 the begin cleared the flag, so nothing changes
there. MEASURED (`text_budget_test` E, 108 → **115** checks): inside one consumer scope `b6`, `"A"`,
`b6` counts **1** (was 3); `"A"`, `b6`, `"A"` counts **1**, at the second run; outside any scope
`b6`, `"A"`, `b6` counts **2**. Three new mutations: 0.10.2's count (never reading the standing
verdict) fails E; never counting when nested fails E; a second begin fails the depth checks. A
fourth — reading the verdict at depth 1 too — passes, and should: a depth-0 begin has just cleared
it. No consumer wraps a frame today (swept crab, puka, agnos, aethersafha for the call: 0 hits
outside vendored sadish), so only the figure was ever wrong, never the zero / non-zero answer.

### Changed — the README is what the toolkit is; the roadmap is `docs/development/roadmap.md`

- **README.md** — the release-by-release *Scope* ledger (0.1.0 → 0.10.2, ~100 lines that restated
  the changelog) and its *v0.6+ — next* item are gone; so is the *Place in the stack* block that
  still called sadish / rekha / mabda *"deferred cross-deps"* and told the reader to *"add
  `[deps.sadish] path = …` as the draw/present code lands (v0.2)"* — eight releases after it did.
  What is left: what dhancha owns, brought current (nine widget kinds, the draw, the client
  connection), a *Where things are* section pointing at the changelog, the roadmap, the direction
  doc, the issues and the gates, the stack diagram with setu and the four draw deps in it, consumers,
  dependencies (with the dormant-`path` rule in two sentences), quick start. 113 lines, was 207.
- **`docs/development/roadmap.md`** (new) — forward-facing work only, in the shape rekha's and
  kashi's keep: *Scheduled* (the compositor-connected `dh_run` over the transport fd, which
  `src/event.cyr:17-20` and `:790-792` have called *"a later bite"* since 0.3.0 — both halves it
  needs exist in `dh_client.cyr` and it ships when a retained-mode consumer asks; TREE and a miller
  browser, designed with caller-owned state per the archived 2026-08-31 filing), *Pinned* (the draw
  reads bytes not scalars — `load8` is the codepoint at `src/surface.cyr:476` while `TEXTINPUT` is
  UTF-8 throughout; no kerning, though rekha publishes `rekha_kern_pair_px`; the w*8 accrow; the
  silent fixed-arena spill; the one-budget-per-label edge), *Blocked on a sibling* (GPU present on
  setu carrying a buffer handle; a face on the target, agnos-owned), *Out of scope — committed*
  (Wayland; the paradigm; shaping; naming a colour), what would reopen each, and where to look.
  Every item carries a `path:line` or a grep, checked against the tree at this release.
- **`docs/development/issues/`** — the two closed filings (2026-08-31, addressed 0.9.24; 2026-09-13,
  addressed 0.10.0) moved to `issues/archived/`, the stack's convention; the retained-tree filing's
  standing ask (*"is why this file stays here"*) now lives in the roadmap instead.
  `programs/text_arena_test.cyr`'s header follows the moved path.

`dist/dhancha.cyr` 238,663 → 239,592 B (4,684 → 4,697 lines); `dist/dhancha.deps` unchanged. The
`CYRIUS_DCE=1` smoke binary **133,120 B** and the plain one 751,616 B, both the same size as at
0.10.2 (the change is inside a function `smoke` never reaches under DCE, and is three loads and a
branch in one that `text_budget_test` does). All **19** `programs/*_test.cyr` pass; `lint` 0 warnings, `fmt --check`
clean, `vet` clean, `distlib` in sync, sidecar in sync — run in a scratch checkout with no sibling
repos, which is now also the shape of the committed manifest.

## [0.10.2] - 2026-09-21 — a label is one flatten operation, and a degraded run is counted

The follow-up 0.10.1 named: sadish 0.7.0's *"rekha and dhancha should wrap a glyph draw"* in
`sd_flatten_op_begin` / `_end`, taken now that the pins are there — and taken at the unit that is
still open, because sadish closed the other one itself.

### ⭐ What sadish already does, and what it cannot

sadish bounds the tessellation of a curve-dense outline with a budget in **points emitted per
OPERATION** (`SD_FLATTEN_BUDGET_DEFAULT` = 65,536, sadish 0.7.1): past it each remaining curve is cut
to its CHORD — no subdivision, no temporaries — and `sd_flatten_degraded()` says so. The 0.7.0 advice
was written when every curve VERB was its own operation, so the budget bounded nothing a font could
not exceed by adding curves; 0.7.2 made **the fill** the operation (`sd_fill_impl` opens one, lazily,
at the first curve it flattens), so a lone glyph fill has been bounded since without any help from
here. What a fill cannot know is where the label ends. Through 0.10.1 `dh_draw_text_ink` called
`sd_canvas_fill_union` once per glyph, each its own operation, so a label of N glyphs was N budgets —
and rekha admits **4,096 points** to a simple glyph (`REKHA_COMPOSITE_MAXP`), enough for one glyph to
spend a whole budget on its own (2,048 quads at the 256-point depth cap is eight of them). A hostile
face is a real input: it is the case rekha filed against sadish's flatten in the first place —
untrusted outlines, filled every frame — and the consumer that fills them is this function.

### Changed — `dh_draw_text_ink` opens one operation around its glyph loop

`sd_flatten_op_begin()` before the loop, `sd_flatten_op_end()` after, nothing else moved. A nested
begin joins the operation already open (sadish's own contract for the call), so every glyph's fill
now draws from the LABEL's budget and the verdict after `_end` is the label's. Neither call
allocates: the arena headline stands (twenty frames of a 60-glyph curved label under a growable
arena, global heap **0 B**, pinned in the new suite's group F and unchanged in `text_arena_test`).

**MEASURED** (`programs/text_budget_test.cyr`, a face built in memory: a curved 4-quad glyph, a
straight-lined one, and a 250-quad spike glyph whose control points sit 600 px off their chords at
h = 20 — sadish's own hostile path as a glyph, 64 points a quad, **16,000 points a glyph**):

| | per-fill operations (0.10.1) | one operation per label (0.10.2) |
|---|---|---|
| points one hostile glyph spends | 16,000, of its own 65,536 | 16,000, of the label's 65,536 |
| a label of hostile glyphs is cut at glyph… | never | the **fifth** (four whole, the fifth at 1,536 points in) |
| ink of 6 hostile glyphs, then 60, at the default | 6 spikes, then 60 | **5 spikes, then 5** — everything past the cut is a chord along the baseline |
| 60 hostile glyphs, wall clock | 1,045 ms (measured unbounded: sixty budgets' worth) | **75 ms** |

The picture stops growing with the glyph count, which is the bound: the work a label can cost is
now the budget, not the budget times its length.

⚠ **The trade, measured rather than assumed.** A LEGITIMATE label that would emit more than the
budget in one operation degrades too, where before each glyph had its own. The suite's curved glyph
emits **16 points** at h = 20 (sadish's synthetic ASCII glyph: 60 at a ~13 px em, 960 at ~2,048 px),
so the suite's widest legitimate run — 60 glyphs — is **959 points, 1.5 %** of the budget; the same label at
h = 200 is 3,839 (5.9 %). sadish's own figures put the default's cut at ~1,889 glyphs in ONE label at a
32 px em, ~649 at 208 px, ~236 at 2,048 px. A consumer that really draws a single label longer than
that raises `sd_flatten_budget_set` (0 = unbounded, 0.7.0's behaviour) — or scopes a whole frame
itself, which nests this scope inside its own and makes the frame the unit.

### Added — `dh_text_degraded_runs()`

How many scalable runs (one `dh_draw_text_ink` with `font != 0`, one label) have had a glyph curve
cut to its chord by the budget, since the process began. **Monotonic**: sample it before and after
the span you care about and delta it, the way this repo's gates delta `alloc_used()`; a delta of 0
means every glyph in that span was tessellated whole. A run that degrades is still drawn (the cut
curves are straight lines — coarser, not blank); the count is the witness, which sadish's own
`sd_flatten_degraded()` cannot be for a consumer of this toolkit: it answers for the LAST operation,
and before this release the last operation was whichever glyph fill ran last, not the label.
⚠ **The scope is what makes the verdict mean anything here.** sadish leaves the flag standing when a
fill of a path with no curve verb opens no operation — so without a scope, a straight-lined glyph
drawn after a degraded label still read as degraded (group D pins the fix: a degraded run, then the
triangle, reads 0). ⚠ Under a consumer's own enclosing `sd_flatten_op_begin` / `_end`, dhancha's scope
is nested and the flag is the operation's, sticky until it closes, so every run drawn after the one
that degraded counts too — MEASURED and pinned in group E: the same two runs count **2** inside a
consumer scope and **1** outside. The delta is 0 exactly when nothing degraded either way, which is
what a gate asks; the exact count is per run only when dhancha's scope is the outermost. The bitmap
path (`font == 0`) flattens nothing and never counts.

### Testing — `programs/text_budget_test.cyr` (new, 108 checks)

Every instrument is public: `sd_flatten_budget_set` (returns the previous budget, so it can be
scoped), the pixels, and the new counter. `thr(text)` is the smallest budget at which a draw does not
degrade, found by bisection — sadish cuts a curve when the points already emitted reach the budget at
that curve's ENTRY, so `thr` is a deterministic function of the run (integer origins and advances:
every 'A' is flattened to the same points) and **additive in the glyph count exactly when the glyphs
share one operation**: thr(60 × 'A') = thr('A') + 59 × (thr('AA') − thr('A')) = 15 + 59 × 16 = 959,
checked exactly; under per-fill operations thr(n) == thr(1) and the per-glyph figure reads 0. That is
the proof the scope spans the run (group B). Group C is the hostile face: one glyph within the default
(thr 15,999 — per-fill scoping would never have degraded it), the cut at the fifth glyph as predicted
from 16,000 a glyph, six glyphs painting six spikes unbounded and five at the default, sixty painting
the same five, the wall clock said and not checked. D: the verdict does not leak (a degraded run,
then 'C', 'CCC', 'A', the empty string — 0, 0, 0, 0). E: a consumer's enclosing scope — the
over-count, two legitimate runs sharing one budget, and the budget set to exactly thr('AA') letting
two 'A' runs through while one point short cuts the second. F: twenty frames under a growable arena
cost the global heap 0 B, a degrading run included. G: the bitmap path never counts, the operation
depth is 0 after every draw (`sd_flatten_op_begin()` returns 1, then closed), the budget is as it was.
Five mutations of `surface.cyr`, each proven to fail it: no scope at all (17 checks across B, C, D,
E and F — 0.10.1's behaviour, cleanly: the first cut of the suite divided by the per-glyph figure,
which is 0 there, and died of SIGFPE at check 39); the scope kept but the run never counted (every delta); begin without end (the
depth check and everything after); the verdict inverted; end without begin. A sixth — a scope per
GLYPH nested inside the run's — passes, as it should: a nested begin joins the open operation and
changes nothing. ⚠ The first cut of the hostile glyph traced each spike forward and back along the
SAME curve — winding +1 then −1, zero area, nothing painted — and the ink checks read 0 = 0; a
straight segment back along the baseline is what gives the spike its area, and the suite's header
says so.

`dist/dhancha.cyr` 233,891 → 238,663 B (4,629 → 4,684 lines); `dist/dhancha.deps` unchanged. The
`CYRIUS_DCE=1` smoke binary 133,112 → **133,120 B** (+8, the counter — `smoke` never renders text,
so the scope is eliminated there) and the plain one 747,512 → 751,616 B. All **19** `programs/*_test.cyr`
pass; `lint` 0 warnings, `fmt --check` clean, `vet` clean, `distlib` in sync, sidecar in sync. ⚠ The
0.10.0 note in `surface.cyr` that *"shrinking it further is a sadish/rekha question (a path sized to
the outline…)"* now carries its answer: rekha 0.9.0's `sd_path_new_cap` and sadish's inline points,
taken at 0.10.1 — 10,312 B per label, 122,328 B per frame.

## [0.10.1] - 2026-09-21 — toolchain 6.6.6, sadish 0.11.2, rekha 0.9.0

A pin-only release: no source change under `src/`. The toolchain moves two patch releases and the
three draw-path deps that had moved since 0.10.0 are taken to their latest tags. What changed
downstream of dhancha is the COST of a scalable-text frame, not its pixels — and two checks that had
baked the 0.5.5-era cost in were rewritten to assert the relation they stood for.

### Changed — dependencies

- **sadish `0.5.5` → `0.11.2`** (six releases: styled strokes, gradient and pattern paint, exact
  coverage, inline `SdPath` / `SdPolyline` points, a per-operation flatten budget, an API reference,
  and 0.11.1's audit — four crashes, a heap overflow and a hang). Nothing dhancha calls changed
  shape: the **18** `sd_*` names it calls resolve at the same arity (checked call site by call
  site, comment lines excluded), and the `SdSurface` record `dh_surface_wrap` hand-builds is still
  `w`/`h`/`pixels`/`stride` at 0/8/16/24, 32 B. dhancha never reads `SdPath` internals, so the
  inline-point port rekha had to make (sadish 0.9.0's note: *"rekha must port, dhancha need not"*)
  is not ours. ⛔ The 0.5.5 floor still stands beneath the pin (`sd_alloc_set`, `sd_alloc_get`,
  `sd_canvas_blit_at`).
- **rekha `0.3.10` → `0.9.0`.** The five `rekha_*` names dhancha calls (`font_open`,
  `char_to_glyph`, `char_to_sdpath`, `char_advance_px`, `units_per_em`) keep their arity. ⚠ rekha
  0.9.0 pins sadish **0.11.2 exactly** and its `dist/` is cut against it, so the two vendored bundles
  are on ONE sadish — move them together, as this release does. `path = "../rekha"` stays (the
  0.10.0 note said it was there because the 0.3.10 tag was not yet pushed; it has been, and the line
  stays for cross-repo work as every other dep's does).
- **kashi `1.0.8` → `1.0.10`** — no public-API change, and `src/font_data.cyr` (the vendored
  freestanding core, `lib/kashi_font_data.cyr`) is byte-identical to 1.0.8's: the lock hash did not
  move. **rupa `0.1.7`** and **setu `0.8.9`** were already the latest tags.
- ⛔ **Verified with every `path` line disabled**, as the manifest demands before a release that
  moves a tag: `rm -rf lib && cyrius deps` resolved all five from git (`cyrius.lock: 37 deps locked,
  5 commit-pinned` — sadish `d9f41f3`, rupa `aa1a2d7`, rekha `47aabba`, kashi `f8f9c97`, setu
  `cc4161f`), and each resolved bundle is **byte-identical** to the sibling checkout's `dist/` (kashi's
  sibling is one comment-only commit past its tag; `src/font_data.cyr` is the same file). The whole
  gate set below was then re-run in a scratch checkout with NO sibling repos at all — CI's shape —
  and every build's output grepped for `undefined function`: none. ⚠ One snag, recorded because the
  message is new: `cyrius deps` refused the cached `~/.cyrius/deps/kashi/1.0.10` as *"tampered — its
  origin remote is not the URL this dep declares"*; it was a scratch-directory clone left by kashi's
  own bundle-consumer test, and `rm -rf` of that one cache entry re-cloned it from GitHub.
- The lock, resolved the normal way (path deps pin no `commit` line, as at 0.10.0), re-hashes 29
  entries — 27 stdlib files plus the sadish and rekha bundles — and gains `lib/alloc_cx.cyr` (new in
  6.6.6), 115 → 116 entries; `lib/` was re-synced `--full` from the 6.6.6 snapshot, so the lock is
  that snapshot plus the five dep bundles.

### Changed — toolchain `6.6.4` → `6.6.6`

The toolchain and the deps were isolated from each other: on 6.6.6 with the OLD pins (sadish 0.5.5,
rekha 0.3.10, kashi 1.0.8, resolved from their tags) all 18 suites pass, INCLUDING the unmodified
0.10.0 `text_arena_test` with its 0.5.5 literals — so the two failures below are sadish's, not the
toolchain's — and the rewritten `text_arena_test` passes there too, so its relations hold in both
eras. Read for consumer-visible shapes, then grepped for each under `src/` and `programs/`:

- **6.6.5:** *"re-run `cyrius deps` at the bump"* — done (`lib sync --full` + `deps`; the aarch64
  syscall peer's `SYS_UNLINKAT` 35 → 263 is in the re-vendored `lib/syscalls_aarch64_linux.cyr`,
  though CI builds x86_64 only). The aggregate-layout repair, the fn-local static-array naming and the
  `private` diagnostics need a `struct`, a fn-local sized array or a `private` file to matter;
  dhancha has none of the three. `cyrlint --strict-deferrals` widened its match — the lint gate is
  0 warnings across `src/` and `programs/`.
- **6.6.6:** the Windows `O_APPEND` / `O_TRUNC` corruption (18 repos exposed — dhancha writes no
  file: zero `O_APPEND` / `O_TRUNC` sites outside vendored `lib/`); CVE-45's `#@file` forgery (no
  `private` file here to be attributed wrongly); the nine new refusals — a global redeclared with a
  different type or size (none), a `var` in a top-level block leaking out (none; the release's own
  survey of 12,604 sources across `~/Repos` found no consumer that read one), a function-like
  `#define` invoked from a comment (no function-like macro in the tree). The cx forward-read fix and
  the PE/UEFI/Mach-O entry-base repairs are for targets this repo does not build.

### Testing — `programs/text_arena_test.cyr` 92 → 93 checks; two rewritten from a figure to a relation

Under sadish 0.11.2 the 12-label face frame costs the arena **122,328 B** (0.10.0: 417,056 — sadish
0.9.0/0.10.0 store a path's points inline and a flattened point costs no allocation, so the per-glyph
path is no longer a 4,144 B record plus point blocks), `'A'` 2,600 B, `'AAA'` 4,504 B (~950 B per
further glyph), the 10-char label **10,312 B** (was 38,184), tree + layout 4,736 B unchanged; the
no-arena first frame 1,114,576 B (sadish's one-time fill scratch grew with its exact-coverage
rasterizer) and the second 122,328. The headline holds unchanged: **twenty frames with the face,
global heap cost 0 B**; the wide run's accrow is still exactly `w*8` (6,176 B) once and 0 after; the
pixel groups D/D5/G are identical. Two checks had the 0.5.5 numbers baked in and failed:

- **#17** asserted the warm growable arena's capacity at the literal `524288` — one chain of 262,144
  under 0.5.5; a frame now fits the first chunk and it is 262,144. What the check stood for is *"the
  wide run drew from the warm arena and chained NO chunk"*, so it now compares against `cap_warm`,
  captured after the twenty-frame warm-up.
- **#20** asserted the 64 KiB fixed arena's spill at `> 300000` (*"most of the 417,056 B frame went
  to the global heap"*); it is 56,808 B now. Rewritten as the IDENTITY the paragraph describes —
  `spill + arena_used(fx) == g2 - g1`, the whole frame as group A measured it on the global heap
  (every request is 8-byte rounded on both sides and lands on exactly one of the two) — plus
  `spill > 0` (64 KiB does not hold a frame).

Four mutations, each proven to fail the rewritten checks (in a scratch copy, sadish 0.11.2): a 300,000 B `arena_alloc` on the warm arena
before #17 (chains a chunk) [17, 18]; `fx` made growable, so nothing spills [20]; `dh_falloc`'s
fallback allocating `size + 8` [20]; a hidden 8 B global allocation per spilled request [20]. The
header comment and the B2/B3 paragraphs record both eras' figures so the next sadish that moves the
cost moves a `say` line and not a check.

`dist/dhancha.cyr` 233,891 B unchanged but for its version stamp (4,629 lines); `dist/dhancha.deps`
unchanged (13 leaves). ⚠ The vendored bundles are much larger sources now — `lib/sadish.cyr` 85,815 →
471,512 B, `lib/rekha.cyr` 40,750 → 551,402 B — and a consumer that links without DCE pays for it: the
plain `smoke` binary 397,912 → **747,512 B** (+88%), while the `CYRIUS_DCE=1` one is 123,480 →
**133,112 B** (+9,632; 1,599 unreachable fns, 617,772 B NOPed). Build with `CYRIUS_DCE=1`. All
**18** `programs/*_test.cyr` pass and the seven `setu_*` probes/demos build; `lint` 0 warnings,
`fmt --check` clean, `vet` clean, `distlib` in sync, sidecar in sync.

## [0.10.0] - 2026-09-14 — scalable text costs the global heap nothing per frame

### ⭐⭐ The headline: the one draw path that never went through the frame arena now does

`dh_draw_text_ink`'s scalable branch (`font != 0`) opened with
`sd_canvas_new(sd_surface_width(sds), sd_surface_height(sds))` — a **full-surface canvas plus a
full-surface clip mask, per call, per LABEL, per FRAME** — and then a sadish path per glyph via
`rekha_char_to_sdpath`. Every byte came from `lib/alloc.cyr`'s bump allocator, which has no `free()`,
and none of it from the per-frame arena that every other per-frame allocation in this toolkit has
used since 0.9.15. Filed by crab on 2026-09-13
(`docs/development/issues/2026-09-13-scalable-text-allocates-per-call-outside-the-frame-arena.md`)
as one of two blockers on crab adopting a proportional face — crab's headline gate asserts a rendered
frame costs the global heap **exactly 0 bytes**.

**MEASURED on 0.9.29 as shipped** (sadish 0.5.3, rekha 0.3.6; a 380x220 surface, a synthetic
proportional face that rasterises, `alloc_used()` deltas — the probe is the new suite's own shape):

| | 0.9.29 (sadish 0.5.3, rekha 0.3.6) | 0.10.0 (sadish 0.5.5, rekha 0.3.10) |
|---|---|---|
| one 10-char label at h = 20, `dh_draw_text_ink`, per call | **2,513,248 B**, every call | **38,184 B** (first call +589,896 B, sadish's one-time scratch; a run wider than any before +w*8, the accrow — see Testing B2) |
| the same label on a 760x440 surface | — | **38,184 B** — the cost follows the run, not the surface |
| a frame of 12 such labels, no arena | **26,645,208 B** | **417,056 B** |
| that frame under a frame arena: global heap / arena | **26,640,472 B** / 4,736 B | **0 B** / 417,056 B (4,736 B of it tree + layout) |
| twenty frames under the arena, global heap | **532,809,440 B** | **0 B** |

⛔⛔ **AND THE GATE THAT SHOULD HAVE CAUGHT IT NEVER REACHED THE CODE.** The bitmap branch
(`font == 0`) returns before the scalable one begins. `arena_test` renders `font = 0`; so did crab's
zero-allocation gate. Both were proving a function body that was not running — *a gate that covers
one state proves one state.* crab 0.8.10 closed it from its side with a synthetic proportional face
and an assertion that the heap cost is **non-zero**, written with its own expiry. ⚠ **That assertion
does NOT trip against 0.10.0 — a different one does, and the flip needs a warm-up.** MEASURED, crab
0.8.10's suite against these three trees: `2195 passed, 1 failed`, the failure being
`arena_capacity_total(farena) == cap0` (got 468,040, expected 16,384), while `scost > 0` still holds.
crab's per-frame arena is a growable 8 KiB sized to one BITMAP frame; the first face frame chains
~452 KB of chunks from the global heap for its glyph paths at ~4.3 KB each (`scost` 452,520 B), and the second
face frame costs 0 B. ⇒ crab's flip to `scost == 0` must follow one warm-up face frame (or an arena
that holds one), with `cap0` re-baselined after it. And before any of that: crab pins sadish 0.5.4 /
rekha 0.3.7 TAG-ONLY, and against those with dhancha 0.10.0 by path its build is **refused** —
`refusing to emit binary with 2 reachable undefined function(s)` (`sd_alloc_set`,
`sd_canvas_blit_at`) — so the tags 0.5.5 / 0.3.10 must exist and crab must bump to them first.

### Changed — where the memory comes from now: three moves, one per repo

- **sadish 0.5.5** — every per-call `alloc(` (23 of its 32 sites) behind `sd_alloc(n)`, with
  `sd_alloc_set(fp)` installing a hook and returning the PREVIOUS one; the other 9 sites are the
  fixed-capacity fill/stroke scratch, allocated ONCE for the process on the global heap and never the
  hook (589,896 B at the first fill — it used to be 327,824 B **per fill** — plus a w*8 per-row
  accumulator whenever a canvas wider than any before arrives); `sd_canvas_blit_at` for a canvas that
  lands at an offset and is addressed by `sd_surface_stride`.
- **rekha 0.3.10** — its 15 `alloc(` sites draw from sadish's seam, so the outline scratch (136 B per
  simple glyph, 70,856 B per composite) follows the paths onto whatever the hook says.
- **dhancha 0.10.0 — this function**:
  - `var prev = sd_alloc_set(&dh_falloc);` around the whole scalable draw — canvas, coverage, rekha's
    outlines, the path per glyph, the flatten mid-points — and `sd_alloc_set(prev)` after. Everything
    lives until the next `dh_frame_begin`, exactly like the widget tree.
  - The canvas is **the clip ∩ the surface ∩ the run**, not the surface. The first two are the bitmap
    branch's bounds verbatim; the run's extent comes from a pre-pass summing `dh_text_advance` (a
    cmap + hmtx read, no allocation), with one em of slack on every side of the BOX — and one em IS
    `h` pixels, because `scale` is derived from `h`. From the baseline (`y + h - 2`) that is 2h - 2 px
    above, h + 2 below, h + 2 left of the first origin and h past the last advance. MEASURED over
    1,750 system TTFs at cp 32..255: the tallest reachable glyph is 1.177 em above the baseline
    (MonoidNerdFont-Italic 'Ä'; AdwaitaSans 'Å' 0.997), the deepest 0.270 em below, 0.190 em left of
    the origin, 0.254 em past the advance. ⛔ Accented caps exceed one em, so the top bound stays
    `y - h`, not `y`; an outline further out than these bounds is not text.
  - **No `sd_canvas_clip_push_rect` / `clip_pop`**: the canvas bounds ARE the clip. The mask was
    255/255 at every pixel inside the clip and the blit skips zero coverage, so the raster is
    identical by construction — asserted pixel-for-pixel — and the cut now costs nothing. A glyph
    straddling the viewport edge is still CUT, not dropped.
  - `sd_canvas_blit_at(cv, sds, ink, bx0, by0)`.

⛔ **THE HOOK IS SCOPED, NOT INSTALLED — and the PREVIOUS hook comes back, not 0.** A consumer with its
own sadish hook around its own drawing keeps it (asserted). No early return sits between the set and
the restore; empty bounds return BEFORE the hook is installed, and every failure inside the scope
degrades to a no-op (`sd_canvas_new` refusing → `fill_union` / `blit_at` return `SADISH_ERR_BOUNDS`).
⚠ **With no frame arena set, `dh_falloc` is `alloc()`** — the pre-0.10.0 lifetime, at 1/66 the size.
The arena is still the consumer's decision (0.9.15).
⚠ **And a FIXED arena that cannot hold a frame spills to the global heap, silently.** `dh_falloc`
falls back to `alloc()` when the arena refuses (by design — a 0 from `arena_alloc` faults several
layers away), so under `arena_new(65536)` the tree and the first paths land on the arena, `arena_used`
stops at the capacity, the hook is restored correctly, and everything after the refusal is the global
heap, per frame, with nothing failing. MEASURED (Testing B3): the 12-label frame under a fixed 64 KiB
arena costs the global heap **351,520 B per frame** while `arena_used` reads 65,536 — twenty frames,
7,030,400 B. ⇒ A fixed arena must hold a WHOLE frame: ~417 KB for that one — ~4.3 KB per glyph drawn
+ 320 B per widget (`DH_WIDGET_SIZE`). Prefer `arena_new_growable`, which chains instead of refusing
(the 0.9.15 advice, restated for text): the same 64 KiB as a growable arena costs 0 B after warm-up.
⚠ **What remains on the arena is the PATH, not the canvas.** Of a label's 38,184 B, 30,392 B is the
seven glyph paths — 4 x 4,328 B ('A', 3 points) + 3 x 4,360 B ('B', 4 points); `sd_path_new` opens at
a fixed 4,144 B capacity either way — and the canvas is 7,792 B (155 x 50: 40 B header + 7,750 B
coverage, rounded to 8). 30,392 + 7,792 = 38,184. A frame's arena high-water is ~4.3 KB per glyph
drawn; shrinking it is a sadish/rekha question (a path sized to the outline, or one path reused per
run), not a leak.
⚠ **The one global cost that survives warm-up.** sadish's per-row accumulator is re-allocated from
the GLOBAL alloc (never the hook) at exactly w*8 whenever a canvas WIDER than any it has filled
arrives, and this canvas is the clip ∩ surface ∩ run — so the first run after warm-up that is longer,
taller or less clipped than anything before costs the global heap w*8 once, under the arena. MEASURED
(Testing B2): 6,176 B for a 772 px canvas, 0 B on the repeat. ⇒ A consumer's zero-heap gate warms up
at the WIDEST run / clip / h it will draw, then measures.
⚠ **The public signatures are unchanged** (`dh_draw_text`, `dh_draw_text_ink`, `dh_text_advance`), and
the bitmap branch is untouched.

### Fixed — the TEXTINPUT caret follows the face's advances

⛔ **The caret used the bitmap font's geometry under every font.** `dh_draw_widget_ink` drew the
focused field's caret at `x + 3 + chars * 9`, 16 px tall at `y + (h - 16) / 2` — the kashi 8x16 cell —
regardless of `font`, and the comment beside it called the drift under a proportional face "a
rekha-advance item". The advances have been read from `hmtx` since 0.9.27; the caret never used them.
MEASURED (Testing G, the suite's face, advances 12 / 20 / 5 px at h = 20): 'AB AB' with the caret
after all five characters drew it at **x + 48** (column 78) while the run's pen ends at x + 71
(column 101; last glyph ink at x + 67) — **23 px short, in the blank second-'A' cell 3 px before the
second 'B'** (the 'B' cell opens at x + 51, its first ink column is x + 53) — and **16 px tall in a
20 px box** (rows y + 2 .. y + 17).
⇒ Each arm now uses its own draw's geometry. `font != 0`: `x + 2` + `dh_text_advance` summed over the
first `cbytes` **bytes** of the text — bytes, because `dh_draw_text_ink` iterates `load8` and draws one
glyph per byte, so a 2-byte sequence is two `.notdef` advances there and must be two here (a caret
counted in characters sits one `.notdef` short of every glyph after it) — from `y + 1` to `y + h - 1`,
the em box the draw scales to, inset by the field's own border rows. `dh_text_advance` allocates
nothing (rekha 0.3.10), so the caret needs no hook. ⚠ **`font == 0` is verbatim 0.9.7** — the path
everything ships with did not move a pixel (asserted: x + 3 + 5 * 9 = x + 48, 16 rows from y + 2).

### Testing — `programs/text_arena_test.cyr` (new, 92 checks)

Builds a synthetic **proportional face that rasterises** — `text_test`'s head/maxp/loca/glyf/cmap
plus `hhea`/`hmtx`: 'A' a triangle at advance 600, 'B' a box at advance 1000, `.notdef` (and so space)
at 250, one format-4 segment — and mirrors `arena_test`'s groups with `font != 0` throughout:
**A)** no arena, the heap grows every frame (417,056 B the second frame — the pre-0.10.0 lifetime,
asserted); **B)** under a growable 256 KiB arena, after four warm-up frames, **twenty frames cost
`alloc_used()` exactly 0** — then **B2)** the first run WIDER than any before (60 characters on a
1200 px surface, canvas 772 px) costs the global heap exactly 772 x 8 = 6,176 B (sadish's accrow
re-grow) without chaining an arena chunk, and the same run again exactly 0; **B3)** the fixed-arena
spill said out loud — one face frame under `arena_new(65536)` costs the global heap **351,520 B**
(asserted > 300,000) with `arena_used` at 65,536, and the same frame under `arena_new_growable(65536)`
after four warm-up frames costs **exactly 0** (capacity_total 458,752); **C)** the arena
high-water follows the text and not the surface — one
frame measured exactly on a 4 MiB chunk (417,056 B, against 4,736 B for the same tree with `font = 0`)
is less than the twelve full-surface canvases the old code made before a single path; the same
10-character run on a 760x440 surface costs the arena the same 38,184 B as on 380x220, to the byte;
"AAA" (16,424 B) costs more than "A" (6,568 B); **D)** pixels — a frame has coverage (8,436 of 83,600),
a 12x10 clip inside the box glyph gets 120 pixels and **nothing outside it**, the full-surface clip
and a clip that just contains the run produce **0 differing pixels** over 160x100, and a run at
x = -30 / x = 110 on a 120-wide surface draws without fault and only the part that is on it (896 and
12 pixels of an unclipped 908), and **D5)** a WRAPPED surface — `dh_surface_wrap` of a 200x60 sub-rect
over a 300 px-stride buffer with a guard row above and below, a 10-character LABEL (bg = -1) drawn
through `dh_draw_widget` — matches a packed 200x60 draw in **0 pixels** (688 text pixels) and writes
**0 dwords** outside the sub-rect (padding columns + guard rows; ⚠ only the text goes through the
wrap — a WINDOW/LABEL background goes through sadish's `sd_fill_rect`, which still addresses rows by
width*4 and would shear, filed in sadish as
`docs/development/issues/2026-09-14-direct-primitives-address-rows-by-width-not-stride.md`);
**E)** `sd_alloc_get()` is 0 after a render with no consumer hook and
is the consumer's own hook after a render with one; **F)** `dh_frame_arena_set(0)` and the heap
grows again; **G)** the caret — a focused `dh_text_new` field at (30, 20, 160, 20) rendered through
`dh_draw_widget` with the face, the caret found as the ONE column of h - 2 = 18 exact-ink rows: 'AB AB'
at byte 5 → column **101** (asserted both as `30 + 2 + Σ dh_text_advance` over 5 bytes and as the
literal 101, so a change to the face's advances cannot keep the check green), rows y + 1 and y + 18
ink, rows y and y + 19 clear; the pre-0.10.0 column 78 carries **0 ink rows** under the face (the
second-'A' cell — the triangle rasterises nothing at h = 20), the last glyph ink is column 97 = x + 67
(the second 'B' box, 14 rows) and column 98 is clear, and the drift is asserted as the difference of
the two measured columns, 101 - 78 = **23**; byte 0 → 32; 'AB AB AB' at byte 8 → 138 and moved back to
byte 5 → 101; 'AB' + the 2-byte sequence C3 84 (4 bytes, 3 characters) → **74** = 30 + 2 + 12 + 20 + 5 + 5, two
`.notdef` advances for the two bytes; and with `font = 0` the bitmap arm is unchanged — the one
column of 16 ink rows at **78** = 30 + 3 + 5 * 9, rows y + 2 .. y + 17, and 33 at byte 0.

⭐ **Thirteen mutations, each of which fails the suite** (failed checks in brackets): never installing the
`sd_alloc_set(&dh_falloc)` line [7 — the headline among them]; the canvas back to full-surface with
absolute glyph origins and a blit at (0, 0) [5]; dropping the `- bx0` on the glyph x [4 — the run
lands 10 px right, and column 98 reads 14 ink rows]; blitting at (0, 0) instead of (bx0, by0) [5 — the
run lands 10 px left: column 78 reads 14 ink rows, column 97 0]; restoring 0 instead of the previous
hook [1]; and three in the
vendored sadish, applied to the path dep's `dist/sadish.cyr` (⚠ `cyrius build` re-vendors `lib/`
from the path source, so editing `lib/sadish.cyr` in place changes nothing): the accrow capacity never
remembered [3]; the accrow drawn from `sd_alloc` [1]; all nine scratch sites drawn from `sd_alloc` [1
— B2's exact 6,176 B reads 0, the accrow having landed on the arena]; and, for 0.10.0's second half,
`sd_canvas_blit_at` addressing rows by width*4 instead of the stride, again in the path dep's
`dist/sadish.cyr` [2 — D5 reads 876 differing pixels and 210 dwords in the padding]; the caret x back
to `x + 3 + chars * 9` under the face [8 — G finds it at 78, and at 60 after the 2-byte sequence, not
101 / 74; column 78 then carries 18 ink rows, and 78 - 78 is not 23]; the caret summed over
`dh_text_char_index` CHARACTERS instead of bytes [1 — the ASCII probes agree by construction, the C3 84
probe reads 69, one `.notdef` short]; the caret 16 px tall again [9 — no column has 18 ink rows, and
-1 - 78 is not 23]; the caret's top at `y` instead of `y + 1` [2]. ⚠ B3 carries no mutation:
it documents `dh_falloc`'s existing fallback, asserted at > 300,000 B and exactly 0.
⚠ `text_test`'s expectations do not change and it passes unchanged — its metric-less font still falls
back to 19 px and its `hmtx` font still advances a full em.
⚠ The suite reports its own check count, as `key_test` does.

### Changed — dependencies

- **sadish `0.5.3` → `0.5.5`** (`path = "../sadish"` stays; ⛔ FLOOR >= 0.5.5, HARD — `sd_alloc_set`,
  `sd_alloc_get`, `sd_canvas_blit_at`). ⛔ Below the floor the build is EITHER refused OR goes green
  and faults, and which is not "direct call vs through the bundle": cyrius 6.6.4 judges each
  undefined name by its FIRST call site in code order — in a function DCE keeps live, it refuses
  (`error: refusing to emit binary with N reachable undefined function(s)`); in a dead one, it prints
  `warning: undefined function` and emits a binary that faults at the first real call, never looking
  at the later sites. MEASURED against a `git archive` of sadish 0.5.4: this repo's `smoke` and
  `arena_test` build `OK` and run (exit 0 — no face); `text_test` and `text_arena_test` are refused;
  rekha's `path_test` builds `OK` and exits 132 (its first `sd_alloc(` is `rekha_err_new`, dead there);
  crab, with no call of its own, is refused (its first `sd_alloc_set(` is `dh_draw_text_ink`, live).
  Grep build output for `undefined function` — the plain warning is printed in both cases.
- **rekha `0.3.6` → `0.3.10`**, and `path = "../rekha"` added (the 0.3.10 tag is not yet pushed; path
  wins, re-verify the tag before release). ⛔ FLOOR >= 0.3.10, HARD: it is the version whose glyph
  scratch follows sadish's seam, which is what lets the frame arena own the whole scalable-text
  cost; 0.3.6's `rekha_char_advance_px` floor still stands beneath it.
- **rupa `0.1.6` → `0.1.7`**, **kashi `1.0.6` → `1.0.8`**, **setu `0.8.8` → `0.8.9`** — pin-only
  moves; each changelog says no source change, and the vendored `lib/rupa.cyr` / `lib/setu.cyr` /
  `lib/kashi_font_data.cyr` hashes in `cyrius.lock` did not move.
- **Toolchain `6.6.2` → `6.6.4`** (bumped before any source change; all 17 suites passed on the new
  pin first). 6.6.4's `cyrius.lock` carries a `cyrius	<pin>` trailer and refuses a stdlib file whose
  bytes moved under an unchanged pin; it also made `&_private_fn` / `public impl` stricter, which this
  repo has no private files to be affected by. `lib/` was re-synced `--full` from the 6.6.4 snapshot,
  and `cyrius.lock` now hashes it: 40 entries move as a sorted set — `lib/sadish.cyr`, `lib/rekha.cyr`
  and 38 stdlib files — and every one of the 110 stdlib hashes equals the 6.6.4 snapshot's file
  (checked, file by file). ⚠ Only seven of those 38 are the 6.6.2 → 6.6.4 move inside the declared
  closure (`lib/io.cyr`, `lib/hashseed.cyr`, `lib/syscalls_{x86_64_linux,x86_64_agnos,macos,windows,
  aarch64_linux}.cyr`); the rest are the same hygiene note kashi 1.0.8 recorded — the ignored `lib/`
  on the dev box carried leftovers of older pins outside the closure, and 28 of the 0.9.29 lock's
  entries were not the 6.6.2 snapshot's file at all. The lock also loses the rekha `commit` line (a
  path dep pins no commit) and gains the trailer.

`dist/dhancha.cyr` 221,761 → 233,891 B (4,483 → 4,629 lines); `dist/dhancha.deps` unchanged. The
`CYRIUS_DCE=1` smoke binary 123,400 → 123,480 B (+80 — `smoke` never renders, so the caret arm is
eliminated there) and the plain one 393,736 → 397,912 B, both measured against the 0.9.29 tree with
its own deps. All **18** `programs/*_test.cyr` pass; `lint` 0 warnings, `fmt --check` clean, `vet`
clean, `distlib` in sync.

## [0.9.29] - 2026-09-11

### Changed

- **Toolchain `6.5.41` → `6.6.2`.** No source change; the value form needed none.
  Build, tests, and any bench/fuzz/distlib target the repo ships re-verified at the new pin.

## [0.9.28] - 2026-09-02 — `dh_widget_last_child`, and `cell_w = 0` said out loud

### Added — `dh_widget_last_child`

⛔ **SIBLING ORDER IS Z-ORDER IN BOTH PASSES — this file's own overlay header says so — which makes
"is this widget on top?" a question consumers genuinely ask, and dhancha could not answer it.**
`dh_widget_first_child`, `_next_sibling` and `_parent` were all public; the last child was not, so a
consumer wanting it hand-rolled the walk. crab did exactly that, asserting that its overlay layer is
the root's last child — a property it had just spent two releases getting wrong, with the popup
painted under the content and hit-tested behind it.

⚠ **IT WALKS, AND THAT IS NOT AN OVERSIGHT.** Children are a singly-linked list with no tail
pointer, so `dh_widget_add_child` is *already* O(n) per append; this accessor costs exactly what the
call that built the list did. ⛔ A `DH_W_LAST_CHILD` field would make both O(1) but widens the widget
struct and every offset after it — **not a patch-release change**. If child counts ever reach the
tens, do that rather than memoise here.

### Documented — `dh_list_new_h(0)` is the per-item-width mode, and it always was

⭐ **NO CODE CHANGED. The capability existed and nothing said so**, which for a consumer is the same
as it not existing. `dh_list_add` pins the main axis only `if (rh > 0)`, so `cell_w = 0` pins nothing
and each item keeps the `DH_W_PREF_W` its caller set.

⛔ **A MENU BAR NEEDS EXACTLY THIS.** `File` and `Window` are not the same width, and a uniform cell
wide enough for the longest label wastes a third of a 380 px window — six cells at `Window`'s 54 px
is 324 px before padding. 0.9.26 named a menu bar as this widget's first intended surface and then
left its consumer to discover the mode by reading `dh_list_add`.

⚠ **WHAT IT GIVES UP IS SCROLLING, AND ONLY THAT.** `dh_list_scroll_to_sel` returns early when
`dh_list_row_h` is 0 — its arithmetic multiplies by a per-item extent that no longer exists, so it
declines rather than computing nonsense. Selection paint and `dh_list_index_at` both read the row's
**laid-out box**, so highlight and hit-test are unaffected. ⇒ Uniform cells for anything that
scrolls; 0 for a bar that does not.

### Testing

`programs/list_test.cyr` 104 → **120 checks**. Mutation-proven both ways: a `dh_widget_last_child`
that returns the first child instead of walking fails **5**, and a `dh_list_add` that pins
unconditionally — deleting the `cell_w = 0` mode — fails **2**.

## [0.9.27] - 2026-09-02 — real advance widths: the scalable path stops rendering at monospace pitch

### ⭐⭐ The headline: proportional text was proportional in SHAPE and monospace in POSITION

`dh_draw_text_ink`'s scalable path advanced by a hardcoded `advf = (h * 6) / 10` — *"fixed advance
~0.6 em"* — for every character, of every font, at every size. The glyph outlines were correct;
where they were **put** was not. ⇒ A proportional face rendered at a uniform pitch: an `i` given the
same box as an `M`, which reads as a rasterizer bug and sends you looking in the wrong module.

⛔⛔ **AND THE COMMENT ABOVE IT SAID "real hmtx advances are a rekha v0.4 item", WHICH WAS NOT TRUE.**
They were never scheduled work. rekha declared `REKHA_TAG_HHEA` and `REKHA_TAG_HMTX` in its first
SFNT commit and **never referenced either again** — no reader, no test, no consumer. So dhancha was
not waiting on a roadmap item; it was working around a table nobody had read, and the workaround had
been given a release number to wait for. ⇒ **A gate written as "upstream will do it" is a claim about
another repository, and this one was never made there.**

⭐ **rekha 0.3.6 adds `rekha_char_advance_px`**, and `dh_text_advance` is the whole consumption of it:

```
fn dh_text_advance(font, cp, h): i64 {
    var adv = rekha_char_advance_px(font, cp, h);
    if (adv > 0) { return adv; }
    var advf = (h * 6) / 10;               # fallback: the old fixed ~0.6 em
    if (advf <= 0) { advf = 4; }
    return advf;
}
```

⛔ **THE FALLBACK IS NOT DEAD CODE AND MUST STAY.** rekha returns **0 for "unknown"** — no
`hhea`/`hmtx`, an unreadable table, or a `unitsPerEm` of 0 — and 0 is not a width. Advancing by it
stacks every glyph on one x, which is worse than a wrong-but-uniform pitch. A subsetted or
bitmap-derived font with no metrics is a real input, and **this repo's own `text_test` font is one**,
so the fallback is exercised by the suite rather than merely asserted to exist.

⚠ **A SPACE NOW ADVANCES BY ITS REAL WIDTH.** It contributes no coverage and is still skipped for
drawing, but the advance is computed outside that test — a space with an `hmtx` entry is an ordinary
glyph that happens to be blank, and treating it as a fixed gap was part of the same assumption.

⚠ **The advance is derived from `h`, the same value `scale` is** — so the outline and the pitch agree
by construction rather than through a second conversion that could drift.

⛔ **`FLOOR: rekha >= 0.3.6`, HARD.** `rekha_char_advance_px` does not exist in 0.3.5; against an
older pin the scalable text path does not compile at all.

### Testing

`programs/text_test.cyr` gains a second synthetic font carrying `hhea` + `hmtx` with two glyphs of
deliberately different width (250 and 1000 design units on a 1000 em), so a fixed pitch and a real
one cannot agree by accident. It asserts both directions — the metric-bearing font advances a full
em (32 px at h = 32) and the metric-less font still falls back to 19 — and asserts **explicitly that
neither equals the other**, so the hardcode reappearing fails the suite rather than passing it.
⚠ **Proven by mutation**: deleting the `rekha_char_advance_px` call fails the suite in **5** places.

### Changed — `cyrius = "6.5.36"` -> **6.5.41**

The stack moved and this repo had not; every build ran against an installed 6.5.41 with a drift
warning. ⚠ The pin selects the stdlib snapshot that compiles in, so it is not cosmetic. `lib/`
re-synced `--full`; all 17 test programs and the smoke build re-run green after both changes.

## [0.9.26] - 2026-08-31 — the horizontal LIST, and a row height that a container pref could eat

### ⭐⭐ The headline: a menu bar does not need a MENU BAR kind — it needs the list laid the other way

A menu bar, a tab strip, a toolbar and a view switcher are all the same thing: **a row of items, one
current, the current one highlighted**. Composing that from a `BOX_H` of labels makes the **app**
paint the highlight — which means the app naming `accent`, which crab's ADR 0001 forbids. So the
toolkit has to own it.

⛔ **But it does not need a new kind.** It needs the container it already has, laid out the other way.
That is the same answer 0.9.23 gave when it refused a kind to MENU and SHEET and composed them over
LIST — and it buys **four** surfaces rather than one.
⚠ **crab reported this** while re-deriving M6's gates: the roadmap listed a *"Gate: dhancha MENU
BAR"*, and what was actually missing was a horizontal selectable strip.

### Added — `dh_list_new_h(cell_w)` and `DH_W_SCROLL_X`

⛔ **THE SECOND AXIS GETS ITS OWN FIELD, EXACTLY AS `layout.cyr` PROMISED.** That file has said since
0.9.7: *"Horizontal scrolling is not implemented; when it is, it gets its own field rather than a
reinterpretation of this one."* Subtracting `scroll_y` in a row would have been a horizontal scroll
wearing a vertical field's name — a silent lie at every call site.

⚠ **The orientation is read back from `DH_W_LAYOUT`**, not stored twice: a list already sets its own
layout mode, and a second field saying the same thing is a second thing to keep in step.
⚠ **`dh_list_row_h` keeps its name and now means "the per-item extent along this list's own axis"** —
a row's height in a column, an item's width in a row. Renaming a public entry point in a patch would
break every consumer for a word; the meaning is stated at the function and at each use.
⚠ Selection, inert handling and `dh_list_index_at` are **reused unchanged** — index arithmetic never
cared which way the items were laid out, and `dh_widget_contains` is direction-agnostic.

### Fixed — `dh_widget_set_pref` on a LIST silently destroyed its row height

⛔⛔ **A REAL BUG, PRESENT SINCE 0.9.7, AND NOTHING FAILED WHEN IT FIRED.** `dh_list_new(row_h)`
stored the row height in `DH_W_PREF_H` — which is also the **list's own preferred height**, read by
layout and settable by any caller. So `dh_widget_set_pref(lst, 100, 50)` on a list built with
`dh_list_new(20)` changed its row height from 20 to 50, and every piece of scroll arithmetic derived
from it — content extent, maximum offset, keep-visible — then described a layout that never happened.
**The list did not break; it scrolled wrong.**

⇒ Row height and item width now live in `DH_W_CELL_H` / `DH_W_CELL_W`, the fields **GRID already
introduced in 0.9.25 for exactly this collision**. The reasoning simply had not been applied back to
LIST, which is older.
⚠ **Found by the horizontal list's own first test run** — it set a pref on the container and watched
`dh_list_row_h` answer with it. A bug that had been latent for nineteen releases because no test ever
sized a list explicitly.
⚠ A list no longer carries a pref main-axis size of its own, so one with flex 0 and no explicit pref
auto-sizes to its content — which is what `dh_layout_box` already does for every fixed child. All 17
suites pass unchanged.

### Changed — `DH_WIDGET_SIZE` 312 → 320

One slot, `DH_W_SCROLL_X`. ⭐ **`progress_test`'s literal size pin FIRED for the fourth release
running** (264 → 288 → 296 → 312 → 320). Four for four on a check that costs one line.

### Tests — `list_test` gains the horizontal axis, and learns to name its failures

The orientation predicate; main-axis extent, content, maximum offset and the bottom-edge clamp on the
new axis; the offset landing in `DH_W_SCROLL_X` and **not** `_SCROLL_Y`; layout really shifting items
along x and not y; keep-visible at minimum move; hit-testing and inert handling reused unchanged;
and **a vertical list proved untouched by all of it**.

⭐ **Five mutations, each producing a named failure**: the row height back in `DH_W_PREF_H`, layout
ignoring the horizontal offset, a horizontal offset stored in `scroll_y`, the viewport always taken
as the height, and items pinned on the wrong axis.
⚠ **The suite reported only a count until now**, so a failure meant bisecting 100+ assertions by
hand. It names the failing check.

## [0.9.25] - 2026-08-31 — GRID: a wrapping, selectable grid of fixed-size cells

### ⭐⭐ The headline: it earns a kind, and the bar is this repo's own

`progress.cyr` states it and **0.9.23 applied it by REFUSING one to MENU and SHEET**: *a kind earns
itself only when composing it would force the APP to name a theme colour, or when it expresses state
no existing kind can hold.* GRID clears both bars, which is why it gets what MENU did not:

- A grid composed from BOXes would have the **app paint the selected cell's highlight**, which means
  the app naming `accent` — and crab's ADR 0001 forbids an app naming any colour.
- A wrapped flow is state no existing kind holds: which cell, at which column, on which row.

⚠ **Deliberately NOT a new `DhLayout` mode.** Wrapping is inseparable from the cell size and the
selection, and a BOX that wrapped would change what every existing BOX means. A grid's declared mode
is `NONE` so nothing else claims its children, and `dh_layout_at` dispatches on the **kind**.

### Added — `src/grid.cyr` and `DhWidgetKind.GRID`

`dh_grid_new(cell_w, cell_h, gap)` · `_add` · `_count` · `_cell_at` · `_cols_for` · `_cols` ·
`_content_h` · `_max_scroll` · `_scroll_to` · `_scroll_by` · `_selected` · `_select` · `_move_sel` ·
`_step` · `_scroll_to_sel` · `_index_at`.

⛔ **THE OFF-BY-ONE IS IN THE GAP, AND IT IS THE ARITHMETIC THE WIDGET EXISTS FOR.** `n` cells carry
`n - 1` gaps, not `n`: `cols = (avail + gap) / (cell + gap)`. Dropping the `+ gap` loses a column at
exactly the widths where a column fits perfectly — the width a caller is most likely to have chosen
on purpose. ⚠ Never zero: a grid narrower than one cell shows one clipped cell, which is visible and
recoverable; zero columns is a division by zero in every reader.

⛔⛔ **ARROW KEYS MOVE BY A WHOLE ROW VERTICALLY, AND THAT IS THE REASON THIS IS NOT A LIST.** An app
driving a grid with `dh_list_move_sel` gets a cursor that walks the flow one cell at a time and
appears to move diagonally.
⛔ **Horizontal movement does NOT wrap to the next row.** The grid is a 2-D arrangement the operator
can *see*, so the cursor moves the way the arrow points; wrapping makes "right" mean "down and all
the way left", which is not what was pressed. ⚠ The context MENU wraps and is right to — six items
visible at once, where running off the end and continuing is faster than stopping. A grid of a
thousand files is the opposite case, and the two rules are opposite for the same reason.
⚠ Past the last row is **refused rather than clamped** to the final cell: down from a column with no
cell below it lands nowhere, and jumping sideways is a move nobody asked for.

⛔ **The scroll offset is applied at LAYOUT, not at paint** — the same choice `list.cyr` made — so
hit-testing needs no knowledge of scrolling and `dh_grid_index_at` simply walks the laid-out cells.
A grid that scrolled at paint time would draw in one place and answer the mouse in another, which is
the disagreement `dh_hit_test`'s clipping fix existed to end.
⚠ **Hit-testing answers from the cells, never from the arithmetic.** Recomputing row and column from
the pointer would be a second answer to "where is cell *i*", free to disagree with the one layout
produced — and the disagreement, not either answer, is what makes a click land on the wrong file.
The gaps between cells belong to no cell, and walking the children gets that right for free.
⚠ **`DH_FLAG_INERT` cells** are refused by `_select`, stepped over by `_move_sel` in the direction of
travel, and report -1 from `_index_at` — matching LIST exactly.

### Changed — `DH_WIDGET_SIZE` 296 → 312

Two slots, `DH_W_CELL_W` and `DH_W_CELL_H`. ⛔ **Not folded onto `DH_W_PREF_W` / `_PREF_H`**: those
are the grid's *own* preferred size, which layout reads and writes, so a grid storing its cell size
there could not also be sized by its parent. ⚠ LIST overloads `DH_W_PREF_H` as its row height and
gets away with it because a list has no cross-axis cell size to keep; a grid has both.
⭐ **`progress_test`'s literal size pin FIRED for the third release running** (264 → 288 → 296 → 312).
That is the whole reason it is a literal.

### Fixed — `README.md`'s version line was twenty-one releases stale, and nothing checked it

It read **0.9.3** while `VERSION` said 0.9.24. CI's *"Verify version consistency"* step checked the
CHANGELOG heading and stopped there, so the gate was green through every one of those releases.
⇒ The step now checks the README line too. ⚠ A version printed where a newcomer reads it first is
exactly the one worth gating — this is the same rot crab records in its own `state.md`, one repo over.

⛔ **THIS RIDES IN 0.9.25 BECAUSE 0.9.24 WAS ALREADY TAGGED AND PUSHED.** The fix was first written
into 0.9.24's own section — the mistake crab recorded when 0.7.2 had to exist: *a released section is
not a scratchpad.* Editing one after its tag makes the tag and the notes disagree, and the notes are
what a consumer reads.

### Tests — `programs/grid_test.cyr`, 66 checks

The wrap arithmetic at every boundary; row-major layout with pad, gap and scroll; selection refused
out of range and on inert cells; arrow keys by row and by column, and the no-wrap rule; keep-visible
moving the **minimum** distance; hit-testing including the gaps that belong to nobody; and twenty
laid-out frames costing the global heap **zero bytes**.

⭐ **Six mutations, each producing a named failure**: the wrap forgetting the last cell has no gap
(13 checks), floor instead of ceiling division for rows (3), horizontal movement wrapping (2),
keep-visible always snapping to the top (1), layout ignoring the scroll offset (2), and an inert cell
becoming selectable (4).

⚠ **Three of the four failures on the suite's first run were the TEST's fault, not the widget's** —
a scroll assertion against a viewport taller than the content (which correctly does not scroll), a
bogus paired expectation, and keep-visible arithmetic worked out wrong by hand. Recorded because the
direction matters: a new widget's first test failures are as likely to be the test's.

## [0.9.24] - 2026-08-31 — stable widget keys: the retained-tree assumption, fixed at its cause

### ⭐⭐ The headline: four features had one bug, and it was identity

dhancha identified a widget by its **pointer**. A per-frame arena invalidates every pointer at
`dh_frame_begin`. Focus, hover, press and drag are all built on retained widget pointers — so **all
four were unreachable from an immediate-mode app**, one that rebuilds its whole tree every frame.

That was diagnosed three separate times, as three separate features, before anyone noticed it was
one cause. crab worked around `dh_dispatch` (a press held as a widget pointer, operator ruling
2026-08-27), then drag (`_dh_drag_src`, which 0.9.21 fixed by *refusing to start*), then `TEXTINPUT`
(a per-widget buffer on an arena'd widget, 0.7.5). Reported as a pattern by crab on 2026-08-31, with
the observation that GRID, COLUMNS and TREE — the next three widgets, all stateful by nature — were
about to make it a fifth, sixth and seventh.

⇒ **A key is an integer, and `arena_reset` cannot invalidate an integer.** The app labels the widgets
it wants remembered; dhancha remembers keys instead of pointers; `dh_surface_set_root` re-resolves
key → widget against the freshly built tree each frame.

⛔ **0.9.15's rule is NOT relaxed and must not be.** *Cross-frame widget identity and a per-frame
arena are mutually exclusive by construction* — that is still true of **pointers**, and it is why a
crab frame costs the global heap zero bytes, which took four dhancha releases to achieve. Keys do not
make a pointer survive; they make it **reconstructible**, which is a different thing and the only
one available.

### Added — `DH_W_KEY`, and the three calls around it

- `dh_widget_set_key(w, key)` / `dh_widget_key(w)` — a caller-supplied stable identity.
- `dh_widget_find_key(root, key)` — depth-first, first match wins.

⚠ **`key == 0` means "no stable identity", which is what makes this release additive.** Every widget
that exists today has key 0, retained state falls back to raw pointers exactly as before, and no
shipped app changes behaviour. A key is opt-in per widget, not per app.
⛔ **Keys are the APP's namespace, not dhancha's.** `DH_W_ID` is a monotonic counter minted per
allocation — *fresh every frame* under an arena, and therefore useless as identity. A key is whatever
the app can re-derive: a pane index, a row index, a hash of a path.
⛔ **`dh_widget_find_key` does NOT prune by geometry, unlike `dh_hit_test`.** A key is an identity,
not a location: a widget scrolled out of view, offset into an overlay or sized to nothing must still
be findable, or focus becomes silently unrecoverable for exactly the widgets an app is most likely to
key. ⚠ Uniqueness is the app's contract — the finder returns the first match and dhancha cannot check
it cheaply, so the constraint is documented rather than enforced.

### Changed — `dh_frame_begin` drops the pointers and KEEPS the keys

It used to call `dh_reset_input`, which cleared both — and that is precisely what made focus, press
and drag unreachable. The pointers must still go (after the reset they address memory about to be
handed out again); the keys are integers and nothing has happened to them.

`dh_reset_input` is unchanged and still clears everything, because it is the *"swapping the widget
tree for a different scene"* entry point and identity does not carry across scenes.

### Changed — `dh_surface_set_root` re-binds the retained state

⛔ **This is the one moment in a frame when the new tree exists and the old pointers are known to be
dead**, so it is where keyed focus, hover, press and drag come back to life. Done here rather than
left to the app for the same reason `crab_render` owns its arena: **a step the caller must remember
is a step that gets forgotten**, and forgetting this one restores exactly the bug the keys exist to
fix — silently, with a green suite.
⚠ No-op for an app that keys nothing: every shadow is 0, every branch is skipped.

⛔ **A key that no longer resolves is DROPPED, pointer and key together.** The widget genuinely left
the tree — the row was deleted, the pane closed, the menu dismissed. Keeping the key would mean a
widget reappearing under it three frames later silently inheriting focus, or worse, a drag the
operator had abandoned. **Absence is an answer.**

### Added — `dh_drag_available_for(w)`, and drag now works under an arena

0.9.21 made drag-under-an-arena *honest* by refusing to start one. **0.9.24 makes it work.**

`dh_drag_available()` answers a question about the **configuration**, and under an arena its answer
was an unconditional no. But the arena was never the real obstacle — identity was. A widget with a
key keeps its identity across the rewind, so a drag begun on one frame still has a source on the
next, and DRAG_START / MOVE / DROP / END are all delivered.
⚠ `dh_drag_available()` is **kept and unchanged**, because its answer is still correct for the
question it asks: *can an unkeyed widget be dragged here.* Callers wanting the useful answer ask
`dh_drag_available_for`.
- `dh_drag_active()` — is a drag in progress? The honest answer after a drag source is destroyed
  mid-drag, which an app can poll instead of waiting for a DRAG_END that has nowhere to be sent.

### Added — `dh_text_attach(w, buf, cap, len)`: a caller-owned text buffer

⛔ **`dh_text_new` is unusable from an immediate-mode app.** It calls `alloc(cap)` — the *global*
allocator, deliberately, so the buffer outlives the frame — but the widget holding it is `dh_falloc`'d
and dies at the next `dh_frame_begin`. So the app must call it every frame, and every call leaks a
fresh buffer into an allocator with no `free()`. **A 256-byte field edited for ten seconds at 60 Hz
is ~150 KB gone, permanently.**
⇒ The buffer is the one piece of a text field that is genuinely *app* state — it holds what the
operator typed, which must outlive the tree that displays it. So the app owns it.
⛔ **The caret is clamped, not trusted.** Re-attaching a shorter buffer than last frame is ordinary
(the operator pressed Backspace); a caret past the end would let `dh_text__prev` walk before the
start of the buffer.
⚠ `len` is taken from the caller rather than scanned — a `strlen` here would make re-attaching an
O(n) rescan every frame, which is the cost this entry point exists to avoid.

### Changed — `DH_WIDGET_SIZE` 288 → 296

One slot, for `DH_W_KEY`. ⭐ **`progress_test`'s literal size pin FIRED, for the second release
running** (264 → 288 at 0.9.23, 288 → 296 here) — which is the whole reason it is a literal: it
forces a human to confirm the growth was meant rather than letting a struct quietly widen.
⛔ The field is **explicitly seeded to 0** in `dh_widget_new` like every field around it, because
arena memory is recycled and not zero. A widget inheriting the previous frame's key at that address
would be silently adopted as the focused or dragged widget — the exact failure the field exists to
prevent, caused by the field itself.

### Tests — `programs/key_test.cyr`, 50 checks

Drives the full immediate-mode cycle (build → dispatch → `dh_frame_begin` → **rebuild from scratch**
→ `dh_surface_set_root`) and asserts what survives and what does not: the finder's nested/missing/
key-0/no-prune behaviour; keyed focus surviving a frame boundary **and unkeyed focus still being
lost**, which is the additive guarantee; drop-on-absence; the per-widget drag capability; a **full
drag across a mid-drag rebuild** delivering all four events; the attached buffer and its caret clamp;
and the whole cycle costing the global heap **zero bytes over twenty frames**, with a non-vacuity arm.

⭐ **Six mutations, each producing a named failure**: `dh_frame_begin` clearing the keys (the old
behaviour), `dh_surface_set_root` not re-binding, the finder not walking children, key 0 treated as
real, a vanished key kept, the drag capability ignoring the key, and `DH_WIDGET_SIZE` left at 288.
⚠ **And the suite reports its own check count**, so a run that silently skipped assertions is visible
rather than exiting 0 like a complete one.

⚠ **One bug found in the test rather than the code, recorded because the direction matters**: the
text-field section asserted focus had carried over from the drag section, when that tree contained no
widget with the earlier key — so `dh_rebind_input` had correctly dropped it. The implementation was
right and the test was wrong, which is the good direction for that mistake to run.

## [0.9.23] - 2026-08-31 — MENU and SHEET, without a new kind

### ⭐⭐ The headline: this release adds NO `DhWidgetKind`

`README.md`'s kind roster is **unchanged**, and that unchanged line is the release's own proof it did
the smaller thing. crab's gate was never two widgets — it was **three sentences of arithmetic in
`dh_layout_none`**, a **general border**, and a **scrim that admits what it is**. Everything else is
composition over `LIST`, `BOX` and `DhCols`, which crab already calls.

`progress.cyr`'s header set the bar: a kind earns itself only when composing it would force the APP
to name a theme colour (crab's ADR 0001), or when it expresses state no existing kind can hold.
MENU and SHEET clear neither. The counter-precedent is decisive — **`table.cyr` is a whole table
feature with no kind**, keeping colour out of the app by naming it in the module. These take that
shape. Reusing LIST also inherits six things a MENU kind would have re-derived and re-tested: the
negative-scroll clamp, the bottom-edge fix, keep-selected-visible's no-op branch, the focused/muted
highlight split, the on-accent guarantee, and the paint/hit clip agreement.

### Added — the overlay offset (`dh_widget_set_offset`)

⛔ **The one change everything else rests on.** `dh_hit_test` prunes any subtree whose root does not
contain the point, and the painter culls identically — so a popup parented to the row that spawned it
becomes **invisible and unclickable together**, which looks half-drawn rather than dead. `event.cyr`
already said the fix: an overlay "needs its own root, NOT a relaxation here". A child of a `NONE`
container now sits at the padded content origin **plus its own offset**, so a menu goes to the pointer
and a sheet pins to an edge without either escaping the tree.
⚠ **0,0 is exactly where every child sat before**, so every `NONE` container that predates this lays
out bit-identically. ⛔ **NONE only** — in a BOX the same field would be a margin the flex
distributor does not know about, so the child would overlap its neighbour and the measured size would
be a lie. Set on a BOX child it is stored and ignored.

### Added — a border on any widget, and `DhBorder`'s two sentinels

Until now `dh_rect_clip` had exactly **one** call site in the whole repo, hardcoded to `BUTTON` and
to `dh_theme_line()`. With no translucency available for a backdrop, the border does all the work of
saying *this is a layer, not part of the page*.
⛔ **Two sentinels, not one.** `-1` cannot mean "none", because `-1` is also what a BUTTON has by
default and a BUTTON's default is `line` — a single sentinel would make `set_border(btn, -1)` mean
"restore the border" when the caller plainly meant "remove it". `DH_BORDER_INHERIT` takes the kind's
default; `DH_BORDER_NONE` draws nothing whatever the kind.
⛔ **Resolved at draw time, never stored at construction** — a widget that captured `dh_theme_line()`
when it was built would keep the old colour across a theme switch. The menu test asserts exactly that
by re-reading under a second palette.

### Added — `DH_FLAG_INERT`: rows the keyboard skips and the mouse misses

A separator that could be selected is a menu that highlights a horizontal line when you press Down;
one that could be hit is a menu that closes on a click that pointed at nothing. `dh_list_select`
refuses an inert row, `dh_list_move_sel` steps **over** it in the direction of travel, and
`dh_list_index_at` returns -1 on it rather than the neighbouring row.
⚠ Additive: no widget that exists today sets the bit, so every shipped LIST is unchanged.
⚠ The step scan is capped by the row count and reverses at an edge, so a menu whose last row is a
separator does not trap the cursor and a menu of only separators terminates rather than spinning.

### Added — `DH_FLAG_SCRIM`: a real translucent backdrop

⭐⭐ **A modal backdrop that genuinely dims, via sadish 0.5.3 and rupa 0.1.6.**

⚠ **THIS SHIPPED AS A SCANLINE DITHER FOR ABOUT AN HOUR, AND THE REASON IS WORTH KEEPING.** sadish
had no fill that read its destination — every span writer stored four bytes per pixel and never
loaded — and `sd_alpha_of` maps a 0 alpha byte to **opaque**, so `sd_rgba(0,0,0,128)` handed to a
fill painted **solid black**. The three honest options were an opaque panel (hides rather than dims),
a hand-written coverage buffer through `sd_canvas_blit` (bypasses the clip stack and allocates a
screenful per frame), or 50 % coverage at scanline granularity. The dither shipped, and this
CHANGELOG called it a limit.

⛔ **IT WAS NOT A LIMIT. IT WAS TWO UNFINISHED REPOS THIS STACK OWNS.** `sd_fill_rect_blend`
(**sadish 0.5.3**) is a fill that composites source-over; `scrim` / `scrim_a` (**rupa 0.1.6**) are the
palette's own answer to how far the page recedes. Both were a short change away. The dither is gone.

⛔ **The colour and the alpha both come from the theme, and they are not interchangeable**: the dark
grounds dim with the void at **70 %**, the light grounds with their own **ink at 40 %**. The void at
70 % over rice paper would black the page out rather than let it recede — which is exactly why this
is a per-theme token and not one number chosen in the toolkit. `overlay_test` asserts the asymmetry,
so if the two ever equalise one of the palettes is wrong.
⚠ The rect is intersected with dhancha's clip **by hand** before the call: `sd_fill_rect_blend` is a
sadish primitive and knows nothing about the clip stack.

### Added — `src/menu.cyr` (4 functions) and `src/overlay.cyr` (5)

`dh_menu_new` / `_item` / `_sep` / `_pref_h`; `dh_overlay_new`, `dh_sheet_new`,
`dh_place_at_point`, `dh_place_pinned`, plus `DhPin`.

⛔ **A menu's index space IS the LIST's child index space.** There is deliberately no second index —
two index spaces is how a click lands on a different item than the one under the cursor.
⛔ **`dh_menu_pref_h` sums the children** rather than calling `dh_list_content_h`, which assumes
uniform rows and is wrong by the separator's extra height for every separator present.
⛔ **A separator's height is set AFTER `dh_list_add`**, and that ordering is the whole function:
`dh_list_add` stamps the list's row height onto every child it takes, so a separator sized before the
add is silently resized to a full row. Found by the test, not by reading.
⚠ **Placement FLIPS, it does not slide.** A menu that slid to fit would sit under the pointer that
opened it, so the first thing the operator sees is their own cursor on an item they did not choose.
Order is flip → clamp → shrink, and a shrink is **reported** (`DHANCHA_ERR_BAD_ARG`) while still
writing a usable rect — `dh_progress_set`'s discipline, not `dh_list_select`'s.
⚠ `DH_PIN_BOTTOM` is full-bleed and always leaves a strip of layer showing above the panel; that
strip is what the scrim is drawn on, and a sheet covering its own scrim is a screen with no way to
say what it is covering.
⚠ **No radius, no shadow — YET, and these are the same shape of unfinished work the scrim was.**
`rupa_theme_radius` is published and dhancha has never read it; sadish has no rounded-rect or shadow
primitive. The canvas draws 14 px corners and a 40 px shadow. ⛔ **Do not call these limits** — they
are a `sd_fill_round_rect` in sadish and one read in dhancha away, in repos this stack owns. Recorded
as the next two items rather than as constraints.

### ⭐⭐ Modality: dhancha holds nothing, and the TREE is the state

Nothing named `modal` was added, and that is the design rather than an omission. **A full-window
overlay layer is the last sibling, so it wins every hit the popup does not take** — the page beneath
becomes genuinely unreachable for exactly as long as the layer is in the tree. An app reads
"hit == the layer" as *clicked outside*, and a menu that should not be modal simply sizes its layer
to the popup instead of the window.

⛔ **A `_dh_modal` widget pointer would have died at `dh_frame_begin`** — the identical failure to
0.9.21's drag, where `DRAG_START` fired and nothing else could. Refused for that reason, and
`dh_menu_open` / `_close` / `dh_sheet_show` refused with it: each would retain "which popup is open".
⚠ **Modality gating inside `dh_dispatch` is a real gap and the wrong release** — it is a behaviour
change to shipped routing with **no consumer in this repo's orbit to verify it against**, because
crab bypasses dispatch entirely. Deferred deliberately.

### Changed — dependencies: sadish 0.5.2 → **0.5.3**, rupa 0.1.5 → **0.1.6**

Both cut for this release: sadish for `sd_fill_rect_blend`, rupa for the `scrim` token. ⚠ A `path`
override was added for **sadish** for the same reason rupa already had one — without it dhancha can
only build against a published tag, and a local sadish fix cannot be exercised until it is pushed.
⛔ `path` wins over `tag`, so a green local build is **not** evidence the declared tags resolve.

### Changed — `DH_WIDGET_SIZE` 264 → 288 (`DH_W_OFF_X`/`_OFF_Y`/`_BORDER`)

⛔ Same blast radius as 0.9.22, one release later: a consumer with a **fixed-size** arena now spills
to the global allocator, and `dh_falloc` degrades to a **leak**, never a null. crab is safe
(`arena_new_growable`). ⭐ `programs/progress_test.cyr`'s literal size pin **fired**, which is exactly
what it is for — it forces a human to confirm the change was meant.
⚠ Also corrected: `programs/arena_test.cyr` read `236 x 264 B = 58,528`. 236 × 264 is **62,304**;
58,528 was 236 × 248, the pre-0.9.22 figure — the multiplicand was updated at 0.9.22 and the product
was not. Now `236 x 288 B = 67,968`.

### Verified

All **nine** `programs/*_test.cyr` pass: event, layout, list, draw, canvas, arena, progress, **menu**,
**overlay**. `fmt --check` clean, `lint` 0 warnings on every touched module, `dist/` regenerated with
`sh scripts/sync-deps-sidecar.sh` after `distlib` (sidecar verified byte-unchanged).

⚠ **Not asserted:** how any of it looks on a real display, and modality under `dh_dispatch`, which is
not implemented.
⛔ **Release order**: **sadish 0.5.3** and **rupa 0.1.6** must be pushed BEFORE this — dhancha now
declares both, and a tag that exists on no remote leaves every consumer unable to resolve dhancha at
all. `path` overrides mask that locally, which is exactly why check 4 exists.

## [0.9.22] - 2026-08-31 — PROGRESS: a bar that can admit it does not know

### Added — `DhWidgetKind.PROGRESS` and `src/progress.cyr`

Three public functions, and that is the whole surface:

| | |
|---|---|
| `dh_progress_new(thickness)` | a bar `thickness` px tall, starting **indeterminate** |
| `dh_progress_set(bar, num, den)` | set fullness from an integer pair; **`den <= 0` = indeterminate** |
| `dh_progress_permille(bar)` | 0..1000, or -1 = indeterminate |

⭐ **Why a kind and not a BOX with a coloured child.** A bar *can* be built from existing parts — a
`BOX` with `bg = line` holding two flex children weighted `done` and `remaining` lands on exactly the
right pixel, because the flex distributor already hands its **last** share the exact remainder. That
was built out and rejected: the **app** would then be naming `dh_theme_accent()` itself, which crab's
ADR 0001 forbids outright, and every app that hand-rolls a bar picks its own track colour — the same
three-implementations-of-one-thing that made `LIST` a kind. A kind also costs one widget per bar
instead of three, and it is the only form that can express indeterminate at all.

⛔ **INDETERMINATE IS NOT A CONVENIENCE.** Callers really do have no denominator: crab's size array
carries **-2 (pending)** and **-1 (unstattable)** as distinct first-class values and refuses to
conflate them; a rename moves zero bytes; a recursive delete has no byte total at all, only a count
discovered while walking. A determinate-only bar forces those callers to invent a denominator — and
a bar reading 40 % because someone guessed is strictly worse than one that admits it does not know.
It paints in **`held`**, rupa's own token for "pending / sandbox / held", so the bar says *pending*
in the palette's vocabulary rather than in a colour dhancha invented. ⭐ That also puts `held` to
work: rupa published it and 0.9.20 bound it with nothing in the toolkit using it.

⚠ **Permille, not percent, and multiply before dividing.** Percent is one step per 3 px on a 300 px
bar, visibly steppy; and `num * (1000 / den)` written the other way round truncates to **zero** for
every value below `den`, so a bar would sit at 0 until the final chunk. `num` is clamped to `den`
first, so the product cannot overflow below nine petabytes.

⚠ **Out-of-range is CLAMPED and REPORTED, which is the opposite of `dh_list_select`.** Refusing is
right for a selection — naming row 12 of a 4-row list is a bug, and quietly handing back row 3 hides
it behind a plausible highlight. A transfer is not that case: a size stat taken before a copy can
legitimately disagree with the bytes written, and a bar frozen at its last value while the operation
is visibly running is worse than one pinned at full. So the **display never lies** and the **caller
is still told** (`DHANCHA_ERR_BAD_ARG`).

⚠ **The bar carries no text, deliberately.** One centred "68 %" straddling the fill edge cannot be
legible in a single ink — `on-accent` over the track and plain `ink` over the fill both fall near
**1.3:1** on the dark grounds. Put the percentage in a sibling label. A text set on a bar is still
drawn, on top of it, and inherits that problem.

### Changed — `DH_WIDGET_SIZE` 256 → 264 (`DH_W_FILL` at +256)

⛔ **This changes the per-widget footprint for every consumer.** A consumer with a **fixed-size**
arena sized against the old footprint now spills to the global allocator — and `dh_falloc` degrades
to a **leak**, never to a null, so it passes every functional test and surfaces only in an
`alloc_used()` convergence check. **crab is safe** (`arena_new_growable`, which chains); check any
other consumer before adopting. Cost to crab: ~236 widgets × 8 B ≈ **1,888 B** of additional arena
high-water mark per frame (+3.1 %) — rewound memory, not a leak.

⛔ **Seeded to -1, not 0**, for the same reason as `DH_W_SEL`: 0 is a *valid* fill, so a zeroed field
would make every bar claim a real 0 % rather than admit it had not been told. Under the frame arena
the memory is **recycled**, so an unseeded field carries a plausible stale permille, not an obvious
zero.

⚠ **The struct-layout header comment said "144 bytes, 18 u64 slots"** while the field list below it
already ran past +168 — it contradicted itself and understated the record by 112 bytes, which is
exactly how a reader sizing a new field picks a colliding offset. Corrected, along with the
per-frame figure in `widget.cyr` and `programs/arena_test.cyr` (248 B → 264 B, already one field
stale before this change).

### Verified — `programs/progress_test.cyr`, and ten mutations that must break it

The pixel checks count rather than probe, so no glyph bitmap has to be right for them to be exact.

1. clamp removed · 2. `w * (p / 1000)` instead of `w * p / 1000` · 3. `DH_W_FILL` seeded to 0 ·
4. indeterminate collapsed to an empty track · 5. `dh_theme_accent()` replaced with the mockup's
literal · 6. the draw arm moved after the text draw · 7. `dh_fill_rect_clip` → `sd_fill_rect` ·
8. `PROGRESS` made focusable · 9. `dh_falloc` → `alloc` · 10. `DH_WIDGET_SIZE` left at 256.
**Each one fails the suite.**

⭐ **The theme check is the 0.9.20 scar made a gate.** A hardcoded colour lifted from a mockup passes
every other pixel check, because they all read `dh_theme_*` too. Only re-rendering under a second
palette catches it, so the suite renders at `mudra-dark` and again at `shanta-light` and asserts the
fill followed — plus that the two palettes' accents actually differ, or the check proves nothing.

### ⛔ Not asserted, and said plainly rather than implied

- **Fill/track legibility.** A 3:1 floor on `accent`/`line` would **fail against the shipped
  palette** on both light grounds (~2.37 and ~1.88 by rupa's own approximation, which reads high).
  Asserting it here would be asserting a bug. The suite asserts token **identity** — the fill *is*
  `accent`, the track *is* `line` — and the number is recorded here as an upstream **rupa** ask.
- **"The bar carries no `on-accent` pixels."** Unwritable in either direction: `on_accent == bg` on
  both dark grounds and `on_accent == ink` on both light ones, so the scan finds background on dark
  and the sibling label's glyphs on light. Same class as the trap crab's `render_test.cyr` records.
- **Determinate vs indeterminate as a *contrast* claim.** `accent`/`held` measures 1.34–1.55: the two
  states differ by **hue**, not luminance, and rupa has no hue metric. Pixel identity carries it.
- **The `DH_WIDGET_SIZE` bump is only weakly covered.** With the size left at 256 the write lands on
  the next widget's `DH_W_ID` — silent corruption in a bump allocator with no guard pages, not a
  fault. The literal pin and the two-bar check catch the gross cases; neither is a memory-safety
  proof.
- **How it looks on a real display.** Nothing here blits to a framebuffer.

### Reported by / for

crab's M4 **transfer tray**. ⛔ **And the widget was never the real gate** — crab's roadmap records
the tray as "gated on a dhancha PROGRESS widget", which sends the work to the wrong repo. crab's
`crab_fs_copy` runs its whole read/write loop **synchronously inside the keypress branch**, so the
event loop draws no frames while it executes: a bar dropped into crab today renders once at 0 %,
never repaints, and vanishes. The real work is crab-side — stepping the copy off the idle tick that
already drives `crab_stat_batch`. This widget is necessary and not sufficient.

## [0.9.21] - 2026-08-30 — drag stops half-working under a frame arena

### Fixed — `DRAG_START` fired where `DRAG_END` never could

⛔⛔ **dhancha's drag API and its frame-arena API are mutually exclusive, and until now the failure
was silent and one-sided.** A drag is inherently multi-frame — press, one or more moves, release —
and its source is held as a raw widget pointer in `_dh_drag_src`. `dh_frame_begin` clears that
pointer on **every** frame, and it must: after `arena_reset` it addresses memory the arena is about
to hand out again. So with a frame arena installed, a drag begun on one frame had no source by the
next pointer event.

The symptom was the worst possible shape: **`DRAG_START` was delivered exactly as documented, and
`DRAG_MOVE` / `DRAG_DROP` / `DRAG_END` never arrived.** An app that set a "dragging" flag on START
was never told the drag ended, and the first event arriving correctly is what made it hard to
diagnose — a capability that half-works reads as an app bug, not a toolkit one.

⇒ **`dh_drag_progress` now refuses to begin a drag it cannot finish.** Under a frame arena, a press
on a draggable widget is simply a **click**: no `DRAG_START`, and `ACTIVATE` still synthesizes on
release — the behaviour the widget had before it was marked draggable. Nothing half-fires.

### Added — `dh_drag_available()`

The capability, made callable: `1` when drags can complete, `0` when a frame arena is installed.
⚠ **This is a capability question, not a policy one.** The 0.9.15 note on `dh_frame_begin` already
said cross-frame widget identity and a per-frame arena are exclusive *by construction*; drag **is**
cross-frame widget identity, so it was always on the wrong side of that line. This makes the
consequence observable up front instead of leaving it to be discovered at the drop that never came.
That note now names drag explicitly rather than leaving the reader to derive it.

⚠ **A fuller fix was considered and deliberately not built.** Drag could survive a rewind if identity
were an app-supplied opaque payload re-resolved against the current tree each frame, rather than a
pointer. That is a real API and it has **no consumer**: `dh_frame_begin` is a no-op without an arena,
so the defect only reaches apps using both — and dhancha's own position is that you pick one.
Building a speculative API to serve nobody is how a toolkit grows surface it cannot test.

### Reported by

crab **0.7.1**, the first client to want both APIs — and the client the frame arena was built for
(0.9.13–0.9.15). crab's M4 *drag between panes* is what surfaced it; crab already tracks its own
`(pane, row)` model rather than widget pointers, for this same reason, under a standing ruling from
2026-08-27 that it does not use `dh_dispatch` at all.

### Changed — toolchain pin 6.5.35 → 6.5.36

Matches crab, which moved at its own 0.7.1. `lib/` re-vendored by `cyrius lib sync`.

### Verified

All six `programs/*_test.cyr` pass on 6.5.36 — event (routing, hover, activate, tab, capture,
drag-drop, clip, refusal, motion), layout, list, draw, canvas, arena.
⭐ **The new behaviour is mutation-proven**: removing the guard, and making `dh_drag_available`
ignore the arena, each fail `event_test`.
⛔ **`cyrius distlib` REGENERATES `dist/dhancha.deps` WRONGLY AND IT BREAKS EVERY CONSUMER.** Raw
distlib emits `kashi_font_data` as a stdlib leaf; it is a **vendored** module, so `cyrius deps` then
fails in every downstream repo with *"dep dhancha requires 'kashi_font_data' but it is not in the
cyrius stdlib"*. crab's build broke exactly this way during this change. ⇒ **After any `distlib`,
run `sh scripts/sync-deps-sidecar.sh`** to restore the sidecar. The file's own header says so, and
setu carries the same defect in the other direction
(`docs/development/issues/2026-08-07-distlib-deps-sidecar-under-reports.md`).

⚠ The new sub-test pins `g_dmove` at **3, not 2** — sub-test Q above it drags over a non-target and
emits a `DRAG_MOVE` it never asserts, so the running total is already 3. Pinning the wrong baseline
there would have read as "the guard failed" when the guard was working.

## [0.9.20] - 2026-08-28 — real columns, and the selected row's text survives its own highlight

### Added — COLUMNS: a shared width spec so a header and its rows line up (`src/table.cyr`)

dhancha could already draw a row of cells — a `BOX_H` of fixed-width labels lays out fine on its own.
What it could **not** do is guarantee that the header and every row agree on where column 2 starts.
Rows laid out independently drift the moment one cell's content changes, and a table whose columns
drift is worse than no columns: the reader trusts the alignment to say which value belongs to which
heading.

- **`dh_cols_new(n)` / `dh_cols_set_width` / `dh_cols_width` / `dh_cols_count` /
  `dh_cols_fixed_total`** — one spec, read by the header and by every row. Up to 4 columns.
- **`dh_table_row(spec)` / `dh_table_cell(row, spec, i, text)` / `dh_table_header(spec)`** — rows are
  ordinary `BOX_H` widgets and cells ordinary labels; `table.cyr` owns no pixels, like `list.cyr`.
- **A 0-width column takes the remainder** (flex 1), so a caller need not know the container's pixel
  width at build time — which for a resizable pane it does not.
- **The header is drawn in the theme's secondary ink.** ⛔ A header that looks like a row is a bug,
  not a style choice: the first line of a file list reading as a file is the misreading a header
  exists to prevent.
- ⛔ **Fixed widths, not content-measured.** Measuring the widest cell needs every row's text before
  the first row can be placed — a second full pass over a directory that may hold thousands of
  entries — and it makes column geometry depend on what is on screen, so scrolling would shift the
  columns. Auto-sizing is a real feature; it is not this one.

### Added — per-widget text colour

- **`DH_W_FG` (offset 248, `DH_WIDGET_SIZE` 248 → 256)**, `dh_widget_set_fg` / `dh_widget_fg`.
  `-1` inherits, which is what every widget did unconditionally before. Appended, so every existing
  offset is unchanged.
- ⛔ **It does NOT outrank the selection highlight.** A cell's colour is a *preference*; on-accent on
  a selected row is a *legibility guarantee*. Without that precedence a table could set a column's
  colour and make the selected row unreadable again — the exact defect fixed below.

### Fixed — the highlight was erasing the row it highlighted

`dh_draw_list_selection` fills the focused selection with `accent`, and every row's label was then
drawn in the theme's primary `ink`. On MUDRA dark that is `0xE7E9EF` on `0x00E5FF` — a contrast ratio
of **1.27:1**. The one row the operator is looking at was the one row that could not be read.

- **`dh_theme_on_accent()`** — binds rupa 0.1.5's new `on-accent` token (the ink to use *on* an
  accent fill).
- **`dh_draw_widget_ink` / `dh_draw_text_ink`** carry a text colour down the widget tree; the focused
  list's selected row gets `on-accent`, and it propagates to that row's own children (a row is not
  always a leaf).
- ⚠ **`dh_draw_widget` and `dh_draw_text` keep their existing signatures** and default to
  `dh_theme_ink()`. puka calls `dh_draw_widget` directly, as do dhancha's test programs.
- ⚠ **Gated on focus, exactly as the fill is.** An unfocused list fills its selection with `line`
  instead, where normal ink reads fine — so the two cannot drift apart.

### Fixed — the scalable-font path ignored the theme entirely

`dh_draw_text`'s rekha branch (`font != 0`) blitted **hardcoded `sd_rgb(255, 255, 255)`**. White
glyphs on MUDRA light's `0xFBF8F0` paper is white-on-white: that path was unreadable on both light
grounds and had been since it was written. The bitmap path (`font == 0`, what everything actually
ships with) always honoured the theme, which is why nothing caught it. It now uses the same `ink`.

### Added — the theme binding is complete

- **`dh_theme_faint()`** and **`dh_theme_held()`**. rupa published both and dhancha never bound
  them, so a consumer wanting either had to reach past the toolkit into rupa directly — the coupling
  `theme.cyr` exists to prevent.

### Changed

- **`[deps.rupa]` 0.1.4 → 0.1.5**.

### Testing

- `programs/list_test.cyr` gains a pixel test: the focused+selected row's glyphs are `on-accent` and
  **none** are plain ink, while an unselected row in the same render is the reverse. ⛔ That control
  row is what makes the assertion mean something — a build that drew *every* label in on-accent
  would pass without it.
- ⚠ The oracle **counts** glyph pixels rather than probing one coordinate, so it does not depend on
  the exact bitmap of a CP437 glyph.
- ⚠ Expected values are bare `0xRRGGBB`: glyph pixels really are stored with alpha `0xFF`, but
  `sd_surface_pixel_at` rebuilds its answer from b/g/r and drops the alpha byte.
- Mutation-proven five ways: the swap reverted (2 failed checks), applied to every row (4), not
  gated on focus (2), `dh_draw_text` ignoring its ink parameter (2), and `on_accent` bound to rupa's
  `ink` token (4).
- **`programs/table_test.cyr`** — a new RUN suite. ⭐ The claim under test is **alignment**, so the
  checks are on laid-out **bounds**, not on the spec's accessors: a spec that stored the right
  numbers and laid out wrongly would pass an accessor-only test and still be useless. Two rows of
  very different content length must put SIZE and MODIFIED at the same x as the header.
- Mutation-proven four ways: cells ignoring the spec width (5 failed checks), the header not muted
  (1), a cell's own fg defeating the selection highlight (2), and out-of-range width writes accepted
  (1).
- All 12 RUN suites pass; puka builds unchanged against the new toolkit.

## [0.9.18] - 2026-08-27 — `POINTER_SCROLL`: the wheel reaches apps

### Added

- **`POINTER_SCROLL` (`DhEventKind` 14)** — `a` = signed wheel delta, **positive = wheel-up** (away
  from the user). Mapped from setu's `SETU_INPUT_PTR_SCROLL` (kind 12, setu 0.8.8).

⛔ **NOT a `POINTER_BTN` with a magic button code.** X11 spends buttons 4/5 on wheel detents; copying
that would make `POINTER_BTN`'s `a` mean two different things and turn a scroll into a click in every
consumer that range-checks buttons rather than enumerating them.

⚠ **No position, deliberately.** setu carries id + delta only. The pointer is wherever the last
`POINTER_MOVE` left it, and `dh_dispatch` already tracks that in `_dh_ptr_x`/`_dh_ptr_y` — the same
reason `POINTER_BTN` carries no coordinates either.

⚠ **The whole chain has to be present for this to fire**: agnos >= 1.56.49 reads the wheel byte,
bhumi >= 1.4.3 carries it, setu >= 0.8.8 defines the kind, and the compositor must send it.

### Changed

- **`[deps.setu]` gains `path = "../setu"`.** Without it dhancha can only build against a published
  setu tag, so a new protocol kind cannot be mapped until it is pushed. ⛔ `path` WINS over `tag`, so
  a green local build is not evidence the declared graph resolves — re-verify against setu's VERSION
  at every cut.

### Testing

`poll_test` gains 7 checks: the kind maps, the sign survives (a wheel-down arriving as a large
positive would scroll a list to its end), it is not confusable with `POINTER_BTN`, and it does not
displace input already queued ahead of it.

## [0.9.17] - 2026-08-27 — `dh_surface_resize`: the entry point `WINDOW_CONFIGURE` has waited five releases for

### Added — `dh_surface_resize(surf, w, h)`

`SETU_CONFIGURE` has reached apps as `WINDOW_CONFIGURE` since **0.9.12**, and **no client could act on
it**: a `DhSurface`'s `w`/`h` were fixed at construction with no way to change them. A client that
ignores the ask does not crash — it **freezes at its old extent** while the compositor clamps or
refuses every blit. This is the missing half.

Returns `DHANCHA_OK`, or `DHANCHA_ERR_NO_SURFACE` / the new `DHANCHA_ERR_BAD_ARG` for a degenerate
extent. ⚠ Resizing to the size the surface already has is a **no-op** — a compositor is free to
re-send a CONFIGURE with the current size, and treating that as a change would discard a render target
and a pixel buffer for nothing, every time.

### Fixed — a latent buffer overflow that 0.9.13 created and nothing could reach until now

`dh_surface_pixels` allocates `w*h*4` **on first ask** and caches it (0.9.13). With `w`/`h` immutable
that was safe by construction. The moment a surface can grow, a cached buffer sized for the **old**
extent would be handed to a caller writing the **new** one — a silent heap overflow into whatever the
bump allocator placed after it, in an allocator with no `free()`.

⇒ `dh_surface_resize` **drops the pixel cache**; the next `dh_surface_pixels` re-allocates at the new
size. The old buffer is abandoned rather than freed — there is nothing to free it with — so a resize
costs one screenful once, which is the right trade against handing back a short one.

⚠ **This is the shape of hazard a lazy cache creates: it was correct when written and became wrong
because something else became possible.** It was found by asking what resize would touch, not by a
failure.

### Changed — 0.9.14's dimension check is now LIVE

`dh_surface_render` has compared its cached target's dimensions against the surface's since 0.9.14.
That branch was **unreachable**, documented as such, and *measured* as such — deleting it did not fail
`draw_test`. Its ⚠ said "when `dh_surface_resize` lands, it makes this branch live — add the test
then." It landed, and `draw_test` now pins it.

⇒ The render target is deliberately **not** dropped by `dh_surface_resize`: the existing check is the
mechanism, rather than a second invalidation site that can drift from it.

### Added — `DHANCHA_ERR_BAD_ARG` (6)

A well-formed call carrying an out-of-range value. Folding a degenerate extent into `_NO_SURFACE`
would tell a caller to check its handle when the handle was fine.

### Testing

`draw_test` gains 20 checks: the resize itself, the target re-made at the new extent **and still
reused after it**, the dropped pixel cache, every refusal, and the same-extent no-op.

⭐ **Mutation-verified, four ways**, each failing: dropping the pixel-cache invalidation (1 check);
deleting the now-live dimension check (3); removing the same-extent no-op (1); accepting a degenerate
size (5).

## [0.9.16] - 2026-08-27 — an idle poll allocates nothing

### Fixed — `dh_setu_poll_event` allocated 80 B before it knew whether anything was pending

It opened with `setu_msg_new()` — an 80-byte `alloc` — and only then asked the client whether a frame
was there. `lib/alloc.cyr` has **no `free()`**, so an idle desktop grew the heap once per wakeup
forever, and a client repainting without input grew it at the repaint rate: **~4.8 KB/s at 60 Hz**,
permanently.

⭐ **This was the last unbounded per-cycle allocation in the render/input loop.** 0.9.13–0.9.15 took a
rendered frame to zero bytes; this is the other half. With both, the loop allocates **nothing** in
steady state — which is what makes a self-repainting element (an idle animation, a transfer progress
bar, an index counter) affordable rather than a slow leak.

The message is pure scratch: `setu_client_poll_input` fills it and `dh_setu_map_input` reads it to
build a **separate** `DhEvent`, so one per process is enough. `dh_setu_msg_scratch()` hands out that
buffer, zeroed. `dh_setu_read_event` uses it too.

⚠ **NOT on the frame arena, and that is the trap worth naming.** Routing it through `dh_falloc` would
be wrong: polling happens in the event loop, `dh_frame_begin` rewinds the arena inside the caller's
render, and the scratch would be freed out from under a loop still using it. Per-frame and per-poll
are different lifetimes.

⚠ An **event** still allocates — `dh_event_new` is 56 B per real event, which is per-input, not
per-cycle. Only the idle path is free.

### Testing

`poll_test` gains 8 checks: 200 idle polls moving the global heap by **exactly 0 bytes**, a
non-vacuity arm proving a client with frames still costs something, and the CONFIGURE→CLOSE sequence
across the shared buffer.

⚠ **Warm-up is load-bearing in that measurement** — the scratch and the client's inbuf are both
allocated on first use, so measuring from a cold client reports their one-time cost as a per-poll one.

⛔ **The zeroing of the reused scratch is UNEXERCISED DEFENCE, and the test says so rather than
implying coverage.** Removing it leaves `poll_test` green: `dh_setu_map_input` maps `SETU_CLOSE` with
a literal `a = 0`, and every kind that reads an arg has it guaranteed by `setu_decode`'s argc-vs-kind
check. Measured, not assumed. It is kept because it removes a dependency on that validation staying
correct, for ten stores.

## [0.9.15] - 2026-08-27 — a per-frame arena: an immediate-mode toolkit that stops leaking a tree a frame

### Added — `dh_frame_arena_set` / `dh_frame_begin` / `dh_falloc`

dhancha is immediate-mode: an app rebuilds its widget tree every frame. The allocator underneath
(`lib/alloc.cyr`) is a bump allocator with **no `free()`**, and `alloc_reset` rewinds the *whole*
arena — taking the caller's long-lived objects with it — so until now **every frame's tree was
retained for the life of the process**. Measured against crab at 380x220 with 114 entries per pane:
**~236 widgets x 248 B = 58,528 B per frame**, permanently, plus layout's measure scratch.

An app now supplies an arena and dhancha routes its per-frame allocations onto it:

```
var a = arena_new_growable(262144);
dh_frame_arena_set(a);
while (running) {
    dh_frame_begin();          # rewind the arena AND drop dhancha's retained widget pointers
    ... build the tree, lay out, render ...
}
```

⭐ **The gate is CONVERGENCE, not "it uses an arena".** `arena_reset` on a GROW arena rewinds to the
first chunk and **keeps the chain**, so a render loop settles at its high-water mark and then costs
the global allocator **nothing at all**. `programs/arena_test.cyr` asserts exactly that: 20 identical
frames, then 10 larger ones, must each move `alloc_used()` by **0**.

⛔ **WHAT IS ROUTED IS A SAFETY BOUNDARY, NOT A COMPLETENESS ONE.** dhancha calls `alloc()` at 19
sites and only the per-frame ones moved — `dh_widget_new` and layout's measure scratch, both of which
die with the frame by construction. **Not** routed: `dh_surface_new` and its pixels, the setu client's
shared buffer, event records and queues, textinput text buffers, canvas surfaces, error records.
Every one of those outlives a frame and a caller holds pointers to them across resets. Routing
`dh_surface_new` in particular would free a consumer's session surface out from under it on the first
rewind — and the bump allocator would then hand that memory back out, so it would corrupt silently
rather than fault.

⛔ **`dh_frame_begin` DOES TWO THINGS AND THEY CANNOT BE SEPARATED.** `_dh_focus`, `_dh_hover`,
`_dh_press` and `_dh_drag_src` are raw widget pointers held across calls. After a rewind they address
memory the arena is about to hand out again, so `dh_focus_within` would walk recycled parent links and
answer confidently about a widget that no longer exists — with no fault to say so. ⇒ **Do not call
`arena_reset` on a frame arena directly.**
⚠ It follows that an app using a frame arena **must re-establish focus every frame**. Cross-frame
widget identity and a per-frame arena are mutually exclusive by construction, not by policy.

⚠ **Exhaustion degrades to a leak, never to a null deref.** `dh_falloc` falls back to the global
allocator when the arena refuses. The stdlib's own arena notes diagnose why that matters: a 0 from
`arena_alloc` is indistinguishable from a valid pointer and faults several layers away, so adopting
the feature would otherwise make the failure *worse and quieter*. Prefer `arena_new_growable`, which
chains a chunk and never reaches the fallback.

⭐ **Opt-in, and the default is byte-for-byte the old behaviour.** With no arena set, `dh_falloc` is
`alloc` and `dh_frame_begin` is a no-op.

### Testing

New `programs/arena_test.cyr` — 20 checks across six groups: the unchanged default, widgets actually
landing in the arena, `dh_frame_begin` doing both halves, global-heap convergence over 20 frames and
again over 10 larger ones, and unsetting restoring the old behaviour exactly.

⭐ **Mutation-verified, five ways**, each failing: `dh_widget_new` back on `alloc`; `dh_frame_begin`
skipping `dh_reset_input`; `dh_frame_begin` skipping `arena_reset`; layout scratch back on `alloc`;
`dh_falloc` ignoring the arena.

⚠ The suite asserts the **pre-arena baseline too** — two arena-less frames must each cost the global
heap something. Without that, every saving below it would be measured against nothing.

## [0.9.14] - 2026-08-26 — `dh_surface_render` reuses its render target

### Changed — the returned `SdSurface` is owned by the `DhSurface` and reused across calls

⛔ **THIS IS A CONTRACT CHANGE.** Until 0.9.13 every `dh_surface_render` allocated a brand-new
`sd_surface_new(w, h)`, so two renders of the same `DhSurface` produced two independent images. They
are now **the same object**: a caller holding an earlier render sees it overwritten by the next one.
A caller that genuinely wants two images at once must render into **two `DhSurface`s** — which is
strictly clearer than the old behaviour, where the aliasing question was invisible because the answer
was always "no", and always cost a full-size buffer to say so.

⚠ **Why it is worth a contract change.** `lib/alloc.cyr` is a bump allocator with **no `free()`**, so
the per-call allocation was never transient — it was retained for the life of the process, every
frame, forever. Measured against crab at 380x220: **334,432 B per frame**, which after 0.9.13's fix
was **81 % of the entire frame cost**. An immediate-mode toolkit that cannot repaint without leaking a
screenful cannot host an animation, a progress bar or a clock.

`DhSurface` grows **40 → 48 bytes** for the cached target (`DH_S_SDS` at +40). Reuse is
pixel-identical because `sd_clear` fills every pixel of the surface before the tree is drawn; if that
ever stops being true, reuse stops being safe, and `draw_test` now says so.

### Fixed — `dh_surface_render` dereferenced a failed allocation

The old body passed `sd_surface_new`'s result straight into `sd_clear` with no check, so an OOM there
dereferenced 0 instead of returning it. It now returns 0, which the documented contract already
promised for a bad surface.

### Testing

`draw_test` gains 10 checks pinning both halves of the new contract: the **identity** (a second render
returns the same object; two `DhSurface`s still return two) and the **equivalence** (a frame rendered,
overwritten, and rendered again is pixel-identical, with no residue).

⛔ **The first draft of the residue check could not fail, and mutation testing is what caught it.**
Every tree it rendered painted its root across the full surface, so deleting `sd_clear` outright left
the suite green. The check now renders a root that paints nothing (`bg = -1`) above a short child and
reads a pixel below it, where residue from the previous frame is the only thing that could appear.
Mutation-verified: reverting to per-call allocation fails, deleting `sd_clear` fails, and sharing one
target across all surfaces fails.

⚠ **One branch is unexercised and is documented as such**: the cached target's dimension check cannot
be reached, because there is no `dh_surface_resize` and a `DhSurface`'s `w`/`h` are immutable after
construction. Deleting it does **not** fail the suite — measured, not assumed. It is kept so that the
entry point `WINDOW_CONFIGURE` implies cannot land without the cache already being correct.

## [0.9.13] - 2026-08-26 — a DhSurface no longer carries a pixel buffer nothing reads

### Fixed — `dh_surface_new` allocated a full-size pixel buffer that was never written and never read

`dh_surface_new` did `alloc(40)` for the struct and then `alloc(w * h * 4)` for a pixel buffer stored
at `DH_S_PIXELS`. **`dh_surface_render` ignores that buffer entirely** — it allocates its own
`sd_surface_new(w, h)` and draws the widget tree into that. Nothing in dhancha, none of its
`programs/`, and no consumer in the stack ever wrote or read the field.

⛔ **The allocator underneath has no `free()`.** `lib/alloc.cyr` is a chunk-based bump allocator;
`alloc_reset` rewinds the *whole* arena, so a consumer that builds a surface per frame cannot reclaim
any of it. Every byte a render touches is retained for the life of the process.

⭐ **Measured, against crab 0.5.0 at 380x220 with 114 entries per pane** (the real iron count for `/`,
via a host probe on the production `crab_render`):

| | per frame |
|---|---:|
| before | **746,440 B** |
| after | **412,040 B** |
| saved | **334,400 B — 44.8 %** |

`dh_surface_new(380, 220)` itself goes from **334,440 B to 40 B**.

⚠ **THE FIELD IS DEFERRED, NOT DELETED, AND THAT IS NOT FUSSINESS.** `surface.cyr` ships in
`dist/dhancha.cyr`, so an external caller may hold `dh_surface_pixels`. The accessor now allocates on
first call and caches, so such a caller still receives an owned `w*h*4` buffer and cannot tell the
difference; every caller that does not ask — which is all of dhancha, all of its programs, puka and
crab — pays nothing.

⛔ **And it is NOT the one-line change it looks like.** Simply storing 0 breaks `event_test` S):
`dh_surface_present` returns `DHANCHA_ERR_NO_SURFACE` when pixels are 0 and `DHANCHA_ERR_UNSUPPORTED`
otherwise, so a permanently-zero field silently downgrades 0.9.5's "refuse loudly and diagnosably"
contract to "bad surface". **Mutation-verified**: the naive variant fails `event_test` with exit 1.

⚠ **This is the first of three steps.** The other pixel buffer — `dh_surface_render`'s per-call
`sd_surface_new`, another 334,432 B per frame — and the ~236 widget records per frame are still
unreclaimed. Reusing the render target needs a caller that keeps its `DhSurface` alive across frames,
and crab builds a fresh one inside `crab_render`; that is a separate change on both sides. See crab
`docs/architecture/001-every-frame-allocates-and-nothing-is-freed.md`.

### Testing

All 10 `programs/*_test.cyr` suites pass unchanged (`event_test` included). Mutation-tested: replacing
the deferred accessor with the plain `load64` one fails `event_test`.

## [0.9.12] - 2026-08-18 — WINDOW_CONFIGURE: the compositor may ask a client to resize

### Added — `SETU_CONFIGURE` reaches apps as a `DhEvent`

`SETU_CONFIGURE` (S->C: id, w, h, state) has been in setu's protocol since it was written, with a
constructor and **zero senders and zero handlers on either side**. aethersafha 0.16.8 now sends it;
this maps it to `WINDOW_CONFIGURE` (`a` = width, `b` = height) so a client can act on it.

⛔ **It is an ASK, not a fact.** The compositor cannot resize a client's buffer — the buffer is the
client's, and on agnos a `#86` slot it owns. Until the client re-attaches at the requested size the
compositor clamps or refuses its blit, so a client that ignores this **freezes at its old extent**.
Before 0.16.8 there was neither ask nor clamp: the blit read `win_w x win_h` from a smaller slot and
took a page fault on iron.

⚠ Like `WINDOW_CLOSE`, it survives the non-input drain in `dh_setu_poll_event` — a poll that consumed
it silently would leave the client frozen with no way to learn why.

### Testing

`poll_test` 26 checks. Mutation-tested: unmapping `SETU_CONFIGURE` fails 5.

## [0.9.11] - 2026-08-17 — the toolkit offers both event shapes

### Added — `dh_client_poll_event`, the NON-BLOCKING half

⛔ **Until now `dh_client_next_event` was the only event API and it BLOCKS.** That suits an app whose
display changes only when input arrives. It stalls one that redraws on its own — a file manager
repainting a selection, a terminal draining a pty — so every such consumer reached past the toolkit
to setu. That is precisely how crab ended up with a hand-rolled input loop while using dhancha for
pixels. Operator ruling: *a toolkit should present both styles for downstream users.*

⚠ **It wraps `setu_client_poll_input`, not `setu_poll_input` — a bug fix, not a detail.** setu's own
header says the latter "decodes only the FIRST frame of each recv; coalesced or split frames are
dropped ... kept for API compat", and a dropped tail **loses key-RELEASE events, which sticks keys**.
Any consumer moving off a hand-rolled `setu_poll_input` loop gains that fix by adopting.

⚠ A non-input frame is consumed and the poll CONTINUES rather than returning 0 — returning 0 there
reads as "nothing pending" and stops a caller's drain loop early, stranding buffered frames behind it.

### Fixed — the client layer was missing from `src/lib.cyr`

`setu_client.cyr`, `setu_input.cyr` and `dh_client.cyr` were in `[lib] modules` (the dist fold) and
**not** in the build include chain, so nothing built from `src/lib.cyr` could call `dh_client_*`.
dhancha could not test its own connection surface, and only consumers vendoring `dist/dhancha.cyr`
had it. Same shape as the 0.9.4 defect with the halves reversed.

### Testing

`programs/poll_test.cyr` (14 checks) — no socket needed: `setu_client_poll_input` drains the client's
reassembly buffer before any syscall, so seeding that buffer exercises the real path on a host.
Mutation-tested: stopping the drain on a non-input frame, and wrapping the frame-dropping poll.

⚠ Event accessors in the test are guarded — an unguarded deref made both mutants SIGSEGV before the
suite could report *which* check failed. A crash is a signal; a failure count is a diagnosis.

## [0.9.10] - 2026-08-17 — toolchain pin to 6.5.27

### Changed — `cyrius = "6.5.21"` -> **6.5.27**

Stack-wide sweep so every repo in the desktop stack declares one toolchain. Pins had drifted across
three lines (6.5.5 / 6.5.20 / 6.5.21) while the installed wrapper was 6.5.27, so every build ran with
a drift warning and the declared graph did not describe what was actually compiled.

⚠ **Measured byte-identical**: 6.5.21 and 6.5.27 produce the same artifact for this repo, so the bump carries no codegen risk here. Recorded because a pin that is assumed to be cosmetic is how a real change gets waved through later.

⚠ The vendored `lib/` was re-synced to the 6.5.27 bundled set, which clears the
`./lib/ shadows version-pinned` warning. Tests re-run green after both changes.

## [0.9.9] - 2026-08-17 — CANVAS: the slot an app paints itself

### Added — the "text surface" the roadmap asked for, generalised

M7-A named two containers a desktop needs: *"a file manager needs a LIST/scroll container; a terminal
needs a text surface"*. 0.9.7 shipped the first and not the second, and puka's port is where that
showed: **not every surface decomposes into widgets.** An 80×24 terminal is 1920 cells, each with a
foreground, background, attributes, a wide-glyph spacer flag and a possible cursor. As widgets that
costs more memory than the terminal's scrollback and discards the **dirty-row scanner** that makes a
keystroke echo repaint sixteen scanlines instead of the screen.

`CANVAS` is the answer every real toolkit reaches: give the app a rectangle and let it paint.
`dh_canvas_new(draw_fn, userdata)`; the callback receives `(wgt, sds, clx, cly, clw, clh)`.

⛔ **AND IT IS DELIBERATELY NARROW.** A canvas gets its box and its clip and nothing else — no access
to siblings, no way to widen the clip it was handed. An escape hatch that can reach outside its
rectangle is not a hatch but a hole; the whole value of putting app-drawn content in the tree is that
layout, clipping and hit-testing keep applying to it.

⚠ A canvas entirely outside its clip is **not called at all**, so an expensive renderer is skipped
rather than asked to draw nothing.

### Added — `dh_surface_wrap`: draw into memory the caller owns

An SdSurface header over caller-owned pixels. Nothing is copied, nothing is freed.

⭐ **This is the difference between a port and a regression.** An app with its own present buffer —
puka gets one from `win_present_begin` — would otherwise render the tree into a dhancha-allocated
surface and copy the whole thing across every frame. Adopting the toolkit would have made the app
measurably slower.

⚠ It uses sadish's own `SD_SURFACE_*` constants rather than hardcoded offsets, so a layout change
there is a rebuild here and not a silent mis-write into a caller's framebuffer.

### Fixed — ⛔ raw-pixel painters used WIDTH where they meant STRIDE

`sd_surface_new` makes width == stride, so every painter that conflated them was accidentally correct
— until `dh_surface_wrap` introduced surfaces where they differ. The bitmap-font blit and the RGB24
canvas blit now use `sd_surface_stride`.

⚠ **This one does not fail loudly.** A width-as-stride bug over a padded buffer shears the image
progressively, one row of slip per scanline. It is covered by a wrap test using a 40px image in a
64px-per-row buffer, and by a mutation.

### Added — `dh_canvas_blit_rgb24`, which sets the alpha byte

⛔⛔ **THE ALPHA IS THE POINT OF PUTTING THIS IN THE TOOLKIT.** An RGB24 source has no alpha, so the
obvious pack — `(r << 16) | (g << 8) | b` — leaves byte 3 at **zero**. Harmless while nothing reads
it; under agnos's `gpu_shader_op #92` op 0x01 (premultiplied src-over,
`out = src + dst * (1 - src_a)`) alpha 0 collapses the blend to `out = src + dst`, and the content
renders as an **additive over-bright ghost** rather than opaquely — much harder to notice than a black
rectangle. puka's present path had exactly this defect. This stack has now paid that bill three times
(kashi glyph text, the coverage-blend colour, and puka), which is why the conversion lives here.

⚠ **`sd_surface_pixel_at` documents itself as returning "0x00RRGGBB (alpha dropped)"**, so no test
written against it can ever catch a missing alpha byte. That is sadish's readback contract, not a bug
— but it does mean the one defect that only manifests on iron is invisible to the readback every other
test in this repo uses. `canvas_test` reads the raw 32-bit word instead.

### Testing

`programs/canvas_test.cyr` (37 checks). Mutation-tested: dropping the alpha byte, handing the callback
the un-intersected clip, a blit that ignores its clip, and width-used-as-stride are each caught.

## [0.9.8] - 2026-08-17 — the LIST paints its own selection

### Fixed — ⛔ 0.9.7 OWNED THE SELECTION AND DREW NONE OF IT

`DH_W_SEL` drove scrolling and nothing else. A consumer adopting LIST still had to set a background on
the selected row itself — which is the hand-rolling the container was added to end. **crab found this
the moment it ported**: its panes shed the truncation and the scroll arithmetic and kept
`if (selected) { bg = accent }` completely untouched. A container that owns the selection must own how
the selection LOOKS, or it has taken only half the job.

`dh_draw_list_selection` now paints the selected row: **accent when the list holds focus, the muted
line colour when it does not**.

⛔ **THAT DISTINCTION IS THE POINT, NOT DECORATION.** Two panes both showing an accented row cannot
answer *"which one do my arrow keys drive"* — the single question a two-pane file manager exists to
make obvious. crab, puka and aethersafha's launcher had each written this rule separately.

⚠ Drawn BEFORE the rows, so a row that keeps its own background paints over the highlight. That is
deliberate — a row wanting to stay opaque when selected simply keeps its background — but it is also
the trap for a porting consumer, and crab carries a mutation check for it.

⚠ `dh_focus_within` matches the node **or any descendant**: a list containing a focused row is still
the active list, and a highlight dropping to muted the moment focus entered a row would flicker on
every interaction.

### Added — a LIST takes keyboard focus

`dh_widget_focusable` now accepts `LIST`. Arrow keys have to reach it and Tab has to be able to land on
it; a scrollable list the keyboard cannot enter is a mouse-only control, which is the same class of
failure as painted-but-inert seen from the input side.

### Testing

`list_test` grew to 65 checks. Mutation-tested: always-accent (loses the active-pane distinction),
an unclipped selection (paints past the viewport), and a `dh_focus_within` that ignores descendants
are each caught.

## [0.9.7] - 2026-08-17 — a scrolling list, an editable text field, and a painter that clips

### Fixed — ⛔ THE PAINTER IGNORED BOUNDS THE HIT-TEST HAS ALWAYS ENFORCED

`dh_hit_test` rejects a point outside a widget's rect at **every** level of its recursion, so a child
drawn outside its parent was already un-clickable. `dh_draw_widget` did not clip, so it was still
**visible**. That combination is worse than either half alone: pixels the operator can see that do not
respond, which reads as a working control until it is used.

`dh_draw_widget` now takes a clip box and intersects it with each node's own rect on the way down.
Rect fills clip arithmetically (exact — an axis-aligned rect clipped by one is another rect), borders
draw as four clipped edges rather than through `sd_rect`, the bitmap-font path folds the clip into its
per-pixel bound (so clipping costs nothing per pixel), and the scalable path pushes sadish's clip stack
(v0.4.0) so a glyph straddling the edge is **cut, not dropped**.

⛔ **A SUBTREE WITH NO VISIBLE PIXELS IS NOT VISITED AT ALL.** Culling before recursion is what makes a
10 000-row list cost its viewport rather than its content.

⚠ Applied to **every** container, not just the new LIST. Gating it on the scrolling kind would have left
the same draw/input disagreement everywhere else, which is how it survived this long.

⚠ `dh_widget_contains` is now the single definition of "inside", shared by the hit-test, the clip, and
`dh_list_index_at`. Three subtly different half-open conventions is how a 1px seam ends up dead.

### Added — LIST: the container three apps had already hand-rolled

crab's pane, puka's buffer, and aethersafha's launcher panel were three implementations of "rows, a
highlight, an offset", each with its own bottom-edge bug. `src/list.cyr` is one.

⭐ The scroll offset is applied **at layout time**, not at draw time, so a scrolled row's `x/y` are its
real on-screen coordinates. That is what lets hit-testing keep working with no knowledge of scrolling:
the pointer is compared against the same bounds the painter used. A draw-time-only offset would have
moved the pixels and left the clickable regions behind.

⛔ **`dh_list_max_scroll` clamps at 0.** Content shorter than the viewport yields a *negative* maximum,
and a scroll clamped to a negative maximum scrolls the content up off the top of a list that is not even
full. Every hand-rolled version in the stack had this.

⭐⭐ **`dh_list_scroll_to_sel` does nothing when the row is already visible.** The tempting
`scroll_to(sel * row_h)` snaps the selection to the top on every keypress even when it had not moved
out of view. The rule is: already visible → do not scroll; otherwise move by the least amount that
fits it.

⚠ Out-of-range `dh_list_select` is **refused**, while `dh_list_move_sel` **clamps** — a caller selecting
row 12 of a 4-row list has a bug and should not be handed row 3, but an operator holding Down does not.

⚠ Rows must be fixed-height: a flex row grows to fill the viewport, so a list of them never scrolls.
`dh_list_add` pins `flex = 0` rather than documenting it and hoping.

### Added — TEXTINPUT now actually takes input

Before this release `TEXTINPUT` was a kind and a focusability rule and nothing else. It could be built,
focused, Tab-cycled to and drawn — and could not be typed into, because no buffer existed for a
character to go into.

⭐ The buffer is `DH_W_TEXT`, the **same field a LABEL draws from**, so an edited field renders with no
new painting code and there is one answer to "what does this widget say" rather than a display string
and an edit string that drift.

⛔ **UTF-8 throughout, with a byte-offset caret that steps whole characters.** A caret that steps one
byte lands inside a multi-byte sequence, and the backspace after it leaves a half-encoded byte the
operator cannot delete — the caret can no longer find a boundary either side of it. Surrogates are
refused (they are not scalar values); a full buffer refuses a whole codepoint rather than writing part
of one.

⛔ **The edit step runs AFTER `dh_propagate` and only if the key was not already consumed.** A window
binding Ctrl+S would otherwise get its shortcut *and* type "s" into the focused field: the app sees a
working shortcut, the operator sees junk accumulating, and nothing connects the two.

⚠ The caret draws only on the **focused** field — a caret in every text box says every box is taking
input, which is the one thing the operator uses it to find out.

⚠ `DH_KEY_*` gained the named keys, at **puka's `InputKey` values verbatim** (0x110000+). This enum's
header already promised it is puka's sym space; a toolkit numbering Left as 3 while its input source
sends 0x110003 does not fail loudly, it silently edits text on arrow keys.

### Fixed — `[lib]` module list omitted the new modules

⛔ Same defect the client layer hit in 0.9.4, caught before release this time: `src/list.cyr` and
`src/textinput.cyr` were absent from `[lib] modules`, so `dist/dhancha.cyr` shipped none of the new
API and consumers would have linked against a bundle without it. `cyrius distlib` reports this as an
**undefined-function warning** (`dh_text_char_index`, from surface.cyr's caret call) rather than as an
ordering or omission error, which is a confusing way to learn it.

### Testing

`programs/list_test.cyr` (55 checks) and `programs/textinput_test.cyr` (80 checks), both mutation-tested
— byte-stepping caret, off-by-one capacity, accepted surrogates, swallowed Tab, dropped clip clamp,
negative max scroll, snap-to-top scrolling, unapplied scroll offset, caret drawn unfocused, and the
dispatcher not calling the editor are each caught by at least one check.

⚠ Two of those tests exist because the first version of the suite passed a mutation: the guard that an
app handler beats the field, and the end-to-end path proving the **dispatcher** calls the editor at all.
Every other check calls `dh_text_key` directly and would pass with the field unwired.

## [0.9.6] - 2026-08-17 — per-widget motion, and every override goes through the guards

### Added — a widget carries a motion ASK; rupa decides what it gets

⭐ Implements the consumer half of the operator's ruling: *"compositor grants the motion, apps can
override per-widget, but lets guard against any impossible or highly destructive behaviors."* The
vocabulary lives in **rupa 0.1.3** (`RU_MO_INSTANT/QUICK/CALM/BUSY`); a widget stores a role plus an
optional duration/easing override, and `dh_widget_motion_ms/_ease/_at` resolve it.

⛔ **THE ASK IS STORED, NOT THE ANSWER, AND THAT IS THE ACCESSIBILITY DECISION.** Resolving at set-time
would freeze the reduced-motion switch into every widget at the moment it was created — flipping the
switch later would leave already-built UI still moving. Resolving on READ means every widget follows it
immediately, which is the behaviour someone who turned it on actually needs.

⛔ **NO PATH RETURNS THE RAW ASK.** There is deliberately no `dh_widget_motion_want_ms` — a convenience
getter would be used by accident and would route around the flash-band floor and the reduced-motion
override. `dh_widget_motion_ms` is the only door to a number a caller can animate with, and it calls
rupa's clamp.

⚠ **The easing default is `-1`, not 0.** `RU_EASE_LINEAR` IS 0, so a zeroed field would silently mean
"this widget overrides the easing to linear" and every widget in the tree would lose its role's curve.

⚠ **`dh_widget_motion_at` routes by ROLE, not by the caller's choice**: periodic roles cycle, the rest
run once. A consumer picking `progress` for a BUSY widget would get a spinner that completes and stops,
which reads as the work having finished.

### Changed — `[deps.rupa]` 0.1.2 -> 0.1.3, and it gains a `path` override

Every other dep in this stack carries `git` + `path`; rupa did not, so a local rupa change could not be
built against until pushed — how a burn ends up testing last week's tokens. ⛔ `path` WINS over `tag`.

**Verification** — `event_test` sub-test **T**: defaults, an honoured override, a 10 Hz BUSY ask floored
out of the seizure band, a BUSY widget cycling rather than completing, and reduced-motion overriding a
widget that asked for 400 ms.

## [0.9.5] - 2026-08-17 — two GUI basics that were quietly wrong

### Fixed — `dh_surface_present` returned DHANCHA_OK without presenting anything

⛔⛔ **A SUCCESS CODE FOR WORK IT NEVER DID.** It validated the surface, cleared the dirty flag and
returned `DHANCHA_OK` while sending nothing to the compositor — so an app reaching for the
obviously-named entry point got a blank window and a success code to explain it away.

⭐ **It cannot present, and that is structural, not missing code:** presenting needs a CONNECTION and
the signature takes only a surface. The real entry point is `dh_client_present(c, surf, font)`. It now
returns **`DHANCHA_ERR_UNSUPPORTED`** — refusing diagnosably instead of lying — and no longer clears the
dirty flag, which had been asserting "this has been shown" of a surface that never reached a screen.
⚠ Refused rather than deleted: `surface.cyr` is in the published dist, so an external caller may exist.
Today it gets silence; now it gets a code it can act on.
⚠ Nothing in this repo called it, including dhancha's own programs — which is why the lie survived.

### Fixed — `dh_hit_test` ignored clipping: widgets answered clicks where they are not drawn

⛔ The walk recursed into children **even when the point was outside the parent**, so a child laid out
past its container — anything scrolled, overflowing or oversized — received input at coordinates where
`dh_surface_render` does not draw it. Render clipped; input did not; the two disagreed about where a
widget was. The failure looks like a dead click on the widget you CAN see.
⇒ A point outside a subtree's root is outside every descendant, so the walk now returns immediately —
the correctness fix and a free pruning. Sibling order was already correct (last painted wins).
⚠ This assumes children are clipped to parents, which is what box/flex containment means. A future
overlay/popup that must escape its parent needs its OWN root, not a relaxation here.

### Verification — and why the existing suite could not see either fix

⛔ **All five run-tests passed BEFORE and AFTER both changes**, because every existing sub-test places
children inside their parent and none calls `dh_surface_present`. A behaviour change that leaves the
suite green is one the suite cannot see. `event_test` gains sub-tests **R** (clipping, with a
non-vacuity check that the inside child is still reachable) and **S** (present refuses, and leaves the
surface dirty). **Mutation-tested: reverting both fixes fails event_test with 3 failures.**

## [0.9.4] - 2026-08-16 — the toolkit can reach the compositor on agnos again

### Fixed — `[deps.setu]` 0.7.4 -> **0.8.5**: dhancha had NO agnos transport at all

dhancha delegates its whole client path to setu — `dh_client_connect(path)` → `setu_client_connect(path)`,
`dh_setu_connect` → `setu_connect` — which is the right design and is why this is a dep bump rather than
new code. It pinned **setu 0.7.4**, and puka's changelog records what that means: *"0.7.4 predates the
channel-band cutover and has no agnos arm at all, so `setu_client_connect` returned 0 on agnos with none
of setu's own refusal messages — a silent failure."* Before the bump dhancha's vendored setu had **zero**
`CYRIUS_TARGET_AGNOS` arms; after it, **28**, plus the `AGNOS_CHAN` + `CH_CAPS` floor check.

⛔⛔ **SCOPE, CORRECTED IN DRAFT — THIS FIXES dhancha's OWN AGNOS PROGRAMS, NOT ITS CONSUMERS.**
The first version of this entry said the toolkit "was disconnected from the sovereign desktop" full stop.
**That is wrong, and the measurement that corrects it is one grep:** a consumer resolves its OWN
`[deps.setu]`, so `crab/lib/setu.cyr` is 0.8.5 with 28 agnos arms regardless of what dhancha pins — which
is exactly why crab has been presenting on iron all along. What 0.7.4 actually broke is **this repo's own
`programs/setu_*_probe.cyr` and demos on agnos**, i.e. the means of testing the toolkit against a real
compositor — and it is a landmine for any future consumer that trusts dhancha's declared graph.
⚠ Worth stating because the difference is the whole diagnosis: "the toolkit cannot reach the compositor"
and "the toolkit's own test programs cannot" are different defects with different urgency.

⚠ **HOW IT REGRESSED — a substrate moved and the library was left behind.** 0.7.0 shipped *"a real
dhancha app on the sovereign desktop"* over setu's TCP transport (0.6.3 adapted to it). That transport
was then retired as the wrong primitive for local display IPC and replaced by the agnos channel band
`#97`, where the compositor mints a channel and endows an end at spawn. setu came across; dhancha did
not, and the toolkit's silence looked exactly like "not wired up yet".

⛔ **THE CONSEQUENCE WAS AN ARCHITECTURE INVERSION.** With no working client, every windowed app on
agnos hand-rolled its own — `crab/src/main.cyr` carries 3 `CYRIUS_TARGET_AGNOS` arms and calls
`setu_client_connect` itself, using **no** `dh_client` and **no** `dh_surface_present`. It used dhancha
as a *drawing library only*. That is precisely what this repo's README says it exists to prevent.

### Changed — cyrius pin 6.5.5 -> **6.5.21**, matching agnos and aethersafha

One language version across the desktop stack. ⚠ `cycc` is already **6.5.23** locally; the pin tracks
the burn stack rather than the newest compiler, and moving the whole stack is a separate sweep.

Verified: `--agnos` build OK, and all six run-tests green — `draw_test`, `event_test`, `layout_test`,
`text_test`, `theme_test`, `font_render_test`.

## [0.9.3] - 2026-08-02

### Changed — cyrius pin 6.4.71 -> 6.5.5; sadish 0.5.1, rupa 0.1.2, rekha 0.3.4, kashi 1.0.4, setu 0.7.2

Part of the whole-desktop-stack toolchain catch-up cut on this date, so the next burn runs binaries
built by ONE compiler. ⚠ The pin was documentation, not enforcement — `cyrius build` uses the
INSTALLED `cycc` and only warns on drift.

⭐ Worth knowing for a toolkit: **6.5.0 added file-scoped `private` / per-item `public`**, the first
real answer to this ecosystem's duplicate-`fn`-silently-shadows hazard. dhancha does not use it yet;
it is the obvious next hardening for a library whose symbols share one flat namespace with every
consumer's.

### Fixed — ⛔ every dhancha app inherited a setu connect that could not succeed on agnos before `net_src_for`

> ⛔ **SUPERSEDED 2026-08-03 — the transport this "fix" repairs is RETIRED as the wrong primitive.**
> TCP-on-loopback was the WRONG PRIMITIVE for a local display protocol — nothing to route, nothing to
> checksum, no window to negotiate, no business owning a port — and bumping to setu 0.7.2 bought one
> more accommodation (the sixth) on it. That architectural ruling, not a failure, is why it is gone.
> The desktop transport is now the agnos socket (`anu`) — agnos
> `docs/development/planning/ipc.md` §9/§10; do not restore a TCP dial on the strength of this entry.
>
> ⚠ **But do not overstate the retraction.** "Verified downstream — crab, a dhancha app, now composites
> as a live window on agnos" was a REAL, un-rigged observation on agnos 1.56.34+ (which added
> `net_src_for`, the kernel-side half of this fix): on 2026-08-02 the honest harness
> `agnos/scripts/harness/aethersafha-clients-test.py` — which hard-exits if the kernel carries any
> selftest hook — reached **`connected: 2, presented: 2`** with `crab` as one of the two clients. Scope:
> QEMU at `-smp 1`, never shown on iron, `-smp 4` fault-kills. It does not carry forward as a *current*
> capability claim, because the transport under it is retired — not because it did not happen.

setu **0.7.2** (not 0.7.1). `dh_client_connect` forwards straight to `setu_client_connect`, so **any**
app built on this toolkit carried the defect: setu dialled `127.0.0.1` while agnos puts `net_ip` in
the outbound SYN's *source*, so the SYN-ACK came back on a 4-tuple the client's own conn could not
match and `sock_connect` #47 returned -1 instantly.

⚠ **A toolkit propagates a transport bug to every consumer at once**, which is why this is worth
calling out in a cut whose headline is a toolchain refresh: pinning 0.7.1 here would have left every
dhancha app broken on a real boot even after setu itself was fixed. Verified downstream — crab, a
dhancha app, now composites as a live window on agnos.

### Verification

Host + `--agnos` builds green; **6 RUN tests** pass (`draw`, `event`, `font_render`, `layout`,
`text`, `theme`); `distlib` regenerated.

⚠ This version was **never published** (upstream stopped at 0.9.2), so the setu bump is folded into
it rather than minted as 0.9.4 — there is no released entry to correct.

## [0.9.2] - 2026-07-23

### Fixed — system-font text would have rendered WRONG under GPU blending

`src/surface.cyr` wrote glyph pixels as `store32(..., ink)` where `ink` is a rupa theme token —
`0x00RRGGBB`, **alpha byte zero**. Every other painter in the stack writes byte 3 = 255, so this one path
produced glyph pixels that were transparent-by-accident.

Harmless until now because nothing downstream read byte 3. Under agnos's `gpu_shader_op` **#92** op 0x01
(premultiplied src-over, which **does** read it) every character rendered with the system font would have
rendered wrong. Now `ink | 0xFF000000`.

> ⛔ **Corrected 2026-08-02** — this entry originally said the text *"would simply have disappeared."* That
> is wrong. The kernel shader is `out = src + dst*(1 - src_a)`, so alpha 0 gives `out = src + dst` — an
> **additive over-bright ghost**, not a disappearance, and harder to notice than missing text. The fix
> (`ink | 0xFF000000`) was correct and is unchanged; only the predicted symptom was wrong.

## [0.9.1] - 2026-07-23

### Changed — setu 0.6.0: client buffers are GPU-visible on agnos

Picks up `setu` **0.6.0**, whose `setu_buf_create` now asks for `shm_create_gpu` **#86** before falling back
to `shm_create` **#71**.

⚠ **Why this matters beyond a version number.** `#71` allocates **system RAM**, which the agnos GPU cannot
reach at all — bus-master is off by design and the engines see only the framebuffer aperture. The kernel
rejects a `#71` slot at both GPU entry points (`gpu_blit_shm` #87: `src_mc == 0 ⇒ the GPU cannot read it`;
`gpu_shader_op` #92: `GPO_E_BADSLOT`). Every shared surface in the desktop was allocated that way, so the
whole iron-proven ring-3 GPU band had **no reachable consumer**. Buffers from this release are eligible for
a hardware blit.

No API change and no call-site change here — the buffer id behaves identically, and `#86` falls back to
`#71` automatically on a machine with no GPU carveout (every QEMU boot).

### Changed — cyrius pin → 6.4.71

## [0.9.0] - 2026-07-12 — widgets follow the shared desktop theme (rupa)

The toolkit now draws with the sovereign desktop theme instead of hardcoded colours. A
widget tree rendered by dhancha matches the aethersafha compositor chrome, because both
read the same source — **rupa** (रूप, "form / appearance"), the shared theme-token core.
Switch the whole desktop's look with `rupa_theme_set_active_name("shanta-dark")` and every
dhancha surface re-colours to match. Two themes, each dark + light: MUDRA (the seal, the
default) and SHANTA (stillness).

### Added

- **`[deps.rupa]`** (`0.1.0`) + **`src/theme.cyr`** — the `dh_theme_*` helpers, each packing
  a rupa `0xRRGGBB` token (of the single active theme) into a sadish colour via `sd_rgb`:
  `dh_theme_bg` / `_panel` / `_widget` / `_line` / `_ink` / `_mute` / `_accent` / `_alert`.
  Apps set a widget background with `dh_widget_set_bg(w, dh_theme_panel())`, or just let the
  renderer use the theme automatically.
- **`programs/theme_test.cyr`** — a RUN test proving `dh_theme_*` track the active rupa theme
  and re-colour when it switches (MUDRA · Carbon → SHANTA · First Light → back).

### Changed

- **`dh_surface_render` draws with the theme.** The desktop backdrop (was `sd_rgb(32,32,40)`)
  → `dh_theme_bg()`; the button border (was black) → `dh_theme_line()`; and default
  (kashi-bitmap) text (was white) → `dh_theme_ink()`. Explicit per-widget `dh_widget_set_bg`
  colours are untouched — only the previously-hardcoded chrome now follows the theme. This
  makes the light themes legible (dark ink on paper). `draw_test`'s border assertion updated
  to `dh_theme_line()`; `text_test` unchanged (it checks text differs from bg).

## [0.8.0] - 2026-07-10 — text renders in the kashi SYSTEM font (bitmap blit), not a hand-rolled font

`dh_draw_text` now draws its default text with **kashi** — the AGNOS system console font
(full CP437, VGA 8×16, lowercase and all) — blitted directly onto the sadish surface, the
same font the compositor chrome uses. This replaces the interim in-app blocky font: apps
just set text and get the system font, with no font baking. **rekha stays** for scalable
TrueType (pass a non-zero `RekhaFont`); kashi is the default (`font = 0`).

### Added

- **`[deps.kashi]`** (1.0.2) — the system font's glyph data + accessors. dhancha's dist
  *references* `kashi_glyph_row` / `kashi_font_init` (a consumer supplies them, same as
  sadish/rekha); `src/lib.cyr` includes the module.

### Changed

- **`dh_draw_text(sds, font, text, x, y, h)` — `font == 0` now blits kashi** (per glyph, 16
  rows × 8 cols → white pixels into the sadish buffer, 9 px monospace advance, glyph centred
  in the box). `font != 0` keeps the existing rekha outline path unchanged. This is the right
  path for bitmap text — no bitmap→SFNT→outline round-trip.
- **`programs/setu_widget_client.cyr` migrated to `font = 0`** (kashi) and now types lowercase
  into its text field (kashi has the full set).

### Removed

- **`programs/blockfont.cyr`** — the interim hand-authored in-app font (both the outline and
  the later 5×7-bitmap versions). Superseded by kashi; no program uses it.

## [0.7.0] - 2026-07-10 — a real dhancha app on the sovereign desktop (setu 0.4.0 client + in-memory font)

dhancha becomes a **client that presents a widget UI over setu and is composited on agnos** —
the whole draw stack (widget tree → box layout → sadish 2D vector + rekha text → BGRA buffer →
setu → aethersafha) runs on the sovereign kernel, reacting to focus and keyboard input routed
back over the wire. Text labels are drawn from a font baked entirely in memory — no font files.

> ⛔ **RETRACTED 2026-08-03 — "composited on agnos" *as evidenced in this arc* is a FALSE GREEN.** Every
> agnos run in this arc went through the `AETHERSAFHA_SETU_SELFTEST` kernel hook, which assigned
> `net_ip = 0x7F000001` before launching the compositor; that accidental src == dst match is the only
> reason setu's loopback TCP handshake closed here. Before `net_src_for` (agnos 1.56.34) an ordinary
> boot could not complete it, so *this arc's* proof is rigged and withdrawn. The hook and its smoke are
> deleted, and TCP-on-loopback is retired as the desktop transport — retired as the **wrong primitive**
> for local display IPC, not as something that never worked: after `net_src_for`, on 2026-08-02, the
> hook-scanning harness `aethersafha-clients-test.py` reached `connected: 2, presented: 2` with the real
> dhancha app `crab` as one of the two clients (QEMU `-smp 1`; never on iron, `-smp 4` fault-kills). See
> agnos `docs/development/planning/ipc.md` §9/§10. The draw stack (layout → sadish → rekha → BGRA) is
> unaffected; this arc's transport claim is not.

### Added

- **`programs/setu_widget_client.cyr`** — a real dhancha widget client: a window with a titled
  bar + two labelled buttons (FILE / OPEN / HALT), rendered by the draw stack and presented over
  setu's shared-buffer path (`setu_buf_*` + CREATE_SURFACE → ATTACH-by-buf → COMMIT). On agnos it
  stays live, re-rendering the tree when the compositor forwards `SETU_INPUT_FOCUS` (title/border
  reflects focus) or `SETU_INPUT_KEY` (a button lights up). sadish's `SdSurface` is BGRA-packed —
  exactly setu's pixel format — so the rendered surface feeds `setu_buf_write` with no conversion.
- **`programs/blockfont.cyr`** — a tiny hand-authored blocky **rekha font baked in memory** (an
  SFNT with head/maxp/loca/glyf/cmap-format-4), so widgets carry real text with zero font assets
  on disk. Single- **and multi-contour** glyphs (holes wind opposite the outer for nonzero fill),
  covering the letters used by the demo labels. Extend `bf_letter` for a fuller alphabet.
- **`programs/font_render_test.cyr`** — a host harness that bakes the font and dumps a rendered
  string to a buffer for eyeballing (the fast iteration loop for authoring glyphs).

### Changed

- **setu dep 0.3.0 → 0.4.0** — the current shared-buffer present + `SETU_INPUT_*` input channel.
  dhancha's own 0.3.0-era `dh_setu_*` delegation is bypassed in favour of setu's direct client API.
- **cyrius pin 6.4.25 → 6.4.34** — setu 0.4.0's `setu_buf_*` needs the kernel `sys_shm_*` wrappers
  introduced in cyrius 6.4.34.
- **`src/lib.cyr` gained `result` + `net`** — the setu client transport needs cross-platform TCP
  sockets (`tcp_socket` / `sock_*` / `INADDR_LOOPBACK`); dhancha had never networked before.

## [0.6.3] - 2026-07-08 — adapt to setu 0.3.0 (cross-platform TCP transport)

> ⛔ **RETRACTED 2026-08-03 — "cross-platform on Linux and agnos" was not yet true on agnos when this
> was written.** The TCP transport adopted here could not complete a compositor↔client handshake on an
> ordinary agnos boot **until `net_src_for` (agnos 1.56.34)**: before that, every outbound segment
> claimed `net_ip` as its source, so a SYN to 127.0.0.1 was answered on a 4-tuple the client's own conn
> could not match. It later did complete un-rigged (2026-08-02, hook-scanning harness, `connected: 2,
> presented: 2`, QEMU `-smp 1`) — but it is RETIRED as the desktop transport anyway, because TCP is the
> **wrong primitive** for local display IPC. The replacement is the agnos socket (`anu`) — agnos
> `docs/development/planning/ipc.md` §9/§10. setu's Linux arm survives because Linux is a different
> target, not an agnos fallback.

setu 0.3.0 replaced its Linux-only AF_UNIX client with a cross-platform **TCP**
transport (item 3b), dropping the `sockaddr_un` builder. dhancha's thin client
layer adapts — one dead forwarder removed, the pin bumped. No behavior change for
dhancha's own client API (`dh_setu_connect` / `dh_setu_*` / `setu_client_*` all
forward unchanged).

### Changed

- **`[deps.setu]` → 0.3.0** — the shared reference client transport is now TCP
  over loopback:7700 (`net.cyr`), cross-platform on Linux and agnos.

### Removed

- **`dh_setu_sockaddr`** (`src/setu_client.cyr`) — a forwarder to setu's
  `setu_cl_sockaddr`, which no longer exists under the TCP transport (there is no
  socket path to marshal; the address is the implicit loopback endpoint). It had
  no callers.

## [0.6.2] - 2026-07-08 — draw-stack pin alignment

Dep-hygiene release — no code change. Aligns the draw-stack deps with the
toolchain-alignment cuts and drops their dev path-overrides.

### Changed

- **`[deps.sadish]` → tag `0.4.1`, `[deps.rekha]` → tag `0.3.1`** (both bumped to
  the toolchain-aligned 6.4.25 cuts), and the dev `path = "../sibling"` overrides
  dropped — tag-only, reproducible, matching the `[deps.setu]` cleanup in 0.6.1.
  Push order: sadish → rekha → dhancha. dhancha's own cyrius pin was already
  `6.4.25`.

## [0.6.1] - 2026-07-08 — setu client dedup (delegate to setu's promoted client)

### Changed

- **The setu client transport is no longer duplicated — it is setu's.** setu
  **0.2.0** promoted the reference client (`setu_connect` / `setu_send` /
  `setu_read_msg` + the persistent `setu_client_*`) into the protocol lib so
  dhancha and puka share ONE implementation. dhancha's `src/setu_client.cyr` is
  now thin forwarders + one-shot (connect→do→close) convenience wrappers over
  setu's primitives — **zero re-implemented framing** (no raw `SYS_SOCKET`/
  `SYS_CONNECT` left in the client files). `DhClient` (`src/dh_client.cyr`)
  delegates straight to `setu_client_*` — a `*DhClient` **is** a `*SetuClient`
  (identical `{fd, sid}` layout) — keeping only `dh_surface_render`
  (widgets → pixels) + the DhEvent map. All `dh_*` signatures are unchanged.
- **`[deps.setu]` pinned to tag `0.2.0`** (was a dev `path` override + a stale
  `0.1.0` tag).

### Verified

- All 6 setu programs build; end-to-end `setu_demo_client` → aethersafha
  **blit-verified** (widget tree composited). No behavioral change on the
  success path; `dh_client_present` now surfaces `setu_client_present`'s error
  codes.

## [0.6.0] - 2026-07-08 — native display protocol (setu client binding)

### Added

- **The setu client binding — dhancha speaks the native display protocol.** The
  full client side of the sovereign dhancha ↔ aethersafha wire (`setu`), built
  incrementally and proven end-to-end on Linux against the real compositor
  (keyboard + pointer, zero Wayland):
  - **`src/setu_client.cyr`** — the setu transport: `dh_setu_connect` (AF_UNIX),
    `dh_setu_send` (encode + write), `dh_setu_recv` / `dh_setu_read_msg`
    (length-from-header framing for a message *stream*), `dh_setu_read_exact`,
    plus the lifecycle + present helpers (`dh_setu_create_surface`,
    `dh_setu_send_buffer`, `dh_setu_send_pixels`).
  - **`src/setu_input.cyr`** — the "compositor-fd input source": maps setu
    `INPUT_KEY` / `POINTER_MOVE` / `POINTER_BTN` / `FOCUS` frames 1:1 into
    `DhEvent`s (`dh_setu_map_input` / `dh_setu_read_event`).
  - **`src/dh_client.cyr`** — the app-facing **`DhClient`** binding
    (`dh_client_connect` / `dh_client_present` / `dh_client_next_event` /
    `dh_client_close`): connect once, present a rendered widget tree, and pump
    input off the same connection ("each app owns its connection").
  - Adds a dependency on the new **[`setu`](https://github.com/MacCracken/setu)
    0.1.0** contract lib (typed messages + wire codec).
  - Proven: a real dhancha widget tree (sadish-rasterized, rekha TrueType text)
    rendered and presented over setu and composited by the **real** aethersafha
    compositor, with input events flowing back as `DhEvent`s. The setu modules
    are opt-in (included alongside the toolkit); folding them into the core
    distribution is a follow-up packaging decision.

### Changed

- **The v0.6+ compositor seam is the native display protocol — Wayland refused.**
  The remaining client stubs (`dh_surface_present`, the `dh_run` input source)
  bind to aethersafha's **native, first-principles display protocol**, not a
  Wayland client. The "Wayland socket / commit" framing in the deferred lists of
  earlier releases below is superseded; the direction lives in
  [`docs/development/sovereign-desktop.md`](docs/development/sovereign-desktop.md)
  (and the ecosystem pivot in `agnosticos/docs/design-patterns.md`). Source
  comments swept to match; no code change.

## [0.5.0] - 2026-07-06

The layout engine — `BOX_V` / `BOX_H` become real flex containers, plus
intrinsic measure (natural content size). `layout_test` now covers stacking,
padding, gap, flex, alignment, measure, and fit.

### Added
- **Flex grow** — `dh_widget_set_flex(w, weight)`. Fixed children (weight 0)
  take their preferred main-axis size; children with weight > 0 split the
  container's leftover main-axis space in proportion to their weights. The
  last flex child gets the exact remainder, so integer rounding never loses
  or overshoots a pixel.
- **Padding** — `dh_widget_set_padding(w, px)` uniformly insets a container's
  content box before its children are arranged.
- **Spacing** — `dh_widget_set_gap(w, px)` separates consecutive children in
  `BOX_H` / `BOX_V`.
- **Cross-axis alignment** — `dh_widget_set_align(w, DhAlign)` positions a
  child on the cross axis: `ALIGN_STRETCH` (default) fills it, `ALIGN_START` /
  `ALIGN_CENTER` / `ALIGN_END` use the child's preferred cross size.
- **Intrinsic measure** — `dh_measure(w, out)` computes a widget's natural
  content size bottom-up (leaf → its pref; container → children combined per
  mode + padding + gaps), with `dh_measure_w` / `dh_measure_h` shorthands.
  `dh_layout_fit(root)` measures then lays out at the natural size (a
  shrink-to-fit window). Inside a flex box, a fixed child with no preferred
  main size now auto-sizes to its measured content, so nested containers fit.
- `BOX_V` / `BOX_H` are now flexbox-style rows/columns; `FLEX` is an alias of
  `BOX_V`; `NONE` remains absolute overlay (now padding-aware). The arranger
  is factored into `dh_layout_box` (flex) + `dh_layout_none` (overlay).
- Test: `layout_test` — padding + gap insets, flex 50/50, weighted flex (1:2
  with exact remainder), mixed fixed + flex, cross-axis align in both `BOX_V`
  (cross = width) and `BOX_H` (cross = height), and measure / `dh_layout_fit`
  (leaf, BOX_V/BOX_H, a nested tree, and auto-sizing a pref-less container).

### Deferred
- Per-edge padding + margins; flex-wrap; the compositor-fd input source
  (decode `wl_pointer` / `wl_keyboard` wire bytes + block on the Wayland
  socket — cross-repo, needs aethersafha); the present path (mabda GPU upload
  + the aethersafha Wayland commit).

## [0.4.0] - 2026-07-06

Finishes the event model — the two items 0.3.0 deferred: capture-phase
propagation and a drag-drop state machine. `event_test` now runs sub-tests
A–Q (adds capture + drag coverage).

### Added
- **Capture-phase routing** — dispatch now runs a full two-phase propagation
  (`dh_propagate`): a **capture** pass root→target invoking each node's
  capture handler (`dh_widget_set_capture_handler`), then a **bubble** pass
  target→root. The first handler in *either* pass to return 1 consumes the
  event and stops all propagation, so a capture handler can intercept an event
  before the target's bubble handler sees it. `DhEvent` gains `DH_E_PHASE`
  (`dh_event_phase` → `DH_PHASE_CAPTURE` / `DH_PHASE_BUBBLE`). Existing bubble
  handlers are unaffected (the capture pass is a no-op with none registered).
- **Drag-drop state machine** — widgets opt in via flags
  (`dh_widget_set_draggable` / `dh_widget_set_drop_target`). A press on a
  draggable widget that then travels past `DH_DRAG_THRESHOLD` (Manhattan)
  emits `DRAG_START`→`DRAG_MOVE…` to the source; the release emits `DRAG_DROP`
  to the widget under the pointer *iff* it is a drop target, then always
  `DRAG_END` to the source. Drag events carry the source in `DH_E_SOURCE`
  (`dh_event_source`). A drag suppresses the click `ACTIVATE`; a press+release
  that never crosses the threshold still clicks.
- Event kinds `DRAG_START` / `DRAG_MOVE` / `DRAG_DROP` / `DRAG_END`; widget
  flags `DH_FLAG_DRAGGABLE` / `DH_FLAG_DROP_TARGET`; `dh_reset_input` also
  clears the in-progress drag.
- Test: `event_test` sub-tests M–Q — capture runs-then-bubble with correct
  phases, capture-consume suppresses bubble, a full press→drag→drop cycle
  (with source identity + no spurious click), click-on-draggable (no drag),
  and drop over a non-target (END, no DROP).

### Deferred

The client-side toolkit is feature-rich; these are the remaining v0.5+ items
(referenced from the in-code `TODO (see CHANGELOG)` markers):

- **Compositor-fd input source** — decode `wl_pointer` / `wl_keyboard` wire
  bytes into `DhEvent`s and block on the Wayland socket (the `dh_run` loop
  currently pumps an in-memory `DhQueue`). Cross-repo (needs aethersafha's
  wire); the `DhQueue` is the seam it will feed.
- **Present path** — `dh_surface_present`: mabda GPU upload + the aethersafha
  Wayland commit. The CPU draw shipped in 0.2.0 (`dh_surface_render`).
- **Flex layout** — flex grow/shrink, an intrinsic measure pass,
  padding/spacing, cross-axis alignment (box stacking ships today).
- **Hit-test refinement** — z-order, clipping, and input-transparency (the
  current hit-test is a plain contains-point walk).

## [0.3.0] - 2026-07-06

Event dispatch — the widget tree becomes interactive: hit-testing, keyboard
focus + Tab traversal, per-widget handlers, bubble propagation, hover
enter/leave, click + keyboard activation, and an event-loop pump. Adds
`event_test` (12 sub-tests, A–L). The toolkit draws AND responds now; the
compositor-fd input source is the remaining seam.

### Added
- **Per-widget event handlers** — `DhWidget` gains a handler fnptr + userdata
  slot (`dh_widget_set_handler(w, &fn)` where `fn(wgt, ev) -> consumed`, plus
  `dh_widget_set_userdata` / `dh_widget_userdata`). Dispatch invokes through
  the stdlib `fncall2` (null-checked).
- **Bubble routing** (`dh_bubble`) — an event resolves a target, then bubbles
  up the parent chain invoking each node's handler until one returns 1
  (consumes); `DhEvent` gains a `dh_event_consumed` accessor.
- **Pointer-position tracking** — `POINTER_MOVE` updates a tracked cursor
  position; `POINTER_BTN` / `DRAG` hit-test against it, matching the Wayland
  wire model where a button event carries `(button, state)` — not coordinates.
  `dh_pointer_x` / `dh_pointer_y` expose it.
- **Hover enter/leave** — as the pointer crosses widget boundaries the toolkit
  synthesizes `POINTER_ENTER` / `POINTER_LEAVE` to the widget entered / left
  (`dh_update_hover`, `dh_hover_get`).
- **Click activation** — a `POINTER_BTN` press records the press target and
  takes keyboard focus if it is focusable (`dh_widget_focusable`:
  BUTTON / TEXTINPUT); a release on the *same* widget synthesizes an `ACTIVATE`
  (a click). KEY / FOCUS events route to the focused widget.
- **Keyboard activation** — Enter / Return / Space on a focused `BUTTON`
  synthesizes `ACTIVATE`, so buttons fire from the keyboard too.
- **Tab focus traversal** — `Tab` / `Shift-Tab` cycle keyboard focus among the
  focusable widgets in pre-order, wrapping (`dh_focus_advance`); the key is
  toolkit-consumed and does not route to a widget.
- **Event queue + loop** — `DhQueue`, a fixed-capacity ring of events
  (`dh_queue_new` / `_push` / `_pop` / `_count` / `_empty`), and
  `dh_run(root, q)` which pops + dispatches until the queue drains or a handler
  calls `dh_quit`. The ring is the seam the future compositor-fd translator feeds.
  Null events are rejected at push and `dh_run` returns `-1` (not an overloaded
  error code) on null args — both hardened after an adversarial review pass.
- **`dh_reset_input`** — clears transient input state (focus / hover / press)
  when an app swaps the widget tree, so a stale pointer can't route into a
  torn-down tree.
- New event kinds `POINTER_ENTER` / `POINTER_LEAVE` / `ACTIVATE`, and `DhKey`
  constants (`DH_KEY_TAB` / `_ENTER` / `_RETURN` / `_SPACE`).
- Test: `event_test` — hit-test, click-to-focus, keyboard-to-focus, bubble,
  consume-stops-bubble, queue drain / wrap-around / full-drop, quit-mid-drain,
  hover enter/leave (per-widget targets), pointer + keyboard activation, and
  Tab forward / backward / wrap (three focusables, so the two directions
  provably diverge).

### Fixed
- **Focus-slot segfault** — `_dh_focus` was a `var X[1]` module-array read via
  `load64` (out-of-bounds; module-global `var X[N]` sizing is non-uniform in
  Cyrius). Switched to a scalar — the same latent trap fixed for the widget-id
  counter in 0.2.0, here it would have fired the first time focus was set.

### Deferred
- Capture-phase routing (bubble-only for now); a drag-drop state machine; the
  compositor-fd input source (decode wl_pointer / wl_keyboard wire bytes into
  DhEvents + block on the socket); mabda GPU upload + aethersafha commit.

## [0.2.0] - 2026-07-05

The toolkit draws: real box layout, and a render path that draws the widget
tree via sadish (fills/strokes) + rekha (text). The full draw stack —
dhancha → rekha → sadish → pixels — is validated as a unit. 3 RUN tests.

### Added
- **Draw-path deps wired** — `[deps.sadish]` (0.4.0) + `[deps.rekha]` (0.3.0),
  local path overrides. dhancha now consumes the whole draw stack.
- **Widget style + layout fields** — `DhWidget` gains a layout mode, background
  color, text, and preferred size, with setters (`dh_widget_set_layout` /
  `_set_bg` / `_set_text` / `_set_pref`).
- **Box layout** (`dh_layout_at` / `dh_layout_apply`) — real `BOX_V` / `BOX_H`
  stacking (top→bottom / left→right by preferred size), replacing the skeleton.
- **Widget draw** (`dh_surface_render`, `dh_draw_widget`, `dh_draw_text`) —
  renders the widget tree into a sadish `SdSurface`: backgrounds via
  `sd_fill_rect`, button borders via `sd_rect`, and `LABEL`/`BUTTON` text via
  rekha (`rekha_char_to_sdpath` → coverage → blit). Fixed-advance text for now.
- Tests: `layout_test` (box stacking), `draw_test` (bg + border pixels),
  `text_test` (full stack: dhancha → rekha → sadish glyph coverage).

### Fixed
- **Widget-id counter segfault** — `_dh_next_widget_id` was a `var X[1]`
  module-array read via `load64` (out-of-bounds; module-global `var X[N]`
  sizing is non-uniform in Cyrius). Switched to a scalar. Latent since the
  scaffold — surfaced the first time `dh_widget_new` ran.

### Deferred
- Event dispatch (hit-test + pointer/keyboard routing) → v0.3; flex layout,
  intrinsic measure, padding/spacing; real hmtx text advances; mabda GPU upload
  + aethersafha Wayland commit (CPU draw first).

## [0.1.0] - 2026-07-05

### Added
- Repo scaffolded: pure-Cyrius client-side widget toolkit / desktop app
  framework (Qt/GTK-equivalent) — buildable, link-checkable skeleton
  with the widget-tree / layout / event-loop+input-dispatch / surface
  module surfaces (`src/error.cyr`, `src/widget.cyr`, `src/layout.cyr`,
  `src/event.cyr`, `src/surface.cyr`), the `src/lib.cyr` include chain,
  and `programs/smoke.cyr` link-check. `cyrius = "6.4.7"`, GPL-3.0-only.
  Draw/present cross-deps (sadish + rekha + mabda) are deferred to v0.2.
