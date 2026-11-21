# Christmas World domINAtion — design

## Intent

On a commit, merge or deploy, Ao-chan can rise to Ina's head and take over the
window (the "World domINAtion" show, `2026-11-18-shows-design.md`). In a festive
session that show is still dark purple and black with a crimson aura, which
reads as grim, not Christmassy. This dresses it for Christmas and keeps it
menacing: a Christmas villain, not a cheerful one.

The look was drafted as three mockups (a warm fire, an ice palace and a candy-cane
overlord) and the user picked the third, **Candy-cane Overlord**.

## Goals

- In a festive session, nerd Ina's Ao-chan show floods the window **Santa red**
  instead of black, with a crimson glow round Ao-chan that spreads over the
  summoning circle and the takodachis.
- The aura's flames are crimson with **white-fur tips**, over a dark wine core,
  and their embers are cream and white.
- Four **candy-cane tendrils** (red and white stripes) lash out of the aura, two a
  side, reaching toward the takodachis on the left.
- Ina's line is **"MERRY DOMINATION"**, with INA still in Ao-chan's pink.
- The snow outside the show falls thicker and quicker while the show plays.
- Everything else is unchanged: the book flying up, opening, her red eye, Ina's
  red lenses and recoil, the takodachis' fear and bows, the one faint window flash.

## Non-goals

- A plain (non-festive) session's show is byte-for-byte the same as today.
- Cat Ina's love show, Zoltraak and the gold present keep their current look.
- No new roll, trigger or timing: the show lasts 7 s and starts when it does now.

## Anti-goals

- Must not trip the desktop app's flash guard. The tendrils turn between two
  frames at 0.8 s a frame like the aura, the glow stays still in place (it is not
  carried by the bobbing book) and only breathes gently, and the window's red
  floods in once, slowly, and fades. Checked with `tools/flash-check`.
- Must not push any scene over its 131,072-character limit. The show is not the
  worst case (Frieren Ina mid-Zoltraak is), and it must not become it.
- With reduced motion nothing new shows: every new element rests hidden.

## Approaches

The drafts were three looks for one build, so the choice was the look (see Intent).
For how to build the look:

1. **Strokes and recolors (picked).** The festive aura is the plain aura with its
   colors swapped (no new pixels), the tendrils are stroked paths with a dashed red
   overlay (a few hundred characters), and the window flood, glow and snow are
   restyled with CSS and a gradient. The draft drew the tendrils pixel by pixel and
   46 extra snowflakes, about 9 KB over the plain show; this is a fraction of that.
2. **Pixel-plotted tendrils and extra flakes, as drafted.** Same look, about 9 KB
   heavier. Not picked: the room is better kept.

## Design

All in `special.js` (`showParts('ao', { festive: true })`, nerd Ina) and `xmas.js`:

- `XMAS_SHOW.ao` is the new line.
- `ART.ao.aura` gets a festive twin: the same drawing with the palette swapped.
- Tendrils: `<path>` polylines on Ao-chan's centre, in the aura's two frames.
- Window: `#3a0008` at half strength for the flood, a pale pink for the flash.
- The glow is a larger gradient circle that stays put rather than riding with the book.
- Show CSS (festive only, motion allowed only): the snow brighter and about three times as fast.

## Calls made (not asked)

- "MERRY DOMINATION" for the line; the user saw it on the draft and picked it.
- Cat Ina's love show is unchanged: it is not menacing and already pink.
- The snow change is limited to while the show plays, and to motion allowed.
- Flash and size are checked rather than assumed; tendril lengths or the flood's
  strength may be trimmed if either check complains.

## Left to the builder

Exact tendril curves and stripe length, the glow's size, and how strong the flood is
(0.5 in the draft), within what the flash check allows.
