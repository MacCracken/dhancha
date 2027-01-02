# dhancha

Version: 0.17.2

**dhancha** (ढाँचा — Hindi/Sanskrit: *framework / structure / scaffold*)
is a pure-Cyrius **client-side widget toolkit / desktop app framework**
for AGNOS — the Qt/GTK-equivalent layer. Desktop GUI apps build their
UIs on dhancha instead of hand-rolling raw GPU + a raw compositor connection (which
`puka`, the first windowed program, does today). dhancha is the
spiritual extraction of puka's windowing code.

It owns:

- a retained-mode **widget tree** (`WINDOW` / `BOX` / `LABEL` / `BUTTON` / `TEXTINPUT` / `LIST` /
  `CANVAS` / `PROGRESS` / `GRID` / `COMBO` / `TREE` / `SLIDER` / `NUMBER` / `CHECK` / `DIVIDER`, plus MENU and SHEET composed from an overlay layer),
- **layout** (flexbox-style `BOX_V` / `BOX_H` — grow / shrink, padding, gap, cross-axis alignment —
  and intrinsic measure),
- an **event loop** and **input dispatch** — keyboard / pointer / scroll, focus + `Tab` traversal,
  hover, activation, capture + bubble propagation, and a drag-drop state machine; keys as characters of
  the US layout, and a loop (`dh_client_run`) for an app that keeps its tree,
- the **draw** — the tree into a sadish `SdSurface`: backgrounds and borders via sadish, text via
  kashi (the bitmap system font: CP437, plus dashes, quotes and pictures) or rekha (a scalable face),
  one glyph per UTF-8 character either way, colours from rupa's theme tokens, the accent only where the keys
  go; with a per-frame arena
  so a rendered frame costs the global heap nothing, and
- the **client connection** — `dh_client_connect` / `_present` / `_next_event` / `_poll_event`
  over setu, the display-protocol contract shared with the aethersafha compositor.

It is the **CLIENT-side counterpart to `aethersafha`** (the
compositor/server) — analogous to how `cmdit` is the arg/CLI lib for
terminal apps. dhancha produces client surfaces that the aethersafha
compositor composites onto the screen over the native display protocol.

## Where things are

- **What shipped, and what each claim measured** — [`CHANGELOG.md`](CHANGELOG.md), newest first.
- **What is next** — [`docs/development/roadmap.md`](docs/development/roadmap.md): forward-facing
  work only, every item with its evidence in the tree.
- **The display-seam direction** — [`docs/development/sovereign-desktop.md`](docs/development/sovereign-desktop.md).
  Wayland is refused, not ported.
- **Filed issues** — [`docs/development/issues/`](docs/development/issues/) while open,
  [`issues/archived/`](docs/development/issues/archived/) once a release addresses them.
- **The gates** — `programs/*_test.cyr`, thirty-two self-checking RUN suites; CI runs them all, plus
  lint / fmt / vet / distlib / sidecar.

## Place in the stack

```
  desktop apps  (build UIs on dhancha)
        │
     dhancha                        ← client-side widget toolkit (this repo)
        │  draws via
   sadish · rekha · kashi · rupa    ← 2D vector · scalable fonts · the system font · theme tokens
        │  presents a client surface over
   setu                             ← the native display protocol (contract + reference client)
        │  to
   aethersafha                      ← compositor / server (composites to screen)
```

The present path is complete: sadish's pixels go into a kernel-owned shared buffer that setu asks
for GPU-visible on hardware, and aethersafha composites it on the GPU. dhancha draws on the CPU by
design and makes no GPU call of its own.

## Consumers

- **Desktop GUI apps** — build their UIs on dhancha's widget tree,
  layout, event loop, and input dispatch instead of hand-rolling raw GPU
  + a raw compositor connection.
- **puka** — the first windowed program; its windowing code is the
  spiritual origin of dhancha, and it is the reference consumer as the
  toolkit fills in.
- **aethersafha** — the compositor on the other side of the native display
  protocol: dhancha emits the client surfaces it composites (dhancha is the
  client-side counterpart to aethersafha's server side).

## Dependencies

- **Cyrius stdlib** — `string`, `fmt`, `alloc`, `io`, `vec`, `str`,
  `syscalls`, `assert`, `bench`, `args`, plus `hashmap` (widget-id →
  handler routing), `fnptr` (event-callback dispatch), and `tagged`
  (tagged-value payloads). Resolved by `cyrius deps` into `lib/`.
- **sadish** (0.12.3) + **rekha** (1.3.1) — the draw path: sadish fills/strokes
  widget backgrounds/borders, rekha rasterizes text (via sadish). ⛔ Both floors
  are HARD: 0.10.0's scalable text installs `dh_falloc` through sadish 0.5.5's
  `sd_alloc_set` and blits with `sd_canvas_blit_at`, and rekha 0.3.10 is the
  version whose outline scratch follows that hook. ⛔ Since 0.17.2 sadish's floor is
  0.12.3: a letter that is kept is charged with `sd_flatten_charge`, and a build
  below it is refused. Nothing else dhancha calls changed shape across sadish 0.6–0.12
  or rekha 0.4–1.3. A consumer's sadish tag decides for rekha too: rekha 1.3.1
  names 0.12.1, and cyrius prints one `note:` that it is not used.
- **rupa** (0.2.3) — the shared desktop theme tokens (`dh_theme_*`), the same
  source the compositor reads.
- **kashi** (1.5.0) — the VGA 8x16 system font the default (`font = 0`) text
  path blits, and the map from a Unicode scalar to its cell; vendored as its
  freestanding core (see the manifest's ⛔). ⛔ The floor is HARD at 1.1.0: the
  bundle calls `kashi_cp437_from_unicode`, so a consumer vendoring kashi needs
  that too, and a build below it is refused.
- **setu** (0.11.0) — the display-protocol contract and reference client that
  `dh_client_connect` / `dh_setu_*` delegate to. The floor is 0.8.12, the
  first with `setu_read_msg_ms`, which the blocking event read calls.
- **mabda** (GPU) — not a dependency, by design: dhancha draws on the CPU and
  the hardware path is the buffer's (setu) and the compositor's (aethersafha).

Every `[deps.*]` resolves from its published git tag, and `cyrius.lock` carries
the commit each tag resolved to. The `path = "../sibling"` overrides are kept
commented out in the manifest for cross-repo work on an unpushed sibling. Since
cyrius 6.7.6 one takes effect only under `--local` or `CYRIUS_LOCAL=1`; a default
build always builds the tag.

The toolchain pin is `cyrius = "6.7.24"`, and each dep above is its repo's latest
tag, cut for that toolchain. ⚠ Consumers build `dist/dhancha.cyr` on their own pin, so
`src/` cannot use anything newer than the oldest of those; crab and puka are on 6.7.24 too.

## Quick Start

```bash
cyrius deps                                          # resolve the stdlib and every [deps.*] tag into lib/
cyrius build programs/smoke.cyr build/dhancha-smoke  # link-check
./build/dhancha-smoke                                # prints the banner
for t in programs/*_test.cyr; do cyrius build "$t" build/t && ./build/t || break; done   # the gates
```

## License

GPL-3.0-only.
