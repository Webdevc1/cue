# Cue

A teleprompter that waits when you stop talking.

**To run it:** open `Cue.html` in Chrome or Edge. Allow the microphone if you want it to wait for your voice.

- `[Notes in brackets]` and `# titles` are shown but not counted as spoken.
- Space starts and pauses. The up and down arrows move between parts.
- After a read it tells you your real pace, so you can plan video length.

## How it is built
Everything is in the one HTML file.

- `parts()` splits the script into spoken parts and notes.
- `Track` keeps the speed right in words per minute at any text size.
- `Ear` decides when you are talking, by loudness only. It is the same one Dry Run uses.

Scripts are saved in the browser, so keep your own copy too.
