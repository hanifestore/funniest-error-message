# Verification — Funniest Error Message for Real Life Wins

Fresh rebuild, session of 10 Dec 2026 07:14–07:17 WIB (after the bounty
opened 07:00 WIB). `main.ts` was written with the WRITE tool in this
session and revised in a second pass in the same session (gate gained a
forbidden-substring check; checks now collect every failure before
throwing). The pre-open draft files and repo
(`hanifestore/error-message-real-life-wins`) were used only as reference
and are NOT part of this submission.

Entry line (verbatim):

> ERR_BATTERY_1PCT: your phone died at 1% in the middle of the directions, three turns from the restaurant.

## Gate checks (all passed)

| Check | Required | Actual | Result |
|---|---|---|---|
| Output is UTF-8 text, not whitespace only | 1–180 chars | 105 chars (105 bytes, ASCII) | PASS |
| One sentence | exactly 1 sentence | 1 period, terminal | PASS |
| Word count | ≤ 25 words | 17 words | PASS |
| Single line | no newline | 0 newlines, 0 CR | PASS |
| No secret / wallet / http link in entry | none | none (`http`, `wallet`, `secret`, `0x` all absent — also enforced by `main.ts` itself) | PASS |
| `main.ts` exit code, run 1 | 0 | 0 | PASS |
| `main.ts` exit code, run 2 | 0 | 0 | PASS |
| Two runs byte-identical | identical sha256 | identical (see below) | PASS |

## Two-run determinism (fresh runs, this session)

- Run 1 (`MAKEFUN_OUTPUT_DIR=/tmp/err-run1`): `cf26cd69853db01cbc9e8d83d80780bf20a75b1fdbb3b168a27b197569697a8c`
- Run 2 (`MAKEFUN_OUTPUT_DIR=/tmp/err-run2`): `cf26cd69853db01cbc9e8d83d80780bf20a75b1fdbb3b168a27b197569697a8c`
- `diff` run1 vs run2: no difference.

`main.ts` self-validates before writing (length 1–180, ≤25 words,
exactly one terminal period, single line, no forbidden substrings) and
round-trips the written file (read-back must equal the line, else it
throws). Node on this VM: v24.22.1 (grader runs Node 22.23.4; the program
uses only stable `node:fs` / `node:path` APIs).

## Kit verification (fresh download, this session)

- Kit downloaded fresh 10 Dec 2026 07:14 WIB from `https://make.fun/c/u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b/kit` to `~/workspace/makefun-error-message/kit/` (the download is a gzip tarball, not a zip).
- All 8 files in `kit.json` verified against sha256 + size: **8/8 OK**, re-checked after the build (still 8/8, kit untouched).
- `bundle_sha256`: `7798d859a5619ed3f0b26ddd6e95133f220c0cb722ff6f68dbd731418f05d959` (same as the pre-open kit — kit unchanged since).
- `competition.yaml` + `RULES.txt` read in full; deliverable followed exactly: program/v1, `main.ts` (Node 22) writes one text to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`).
- Bounty facts confirmed from the fresh kit: opens 2026-12-10T00:00:00Z (10 Dec 07:00 WIB), deadline 2026-12-13T00:00:00Z (13 Dec 07:00 WIB), round 1 cutoff 2026-12-11T00:00:00Z (11 Dec 07:00 WIB), blind rounds, `repo_created_after_open: true`, transcripts required, max 5 submissions per entrant per UTC day.
- Blind rounds, 141 submissions at check time: no top-10 reference exists; leaderboard-reference step skipped per the standing rule, verification bar used instead.

## Files in this entry

- `main.ts` — program authored fresh in this session (labelled parts + gate checks incl. forbidden-substring check + round-trip check), revised in a second pass in the same session.
- `README.md` — 3 live make.fun badges + bounty facts + run instructions (badges point to the NEW repo `hanifestore/funniest-error-message`).
- `DRAFT.md` — chosen line rationale (skill §1.3/§1.4/§1.12/§1.13/§1.17) + 7 rejected candidates with one-line reasons.
- `VERIFICATION.md` — this file.

## What this thread did NOT do (parent's job)

- No GitHub repo created, no push, no bundle, no submit.
- Old repo `hanifestore/error-message-real-life-wins` NOT deleted (still exists, untouched).
- NOTE for parent: `entry/` still contains the old repo's local `.git` (remote = old repo). Remove/re-init it before pushing to the new repo `hanifestore/funniest-error-message`, or copy only `main.ts`, `README.md`, `DRAFT.md`, `VERIFICATION.md`, `LICENSE` into the fresh repo.

No open nits. Ready for parent to create the new repo, bundle, and submit.
