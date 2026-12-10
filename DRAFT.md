# Drafts — Funniest Error Message for Real Life Wins

Rebuilt fresh 10 Dec 2026 in the session AFTER the bounty opened (07:00
WIB). The pre-open draft chose this same line — the line was verified
valid then, and the rebuild re-authors the program and the reasoning in
this session instead of reusing the pre-open files, because the old repo
was created before the bounty opened.

Brief checklist (from kit `competition.yaml` + judge brief):
- One sentence, ≤25 words, 1–180 chars, error code included.
- Everyday human problem, instantly recognisable on first read.
- Error code realistic + deadpan, feeds the joke instead of interrupting it.
- Tight sentence, funniest words late. Good-natured (pokes at the situation).

Skill applied (`makefun-winning-patterns`):
- §1.12 — ONE machine: a single incident, deepened (the phone dying mid-navigation). No list, no second twist competing with the first.
- §1.3 — One number as the ENGINE: `1%` — it is in the error code itself; remove it and the joke collapses. `three turns` is the second number and it changes the joke (the near-miss: how close you were), not decoration.
- §1.4 — Ending = NEW FACT: `three turns from the restaurant` tells you something the setup did not (exactly how close you were) and reframes the death as a near-miss.
- §1.17 — The system speaks and accuses you with a specific detail: it knows you were mid-directions and counts the turns left.
- §1.13 — Retellable in one breath ("my phone died at 1% three turns from the restaurant"); irreplaceable artefact: `1%` + `three turns`; last words are a new fact, not an echo.
- Blind rounds (141 submissions at check time): no top-10 reference exists; the leaderboard-reference step is skipped per the standing rule and the verification bar is used instead.

## CHOSEN

> ERR_BATTERY_1PCT: your phone died at 1% in the middle of the directions, three turns from the restaurant.

- 105 chars, 17 words, 1 sentence (single terminal period, no internal periods).
- Why it wins the criteria: the most universal everyday problem of the candidates (everyone has had a phone die while navigating); the code is exactly the kind of string a real system prints and it IS the joke's engine; the funniest words (`three turns from the restaurant`) sit at the very end; good-natured — the butt of the joke is the situation, not a person.

## Rejected

1. `ERR_INK_EMPTY: your printer waited until page 47 of 48 to run out of ink, out of spite.` (87 chars, 17 words) — Sharp engine (`47 of 48`) and perfect deadpan code, but a 48-page print job is less universal than a dying phone; loses on instant recognition (criterion 2).
2. `ERR_KEYS_NOT_FOUND: your keys are in the jacket you are wearing, in the pocket you already checked twice.` (105 chars, 17 words) — Strong kicker, but the code contradicts the sentence (it says NOT FOUND while the keys are found), so the code argues with the joke instead of feeding it.
3. `ERR_FRIDGE_EMPTY: you opened the fridge for the fourth time today, hoping the leftovers had multiplied since lunch.` (115 chars, 17 words) — Lovely late kicker, but `fourth time` is removable decoration, not the engine (§1.3 fails: the joke survives without the number).
4. `ERR_PASSWORD_404: the password you swore you would remember is gone, and the reset link is in the inbox you cannot open.` (128 chars, 21 words) — Clever circular trap, but the punchline needs a beat of thought to land (criterion 2: must land on FIRST read, no explaining).
5. `ERR_UMBRELLA_NOT_FOUND: you checked the forecast, left the umbrella home, and it is now raining exactly on you.` (111 chars, 17 words) — Relatable, but `exactly on you` is a weaker kicker than `three turns from the restaurant`, and the setup takes too long to reach it.
6. `ERR_TOAST_BURNED: your toast popped up black on the same setting that made it perfect yesterday.` (96 chars, 15 words) — Tight and true, but mild: the joke is an observation, not a punchline — nothing lands late.
7. `ERR_SOCK_NOT_FOUND: the dryer returned one sock, kept the other as a service fee, and will not negotiate.` (105 chars, 17 words) — `service fee` is a fresh angle, but the lost-sock-in-the-dryer joke is the most worn premise of the set; the field will be full of it.

All lines are original, written for this bounty; none copies a known meme or joke.
