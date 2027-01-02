# dhancha — Roadmap

> **Last updated:** 2027-01-01, at **0.17.2**.
>
> This file tracks **forward-facing work only**. A finished item leaves. What already shipped is in
> [`CHANGELOG.md`](../../CHANGELOG.md), release by release, with the measurement each claim rests
> on; what the toolkit *is* today is [`README.md`](../../README.md). The direction the display seam
> follows is [`sovereign-desktop.md`](sovereign-desktop.md), opened 2026-07-06 and still the locked
> direction (Wayland is refused, not ported).
>
> Every item below carries a `path:line` or a grep, because an item nobody can check is a wish.
> Filed issues live in [`issues/`](issues/) while open and in [`issues/archived/`](issues/archived/)
> once a release addresses them; a filing that leaves a standing ask behind carries that ask here.

## Where the toolkit stands

The client side is done and proven on Linux: widget tree, layout, event model, draw through sadish +
rekha + kashi + rupa, the frame arena, and the setu connection — `dh_client_connect` /
`dh_client_present` / `dh_client_next_event` / `dh_client_poll_event` / `dh_client_close`
(`src/dh_client.cyr`) over setu's reference client. A consumer (crab) renders a real face with a
frame costing the global heap **0 B** (0.10.0), a label is one bounded flatten operation (0.10.2),
every dependency resolves from a published tag with its commit in `cyrius.lock` (0.10.3), the
draw reads UTF-8 characters, not bytes, in both arms and the caret (0.10.4), and a window resize, a
polled input event and a child append are each bounded, with a label drawn at the em it is measured at
(0.12.0). At 0.13.0 the toolchain and all five deps sit on the cyrius 6.7.24 cut, the system font is
built once and not once per label, and routing an event costs the heap nothing.

The present path is complete end to end, and the hardware half of it is not dhancha's to build:
`dh_client_present` hands sadish's pixels to `setu_client_present`, which copies them into a
**kernel-owned shared buffer** that on hardware is **GPU-visible** — `setu_buf_create` asks
`shm_create_gpu#86` before falling back to system RAM (`setu/src/buf.cyr`, *"GPU-VISIBLE FIRST"*) —
and aethersafha composites that buffer on the GPU (`#92` / `#87`; proven on archaemenid at its
0.11.1, `aethersafha/docs/development/roadmap.md`). A proportional face exists on the target too:
agnos 1.57.2's kernel-owned `/fonts/default.ttf` (Liberation Sans via rekha 0.3.8;
`agnos/docs/development/issues/archived/2026-09-13-no-proportional-face-on-the-target.md`). ⚠ 0.10.3
listed both as *blocked on a sibling*; neither was — see CHANGELOG 0.10.4.

What remains is **scheduled** (a booked bite with a consumer waiting), **pinned** (real, evidenced,
unscheduled), or an explicit **non-goal**. No scheduled item is blocked on a sibling at this release.
Pinned below and a sibling's to repair: setu's wait on agnos, sadish's accumulator, and three of the five
blocks that a caller's allocation scope takes away.

---

## Scheduled

### TREE — nodes that are dragged

TREE shipped at 0.16.0 (`src/tree.cyr`). Wanted next, by salai's own roadmap (*Parenting*) and by any file manager: dropping a
node on another one, to change its parent or to move a file into a folder. `dh_tree_event` already says which node is dragged
and on which one it was dropped, with the drag-drop there is (`programs/tree_test.cyr`, `t_events`). Two things are missing:

- **The row a drop would go to does not look like it.** A drag says nothing to what is under it until it ends, so the draw
  (`dh_draw_tree`) has nothing to mark.
- **Several nodes cannot be dragged as one.** A press on one of several chosen nodes chooses it alone (`dh_tree_press`), before
  it is known whether a drag begins. It would have to wait for the release.

*Done when* `tree_test` drags two chosen nodes onto a third, with that one marked on the way.

### COLUMNS as a browser, and the design rule for it

The standing ask of the archived filing
[`issues/archived/2026-08-31-immediate-mode-consumers-and-the-retained-tree-assumption.md`](issues/archived/2026-08-31-immediate-mode-consumers-and-the-retained-tree-assumption.md):
a widget that is *stateful by nature* must keep that state where a per-frame-arena consumer can hold
it — an opaque record the caller owns across frames, dhancha supplying geometry and painting (the
shape of `dh_cols_*`, `src/table.cyr:29`, and of TREE's record, `dh_tree_state_new`), or a toolkit-held mode an arena'd
caller can decline. 0.9.24's keys made retained state *recoverable* (`dh_widget_set_key`, `src/widget.cyr`); they do not
make the widget the right place to *keep* it. Of what the filing named, one is still absent: a **miller-columns browser**
(a selection and a scroll offset *per column*); `src/table.cyr` is a table, not that. It is not booked until a consumer
names the state it needs; when one does, the design rule above is the whole of the requirement.

---

## Pinned — real, evidenced, unscheduled

- **Only what kashi's cells hold, under the system font.** The bitmap arm maps each scalar to a cell
  through kashi's own map (`dh_text_cp437`, `src/surface.cyr`), and one with no cell — Δ, CJK, emoji —
  draws '?', one cell wide. kashi 1.4.0 cleared part of this: dashes, curly quotes, bullets, arrows,
  check marks, CP437's pictures and 91 aliases have cells since 0.13.0. What is left is the built-in
  face's limit, not the decoder's: kashi's wider Unicode tables exist only for runtime-loaded PSF fonts
  in its library face (`kashi_attach_unicode_table`), which this repo does not vendor (`cyrius.cyml`,
  the `[deps.kashi]` ⛔). A consumer that needs more needs a wider bitmap font first; under a scalable
  face the scalar reaches rekha's cmap and the face answers.
- **On agnos the blocking read spins.** `dh_client_next_event` waits in setu (`setu_read_blk_ms`), which there
  asks in a loop, preemptibly, so an app that uses it keeps a core busy while idle. `dh_client_run` (0.13.1) waits
  with `fd_wait_ready` and does not. ⚠ Neither has been run on agnos.
- **One keyboard layout.** `dh_key_sym` (`src/keys.cyr`) is the US one. Another needs its table and a way to learn
  which is set, which no setu message says. Compose keys and input methods need more than that.
- **The clipboard is the app's to connect** (0.14.0). `dh_client_run` alone has none: whoever wants one opens the window
  with cylander. ⚠ An AGNOS desktop gives Ctrl with C, X, V and A only, and those from aethersafha 0.18.6 on, so going
  and deleting by words does not arrive there.
- **A COMBO is for a tree that is kept.** Its open list lives in the tree, so one built in a frame arena loses it
  with the frame. An app like crab wants the list's state in its own hands, as a TREE's is.
- **An allocation scope opens after the first poll and the first frame.** Since cyrius 6.7.19 a program
  can send every `alloc` to a scope of its own (`alloc_push`) and take it all back at once. A block that a
  library makes on first use and keeps goes back with it, and the next call uses it all the same. The
  polled event and message were two such blocks and are static since 0.13.0; four are left. MEASURED at
  0.13.0: the first use inside a scope, its arena reset and filled by the caller, then the same call again.
  - **setu's input buffer** for a client, made by its first `dh_client_poll_event`: 40 B of the caller's
    data overwritten. The blocking read has none. setu's to repair.
  - **sadish's fill scratch**, made by the first scalable label, and made again by one that is wider or
    has more edges than any before: 3,388 B overwritten for `Settings` in Liberation Sans at 32 px.
    sadish's to repair.
  - **rupa's default theme**, made by the first colour read when no theme was set: every colour then
    comes out of the caller's data. rupa's to repair.
  - **A surface's render target** (`_dh_surface_target`, `src/surface.cyr`), made by the first
    `dh_surface_render` and again when the surface outgrows it: the second render faulted. The buffer
    `dh_surface_pixels` hands out is made the same way. dhancha's own. It cannot be static, and making it
    outside any scope takes `alloc_push(default_alloc())`, so it waits for the item above: crab and puka
    build `src/` on 6.7.18, which has neither the call nor the fault.

  0.16.0 adds a fifth, by reading and not measured: **a TREE's record** makes room for the rows in view at the first
  draw (`dh__tree_room`, `src/tree.cyr`), and more for its sets of ids when they grow (`dh__ids_room`), which a click can
  do at any time. dhancha's own, with the same repair as the one before it.

  Until then: poll once and draw one frame, the largest and most detailed there will be, before the first
  scope opens. After that the same poll and frame in a scope overwrote nothing and drew the same pixels,
  with the system font (`poll_test` holds it) and with Liberation Sans.
- **No kerning.** `dh_text_advance` (`src/surface.cyr`) is `rekha_char_advance_px` per
  codepoint. rekha publishes pair kerning — `rekha_kern_pair_px`, `rekha_gpos_kern_pair`
  (`lib/rekha.cyr`, 0.6.5 / 0.6.6) — and nothing here reads it. A run's width and its caret would
  both move; `text_test`'s `hmtx` expectations and `text_arena_test` group G are the gates that
  would say so.
- **The one global cost that survives warm-up.** sadish's per-row accumulator is re-allocated from
  the GLOBAL heap, never the hook, at exactly `w*8` whenever a canvas WIDER than any before arrives.
  Since 0.17.2 that is a letter's width and no run's (`text_arena_test` B2: 136 B once, 6,176 before),
  but for letters above 128 px. Documented at `src/surface.cyr` (*"THE ONE GLOBAL COST THAT SURVIVES
  WARM-UP"*) and sadish's, not ours; a zero-heap gate warms up with the letters it will draw.
- **A fixed arena that cannot hold a frame spills, silently.** `dh_falloc` (`src/widget.cyr:309`)
  falls back to `alloc()` when the arena refuses, by design (a 0 faults several layers away);
  `text_arena_test` B3 pins the identity `spill + arena_used == the frame`. The advice stands:
  `arena_new_growable`. A loud mode (refuse, or count the spills) is a fair ask nobody has made.
- **One budget per label is a trade with a measured edge.** A single label longer than ~1,889
  glyphs at a 32 px em (~649 at 208 px — sadish's figures) degrades to chords under the default
  `SD_FLATTEN_BUDGET_DEFAULT`; the suite's widest legitimate run spends 1.5 % of it
  (`programs/text_budget_test.cyr`, group B). A consumer past the edge raises
  `sd_flatten_budget_set` or scopes a frame itself. `dh_text_degraded_runs()` is the witness.

---

## Out of scope — committed

- **Wayland.** Not ported, not shimmed: no `wl_*`, no `xdg-shell`, no `wl_shm`, no copy of puka's
  host-Hyprland client. `sovereign-desktop.md` §*Locked direction* and §*Explicitly NOT doing*.
- **The desktop paradigm.** Window model, shell, how agents present surfaces — the compositor's and
  the founder's; dhancha is the toolkit underneath whatever it is (`sovereign-desktop.md` §*"Own
  the desktop"*).
- **Text shaping.** GSUB, complex scripts, BiDi — a shaping library's job; rekha is the glyph-data
  provider and dhancha draws runs. (Pair kerning is the one positioning feature rekha already
  answers, and it is pinned above, not here.)
- **Drawing on the GPU (mabda).** dhancha rasterises on the CPU with sadish by design
  (`sovereign-desktop.md` §*The seam*, item 3: *"CPU shared-memory first"*), and the hardware path
  belongs to the buffer and the compositor — setu's GPU-visible slot and aethersafha's blit, above —
  not to the toolkit. aethersafha has ruled mabda out for compositing (its roadmap, *"mabda remains
  ruled out"*); a mabda-drawn widget tree is a different product nobody has asked for. `mabda`
  appears in `src/` only in two comments, never a call.
- **Naming a colour.** Widgets and chrome draw with rupa's tokens (`dh_theme_*`, `src/theme.cyr`);
  a widget that would make an app paint its own highlight is refused a kind on that ground
  (CHANGELOG 0.9.23, 0.9.25).

## What would legitimately reopen an item here

- A consumer naming the state a miller browser must keep → the design rule above.
- A label the system font cannot show → *Only what kashi's cells hold*.

## Where to look for…

- **what shipped and what it measured** — `CHANGELOG.md`, newest first; every figure has its probe.
- **the display-seam direction** — `docs/development/sovereign-desktop.md`.
- **filed issues** — `docs/development/issues/` (open) and `issues/archived/` (addressed, with the
  release that did).
- **the dependency floors and why each is hard** — `cyrius.cyml`, the `[deps.*]` blocks.
- **the gates** — `programs/*_test.cyr`, every one a self-checking RUN test; `.github/workflows/ci.yml`
  runs them all, plus lint / fmt / vet / `distlib --check`. `cyrius coverage` counts them too
  (`[coverage]` in `cyrius.cyml`): text references, not execution.
