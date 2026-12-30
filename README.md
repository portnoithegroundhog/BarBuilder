# Bar Builder

Build music bar by bar and phrase by phrase, in any scale. Pick a fractional
note duration, assign a scale degree and a drum hit, push finished phrases to
a list, assemble a song from saved parts, and export sheet music, MIDI,
LilyPond, JSON, and audio.

Live at [barbuilder.egs3.dev](https://barbuilder.egs3.dev/). It is one
self-contained HTML page: open `index.html` in any modern browser, including
straight from disk. Nothing is uploaded anywhere; your work autosaves in your
browser's local storage.

## The editor

The editor sits at the very bottom of the page and the finished list builds
upward above it, like a typewriter: a pushed phrase pops out of the editor and
pushes the page up. The working phrase holds up to 32 bars; the current bar is
nearest the controls.

Each bar has a melody row and, by default, an independent **drum shadow-bar**
of the same length that you fill with its own fractions, so hats can tick under
a held note and a kick can land where the melody rests. A toggle switches to
drums attached to note attacks instead; switching destroys neither layer.
A slot with no pitch is a rest; a slot with no drum hit is a drum rest. The
remaining fraction of each row is always shown, and a bar cannot overfill.

**Finish bar when** is a radio list: Manual only (default), Melody row full,
Drum row full, Either row full, Both rows full. Melody-only and drums-only
bars are first-class; a short row pads with a visible rest.

Pitches are entered by scale degree against the step-pattern box. Step-pattern
numbers are EDO steps summing to the EDO, never cents; the cents conversion is
shown beside them. The default pattern is 7-7-5-7-5-7-9 in 47-EDO, root A3.

## Playing in: charcoal, then paint

Turn the keyboard on and play with the computer keyboard: four rows, each row
its own octave, degrees cycling across the row against the step pattern. The
mapping is implicit; there is no on-screen map. Esc turns the keyboard off.

**Play into phrase** records with a count-in and a click (quarter, eighth,
sixteenth, or triplet-eighth subdivision; the click has a volume floor and
cannot be fully muted). You can monitor raw or snapped. A tap-along latency
calibration sets your offset. Recording runs continuously until Stop; the
phrase grows only when you actually attack past its current end.

The played take is a **charcoal sketch**: raw timing, kept visible under the
grid version and never overwritten. Editing is paint strokes over it: nudge the
attack, chop or extend the end, snap the attack, then choose the ending by ear
from candidate endings (a quarter against a dotted eighth plus a sixteenth
rest, ranked simplest-rest-first), make a specific gap, delete, undo. The note
end matters as much as the attack, because one export is playable sheet music.
After a take, deviation feedback shows mean timing, scatter, and per-note
early/late in milliseconds. There is no grade.

Ties are derived from the current paint on both sides of the barline, never
stored as a flag, so editing away an early attack removes its tie everywhere:
editor, list, playback, and export.

## Phrases, saving, and assembling a song

- **Enter** pushes the phrase to the list; **Shift+Enter** pushes a copy and
  keeps editing, so you can stroke variations and push each one. Pushed copies
  are independent of later edits.
- Every phrase carries a **filename**, a structural **part** label (intro,
  verse, chorus, bridge, outro, or your own words), and a **bar number** that
  auto-advances after a push. Part labels can be relabeled in place on saved
  phrases and on playlist sections; each copy is independent.
- **Save phrase on push** is a switch. There is also a manual **Save phrase**
  button, a **Save section** button on playlist headers, and a delete button
  on each saved record. Deleting a saved phrase never touches bars already
  pushed from it.
- Each saved phrase has **Push to list**, which appends a deep copy to the
  playlist end as its own labeled section, editor untouched. Make all the
  parts first, then assemble the song in any order:
  verse-chorus, verse-chorus, bridge, verse-chorus.
- Loading a saved phrase brings a deep copy into the editor with its identity
  and settings restored, offering push-first, discard, or cancel if the editor
  is occupied.

Three kinds of save, in plain words: pushing can save inside the page; the
whole state autosaves in browser local storage and restores on reload; and
only **Download save file** writes a file to your machine, with **Open save
file** reading one back. **Clear everything** wipes playlist, editor, saved
phrases, and autosave after a confirmation that names what goes.

## Transport and tempo

Play bar, Play phrase, and Play all live in the editor. **Backslash** toggles
the phrase loop; **Shift+Backslash** plays the bar under the cursor. Each loop
pass re-reads the phrase, so a paint stroke lands on the next pass. Playback
uses a rolling lookahead, so a long piece plays as reliably as a short one.

One tempo, every control agreeing: a BPM slider and number box with arrows sit
left of Play into phrase, synced with the piece options, presets, and tap
tempo. Tempo locks during a play-in take. **Playback speed** is separate:
compose slowly at 50% and the phrase lands on the same grid positions it will
occupy at finish BPM. Speed scales playback, click, count-in, and the play-in
grid; BPM is what is stored, saved, exported, and measured against the
**600-second ceiling**. The length meter shows piece duration at finish tempo;
anything that would push past 10:00 is refused with a plain message, and a
tempo change that pushes an existing piece over warns without deleting.
**Volume** is monitoring only; WAV exports render at their own level.

## Options and voices

Every option has exactly one home. Piece options: step pattern, root (C2-B4),
meter (2/4, 2/2, 3/4, 4/4, 6/8, 9/8, 12/8, 5/4, 5/8, 7/4, 7/8), BPM.
Palettes: durations whole through 1/32 with dotted values and triplets
(switches can shrink the palette to plain values), octave, degrees, and drums
(kick, snare, hat, clap, tom, rim, all synthesized).

Voices: 32 synthesized voices, chosen per part label, sounding on keyboard
play, play-in monitoring, playback, candidate audition, and WAV export. The
default is Warm Flute.

## Exports

Scope choices: playlist plus phrase, playlist only, or editor phrase only,
with an include-drums toggle. Files are named by filename and bar count, at
finish BPM.

- **Sheet music (print & play)** — see below.
- **LilyPond (.ly)** for Frescobaldi: named pitches with quarter-tone
  alterations engraved within 25 cents of exact, exact degree and cents in
  markup, drum staff, bar checks, rehearsal marks. A version selector
  (3.3.0 default, plus 2.24.0 / 2.22.0 / 2.20.0) sets the `\version` line,
  and an annotations selector (Full / Degree only / First occurrence / None)
  controls markup density, with the exact-cents scale table in the header.
- **MIDI** with per-note pitch bend, so exact microtonal pitches survive;
  drums on channel 10, section markers included.
- **MusicXML** with fractional alter, real meter and barlines, unpitched drum
  part, rehearsal marks.
- **Composer JSON** and **Stack JSON** with exact frequencies.
- **Portable Sequence JSON** for sequencer programming: start and length in
  quarter notes, pitch in V/OCT.
- **WAV** stereo mix plus mono melody and drums stems.

## Sheet music: print and play

The proportional score: horizontal is seconds, blank is silence, no rests or
barlines in the staff. Notes are D-wedges — vertical entrance edge at the
attack, flat tail for the duration, head never over twice the tail — or, with
the **Flagged** notehead scheme, hollow whole/half heads and one, two, or
three flags for eighth, sixteenth, and 32nd notes, with dots and triplet 3s.
Notehead width is capped at the shortest note in the piece so heads never
collide.

Print scale is set by two tied sliders: **Inches per bar** and **Seconds per
inch**, locked together by the bar's duration. Readouts show bars per system,
shortest-note width, and page count; **Auto** sets the shortest note to 0.10
inch. Systems hold whole bars, leave the slack, and break early at section
ends; the scale is never stretched. An engineering-paper grid runs through
the staff: light lines every second, bolder at barlines, boldest at section
starts, bar numbers above the ruler and seconds below. A **Grid darkness**
slider runs from light to 80% gray.

Page setup: US Letter, A4, or 8x10 portrait, margins, title and composer,
page numbers, and a final annotations page with the scale table, form
timings, and legend. Print is black-on-white with exact page size and
margins; Save as PDF in the print dialog is the PDF route. The SVG download
is the same pages at true inch size with the event data embedded.

**Play score** plays the piece with a moving playhead, current section
highlighted, follow-scrolling, and click a section or system to play from
there.
