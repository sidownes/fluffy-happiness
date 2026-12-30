# Iron grid

A single-file groovebox for dark, distorted, industrial analog music. It has a drum machine, a bass synth, a chord synth and a beat slicer, and you program each one by tapping a grid of buttons with 16 steps across.
Open `index.html` in any modern browser. There is nothing to install and no server.

## Using it
- **Pick an instrument** with the Drums, Bass, Synth or Slicer buttons (or keys `1` to `4`), then tap squares to switch steps on or off. With a mouse you can drag across squares to paint.
  Each instrument has a small scope that shows its sound, and an **M** button that mutes it.
- **Drums**: eight rows, from Kick at the bottom up to Snare, Clap, Tom, Metal (a struck-pipe clang), Hat, Open hat and Noise (a falling burst). Tap a drum name to hear it.
- **Bass**: each row is a note in the chosen key and scale, lowest at the bottom. The bass plays one note at a time, so tapping a square moves that step's note.
- **Synth**: each row is a note in the key. Light several squares in one column to play a chord.
- **Slicer** (a beat slicer): load a drum loop and it is cut into slices at its hits, so each drum hit gets its own slice. It starts with a built-in one-bar loop at 120 BPM.
  - Press **Load a drum loop** to use your own audio file (WAV, MP3, M4A and the like; the first 10 seconds are kept), or drop a file on the waveform.
    Record mic captures up to 10 seconds where the browser allows it. The Claude artifact viewer blocks the microphone, so there the button is hidden:
    record a voice memo or video on your device and load that instead.
  - The loop is laid out in order across the 16 steps straight away, so pressing Play gives you the original beat. Move squares to remix it, or press Dice to mangle it.
    **Lay out slices** puts it back in order at any time.
  - The top grid row, **Whole**, plays the entire loop; each row below plays one slice, numbered in time order. A new square cuts off the one before.
  - Each slice starts on its own step, so the beat keeps time at any song tempo without changing pitch. **Match tempo** sets the song to the loop's own speed.
  - Choose 4, 8 or 16 slices, cut **At hits** or **Evenly**. Drag the waveform's edges so it holds exactly one bar; tap the waveform to hear a slice.
    A pattern that plays the loop in order follows these changes; a pattern you have remixed keeps its slice numbers. Undo takes any of them back.
  - **Once** plays each slice through. **Repeat** loops the slice for as long as the note lasts (set by Length), which makes stutters and rolls.
- **Length** at full ("Joined") holds notes across neighbouring squares, so a run of lit squares plays as one long note.
  On the bass, Glide slides from one note to the next.
- **Patterns A to D**: "Loop one" repeats the selected pattern and switches at the end of the bar. "Play all" plays every pattern that has something in it, in order.
  Copy to next duplicates a pattern into the following slot.
- **Sound knobs**: drag up or down, use the arrow keys, or double-click to reset.
  - Drums: Level, Tune, Decay, Grit (distortion), Crush (bit reduction) and Room.
  - Bass: saw or square wave, Level, Tone, Snap, Grit, Length and Glide.
  - Synth: saw, square or soft wave, Level, Tone, Grit, Swell (slow fade in and out), Length, Echo and Space.
  - Slicer: Once or Repeat, Level, Pitch, Tone, Grit, Length (Repeat only), Echo and Space.
- **Dice** writes a random part for the current instrument in the current key. **Undo** (Ctrl/Cmd + Z) takes it back.
- **Songs**: three demos (Rust, Machine, Ashes) and a blank New song. Space plays and stops.
- **Saving**: work is kept in the browser automatically. "Save or load" copies the song as text, or saves and opens a `.json` file. A song that uses your own loop carries the sound with it.
  "Record" captures the output as an audio file (`.webm`, or `.m4a` in Safari). Songs from the earlier Pocket tracker version are imported on first load.
- **Phones**: the grid shows steps 1–8 or 9–16 at a time and follows the playhead while you are not touching it. On iPhone the sound plays even with the silent switch on.
- **Fold view**, for a phone folded partway like a small laptop (or a flip phone half open): the grid fills the top half of the screen and the controls fill the bottom half.
  The bottom half has Play, tempo, Undo and Redo, the four instruments, and three tabs: **Sound** (knobs and the beat slicer), **Pattern** (Dice, Clear, octave, patterns A to D) and **Song** (key, scale, songs, saving, recording).
  Browsers that report a fold across the screen (the viewport segments or device posture features in Chrome on foldable Android phones) switch to it by themselves.
  Elsewhere, including Safari on iPhone, press **Fold view** in the header; press **Full view** to go back. The choice is remembered.

Everything is synthesised live with the Web Audio API, including the slicer's built-in loop; the only recorded sound is whatever you load or record. The demo patterns are original.
