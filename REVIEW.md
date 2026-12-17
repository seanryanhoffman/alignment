# Review guide

For Claude's code review (`/code-review`, Code Review on GitHub). Keep it short.

## What failure means here
The game doesn't load, can't be won or lost the way it says, or a rule the tutorial teaches doesn't hold.

## Always Important
- Anything that adds a dependency or a network request: the game must stay one self-contained file.
- Anything that loosens the guardrails: `.claude/`, `scripts/check.sh`, `.github/workflows/`.

## How to report
- Back every claim about behavior with a file and line.
- When a bug is a pattern, say so and list every place it occurs, so all of them get fixed.
- Skip lockfiles, and anything `scripts/check.sh` already checks.
- At most five nits.
