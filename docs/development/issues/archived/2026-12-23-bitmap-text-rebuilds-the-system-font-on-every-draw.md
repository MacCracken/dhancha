# `dh_draw_text_ink`'s bitmap branch rebuilds the whole system font on every call

**Status:** 🟢 **ADDRESSED in 0.13.0 — both halves, as suggested below.** The bitmap branch asks
`kashi_font_is_ready` before it calls `kashi_font_init`, and takes one `kashi_glyph_ptr` per glyph and
16 row bytes from it. The two calls it makes are older than the 1.1.0 floor, which stays. MEASURED on a
busy machine, so against its own baseline and not against the table below: an empty label 45.5 → 0.03 µs,
`Settings` 57.9 → 5.5 µs, 40 characters 108.3 → 27.9 µs. Part of that is the move to cyrius 6.7.24 and
kashi 1.5.0: 0.12.0's source on the new pins takes 30.0, 37.0 and 61.3 µs. A label with an accent, `…`,
an unmapped character, DEL and a control byte, clipped mid-glyph, gives the same pixel digest in all
three. `programs/text_utf8_test.cyr` changes a byte in kashi's table and checks that a draw shows it and
leaves it there; that check fails with the plain init back, and the control-byte check faults without the
`kp == 0` test. The two things this file left unchecked are done: the suite passes built for agnos under
the mirshi emulator, and crab 0.11.4 builds on this bundle with all its tests green and a byte-identical
render dump.
**Original status:** 🟡 OPEN — a cost, not a defect. MEASURED, not read. No pixel is wrong.
**Filed:** 2026-12-23, by **kashi** (found while re-reading its consumers for 1.3.1).
**Affects:** dhancha **0.12.0**, and every version whose bitmap branch calls `kashi_font_init()`.
**Severity:** Low. It is time per label, and it is most of what a short label costs.
**Relation:** the roadmap's *Pinned* item "The system font re-initialises per label" already names the
first half. This file adds the measurements, a second and independent saving, and a tested patch.

## What was found

`src/surface.cyr:402`, the first statement of the `font == 0` branch:

```
kashi_font_init();
```

kashi's init is idempotent, so this is safe, but it is not a check: every call writes all three
built-in fonts and the Unicode index again. `dh_text_cp437` (`src/surface.cyr:278`) already guards the
same call. An empty label pays it too.

The glyph loop then asks for one row at a time (`src/surface.cyr:436`):

```
var kb = kashi_glyph_row(0, kc, kr);
```

That repeats kashi's range checks 16 times per glyph for a cell that does not change.
`kashi_glyph_ptr` does them once and answers the address of the 16 row bytes.

## Measured

dhancha 0.12.0 on its own pins (cyrius 6.7.18, kashi 1.3.0), `CYRIUS_DCE=1`, Ryzen 7 5800H, quiet
machine. Fastest of 15 batches of `dh_draw_text_ink(sds, 0, …)` on a 400 × 44 surface:

| Label | as it is | init guarded | guarded + one pointer per glyph |
|---|---|---|---|
| empty | 21.8 µs | 0.02 µs | 0.02 µs |
| `Settings` (8 characters) | 27.2 µs | 5.3 µs | **3.3 µs** |
| 40 characters | 47.1 µs | 25.4 µs | **16.0 µs** |

A frame of 100 short labels goes from ~2.7 ms to ~0.3 ms.

## Suggested change

```diff
-        kashi_font_init();
+        if (kashi_font_is_ready() == 0) { kashi_font_init(); }
```

and, in the glyph loop:

```diff
             var kr = 0;
+            var kp = kashi_glyph_ptr(0, kc);           # one lookup per glyph; 0 = no such cell
+            if (kp == 0) { kr = 16; }
             if (kcp < 0) { kr = 16; }                  # a stray continuation byte: no cell, no advance
             while (kr < 16) {
-                var kb = kashi_glyph_row(0, kc, kr);   # KASHI_FONT_VGA_8X16 = 0; one row byte
+                var kb = load8(kp + kr);
```

- **`kp == 0` must skip the rows.** It is what `kashi_glyph_row` answered as blank: a C0 control reaches
  this loop as its own number, and kashi has no cell for it. The advance is unchanged.
- **The two halves are independent.** The guard alone is most of the gain on short labels.
- **Both functions are in the core this repo vendors**, and both are older than the 1.1.0 floor in
  `[deps.kashi]`, so no consumer's floor moves.

## Checked

In a scratch copy, not in this repo:
- all 20 `programs/*_test.cyr` suites pass as it is, with the guard, and with both changes;
- one label with an accent, `…`, an unmapped character, DEL and a control byte, clipped mid-glyph, gives
  the same pixel digest in all three.

Not checked: agnos, and a build with crab as the consumer.

## Not part of this

A kashi newer than 1.3.0 makes both calls cheaper (its own bench: `kashi_glyph_row` 18.1 → 3.7 ns,
`kashi_font_init` 20.9 → 15.1 µs, about half of each from cyrius 6.7.24). That shrinks the numbers above
and does not remove the per-label init. Nothing here waits for it.
