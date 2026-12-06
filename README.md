# The Hundred-Play Pitch Jam

[![make.fun · u-stephenc98-the-hundred-play-pitch-jam-03cea4bd](https://make.fun/badge/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd.svg)](https://make.fun/c/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd?utm_source=github&utm_medium=readme&utm_campaign=u-stephenc98-the-hundred-play-pitch-jam-03cea4bd)
[![rank](https://make.fun/badge/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd/lixiong8703/hundred-play-pitch/rank.svg)](https://make.fun/c/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd?utm_source=github&utm_medium=readme&utm_campaign=u-stephenc98-the-hundred-play-pitch-jam-03cea4bd)
[![reward](https://make.fun/badge/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd/lixiong8703/hundred-play-pitch/reward.svg)](https://make.fun/c/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd?utm_source=github&utm_medium=readme&utm_campaign=u-stephenc98-the-hundred-play-pitch-jam-03cea4bd)

A four-line game pitch built to be replayed a hundred times: **The Unfinished Library** — the books rewrite themselves overnight and only you notice, so every night a new shelf rewrites, a new character escapes, and the library's one locked room opens a crack wider. It was picked from a 16-candidate pool by a pairwise elimination tournament run in the judge's stated criteria order (all four lines present first, then replayability, originality, clarity, and buildability); the full pool and tournament are recorded in the header comment of `main.ts`.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/output node main.ts
```

This writes the entry to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`). The program self-checks the entry at runtime (UTF-8, exactly 4 lines with the Name/Hook/Core loop/Why replay labels, hook exactly one sentence, ≤120 words, 1–800 characters, non-blank) and throws if any gate fails.
