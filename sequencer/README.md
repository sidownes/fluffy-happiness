# Pocket tracker

A single-file groovebox: a drum machine, a bass synth and a lead synth on a vertical 16-step grid, like an old-school tracker but with tap-to-edit cells and an on-screen keyboard.
Open `index.html` in any modern browser. Nothing to install, no server.

## Using it
- **Drums**: six lanes (kick, snare, clap, hat, open hat, tom). Tap a pad to toggle a hit.
- **Bass and lead**: tap an empty slot to drop in the current note. Drag a note up or down to change its pitch within the chosen key. Tap a selected note to remove it.
- **Keyboard panel**: pick Bass or Lead, then play the piano. With "Write notes" on, each key writes a note at the cursor and moves down.
  Hold (`.`) stretches the note above it, Accent (`1`) makes a note louder and brighter, and Glide (`2`) slides into it from the previous note.
- **Computer keys**: `A` to `;` play notes (`W E T Y U O P` are the black keys), `Z`/`X` change octave, Space plays and stops, arrows move the cursor,
  Shift + Up/Down changes the selected note, Delete clears, Ctrl/Cmd + Z undoes.
- **Patterns and song**: eight patterns. In "Loop pattern" mode, picking another pattern switches at the end of the bar.
  Build a song order and use "Play song" to play the patterns in sequence.
- **Sound**: Drums (level, tune, decay per voice), Bass synth (saw or square, cutoff, resonance, envelope, decay, accent, glide, sub, drive, note length),
  Lead synth (four waveforms, detune, vibrato, attack, release and more), and Mixer (volume, echo and reverb send per track).
  Dice writes a random part in the current key; Shift moves a part one step; Octave moves notes up or down.
- **Saving**: work is kept in the browser automatically. "Save or load" copies the song as text or saves and opens a `.json` file.
  "Record" captures the output as an audio file (`.webm`, or `.m4a` in Safari).

Everything is synthesised live with the Web Audio API; there are no samples.
