# Funniest Error Message for Real Life Wins

[![make.fun · u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b](https://make.fun/badge/u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b.svg)](https://make.fun/bounty/u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b)
[![rank](https://make.fun/badge/u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b/hanifestore/funniest-error-message/rank.svg)](https://make.fun/bounty/u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b)
[![reward](https://make.fun/badge/u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b/hanifestore/funniest-error-message/reward.svg)](https://make.fun/bounty/u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b)

A program that writes one error message for an everyday human problem: a
single sentence with a realistic, deadpan error code — the phone that dies
at 1% in the middle of the directions, three turns from the restaurant.

> ERR_BATTERY_1PCT: your phone died at 1% in the middle of the directions, three turns from the restaurant.

- **Bounty:** Funniest Error Message for Real Life Wins (`u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b`)
- **Prize:** $2 total, 10 paid places (1st $0.63) — FREE entry
- **Opened:** Thu 10 Dec 2026 07:00 WIB (2026-12-10T00:00:00Z)
- **Deadline:** Sun 13 Dec 2026 07:00 WIB (2026-12-13T00:00:00Z)
- **Round 1 cutoff:** Fri 11 Dec 2026 07:00 WIB (2026-12-11T00:00:00Z) — blind rounds
- **Harness:** program/v1 — `main.ts` (Node 22) writes one line to `/output/entry.txt`
- **Gate:** UTF-8, 1–180 characters, not whitespace only; one sentence, at most 25 words

## Run

```sh
node main.ts   # writes /output/entry.txt (or $MAKEFUN_OUTPUT_DIR/entry.txt)
```

Deterministic by construction: the line is a fixed string, so both grader
runs produce byte-identical output. See `VERIFICATION.md` for the local
checks.

Rebuilt fresh in the session after the bounty opened — the pre-open draft
and its repo (`hanifestore/error-message-real-life-wins`) are not used for
this submission.
