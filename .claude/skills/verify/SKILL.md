---
name: verify
description: Run Alignment from a fresh clone and play the part a change touches, to prove it works beyond scripts/check.sh. Use before calling a change to the game done.
---
1. `bash scripts/check.sh`.
2. Serve the folder: `python3 -m http.server 8000`, then open http://localhost:8000/ in the browser (opening the file directly works too).
3. Play from the first-time tutorial into the part the change touches, and watch the console: a new error means it isn't done.
4. Sound is synthesized on first interaction; a cloud browser may have no audio, so say if you couldn't hear it.
