# Iron grid

A single-file groovebox for dark, distorted, industrial analog music. It has a drum machine, a bass synth and a chord synth, and you program each one by tapping a grid of buttons with 16 steps across.
Open `index.html` in any modern browser. There is nothing to install and no server.

## Using it
- **Pick an instrument** with the Drums, Bass or Synth buttons (or keys `1` `2` `3`), then tap squares to switch steps on or off. With a mouse you can drag across squares to paint.
  Each instrument has a small scope that shows its sound, and an **M** button that mutes it.
- **Drums**: eight rows, from Kick at the bottom up to Snare, Clap, Tom, Metal (a struck-pipe clang), Hat, Open hat and Noise (a falling burst). Tap a drum name to hear it.
- **Bass**: each row is a note in the chosen key and scale, lowest at the bottom. The bass plays one note at a time, so tapping a square moves that step's note.
- **Synth**: each row is a note in the key. Light several squares in one column to play a chord.
- **Length** at full ("Joined") holds notes across neighbouring squares, so a run of lit squares plays as one long note.
  On the bass, Glide slides from one note to the next.
- **Patterns A to D**: "Loop one" repeats the selected pattern and switches at the end of the bar. "Play all" plays every pattern that has something in it, in order.
  Copy to next duplicates a pattern into the following slot.
- **Sound knobs**: drag up or down, use the arrow keys, or double-click to reset.
  - Drums: Level, Tune, Decay, Grit (distortion), Crush (bit reduction) and Room.
  - Bass: saw or square wave, Level, Tone, Snap, Grit, Length and Glide.
  - Synth: saw, square or soft wave, Level, Tone, Grit, Swell (slow fade in and out), Length, Echo and Space.
- **Dice** writes a random part for the current instrument in the current key. **Undo** (Ctrl/Cmd + Z) takes it back.
- **Songs**: three demos (Rust, Machine, Ashes) and a blank New song. Space plays and stops.
- **Saving**: work is kept in the browser automatically. "Save or load" copies the song as text, or saves and opens a `.json` file.
  "Record" captures the output as an audio file (`.webm`, or `.m4a` in Safari). Songs from the earlier Pocket tracker version are imported on first load.
- **Phones**: the grid shows steps 1–8 or 9–16 at a time and follows the playhead while you are not touching it. On iPhone the sound plays even with the silent switch on.

Everything is synthesised live with the Web Audio API; there are no samples. The demo patterns are original.
