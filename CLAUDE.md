# Alignment

- The whole game is index.html: one file with no dependencies, every sound synthesized with the Web Audio API. Keep it that way, because GitHub Pages serves the file as it is (scripts/check.sh fails if it starts loading anything from the network).
- Done means `bash scripts/check.sh` passes. It proves the script parses, not that the game plays: for that, follow the verify skill.
