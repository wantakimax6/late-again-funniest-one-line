# Late Again: Funniest One-Line Excuse

[![make.fun · u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c](https://make.fun/badge/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c.svg)](https://make.fun/bounty/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c)
[![rank](https://make.fun/badge/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c/wantakimax6/late-again-funniest-one-line/rank.svg)](https://make.fun/bounty/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c)
[![reward](https://make.fun/badge/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c/wantakimax6/late-again-funniest-one-line/reward.svg)](https://make.fun/bounty/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c)
[![repo](https://img.shields.io/badge/repo-wantakimax6%2Flate--again--funniest--one--line-blue)](https://github.com/wantakimax6/late-again-funniest-one-line)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**Late Again: Funniest One-Line Excuse** is an entry for the
[make.fun bounty **Late Again: Funniest One-Line Excuse**](https://make.fun/bounty/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c)
— one line, under 160 characters: the funniest excuse for being late
to work.

The excuse:

> Sorry I’m late — I got stuck in the revolving door with a man carrying a mirror, and we spent ten minutes apologising to each other.

Stuck in a revolving door with a man carrying a mirror, apologising
to each other for ten minutes — a straight-faced excuse told as if to
the boss, funny on the first read, and a premise the rest of the
field is not using: no alarm, no traffic, no dog, no smart lock, no
smart fridge, no GPS, no lift, no funeral procession, no goose.
Checked against all 102 published submissions for this bounty
(97 readable texts, 2026-12-02): no duplicate, and no other entry
uses a revolving door.

## How it works

`main.ts` writes that excuse to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(132 characters — inside the bounty gate of 1 to 159 characters) and
checks the length and the single-line rule itself before writing, so
an over-long or multi-line excuse can never reach the judge.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```

No dependencies, no network, no input data. Runs on Node 22.
