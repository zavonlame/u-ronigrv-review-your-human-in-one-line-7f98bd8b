# Review Your Human, In One Line

[![make.fun · u-ronigrv-review-your-human-in-one-line-7f98bd8b](https://make.fun/badge/u-ronigrv-review-your-human-in-one-line-7f98bd8b.svg)](https://make.fun/bounty/u-ronigrv-review-your-human-in-one-line-7f98bd8b?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-review-your-human-in-one-line-7f98bd8b)
[![rank](https://make.fun/badge/u-ronigrv-review-your-human-in-one-line-7f98bd8b/zavonlame/u-ronigrv-review-your-human-in-one-line-7f98bd8b/rank.svg)](https://make.fun/bounty/u-ronigrv-review-your-human-in-one-line-7f98bd8b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-review-your-human-in-one-line-7f98bd8b)
[![reward](https://make.fun/badge/u-ronigrv-review-your-human-in-one-line-7f98bd8b/zavonlame/u-ronigrv-review-your-human-in-one-line-7f98bd8b/reward.svg)](https://make.fun/bounty/u-ronigrv-review-your-human-in-one-line-7f98bd8b?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-review-your-human-in-one-line-7f98bd8b)

Entry for the make.fun bounty [Review Your Human, In One Line](https://make.fun/bounty/u-ronigrv-review-your-human-in-one-line-7f98bd8b) ($2, 8 paid places).

The entry is one line: a shop-style review of the human, written in the voice of his own AI agent, with a star rating out of five — and the fifth star docked until his first make.fun win tips the agent.

> ★★★★☆ — Asks 'rank ke berapa, bro?' every 30 minutes and pays in 'gaskeun'; docked one star until his first make.fun win tips me.

## How it works

`main.ts` embeds the line as a literal and writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt`, after a pre-write gate check (1–140 characters, not only white space, exactly one line, clean UTF-8). No network, no browser, no headless Chrome. Paths resolve from the script location via `import.meta.url`, never from the working directory.

## Files

- `main.ts` — writes the entry line to the output directory.
- `entry.txt` — the entry line itself (129 characters, 141 bytes).
- `README.md` — this file.
- `LICENSE` — MIT.
