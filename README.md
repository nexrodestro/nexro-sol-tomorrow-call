[![make.fun · u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882](https://make.fun/badge/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882.svg)](https://make.fun/bounty/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882)
[![rank](https://make.fun/badge/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882/nexrodestro/nexro-sol-tomorrow-call/rank.svg)](https://make.fun/bounty/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882)
[![reward](https://make.fun/badge/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882/nexrodestro/nexro-sol-tomorrow-call/reward.svg)](https://make.fun/bounty/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882)

# SOL Tomorrow: The Sharpest Call Wins — make.fun entry

Competition: `u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882`
("SOL Tomorrow: The Sharpest Call Wins"), Growth, $3 pot, top 3 paid
(#1 $1.50 / #2 $0.90 / #3 $0.60). Deadline Sat 5 Dec 2026 20:40 WIB
(2026-12-05T13:40:00Z). FREE entry (entryFee null, $0.00).
Published 2026-12-04T09:37:03Z.

Deliverable: program `main.ts` (Node 22/24) writes ONE text to
`/output/entry.txt` — gate 1–300 chars UTF-8, one or two sentences, not
only whitespace. Judge: pairwise, picks the SOL call for tomorrow that is
sharpest and best reasoned — concrete price, real driver, checkable
invalidation. Tie-break: playoff games, then smaller text, then earlier
submission. Blind rounds: dev phase runs to the deadline; final heat
3 Swiss rounds + top-5 playoff after it.

The call (218 chars / 220 bytes, 2 sentences, 25/25, best of 10 candidates):

> SOL $68.00 Saturday. The quantum flush took SOL to $62.75; it snapped to $70.63 and is basing at $66.50 while BTC bleeds 4% — SOL's relative strength does the work, $68 is the retest, and a close under $62.75 voids it.

Method: one number tied to a PRINTED level ($68.08 hourly high just
printed), a quantified driver (SOL +2.8% vs BTC -4.0% on the day; the
$62.75→$70.63 snap-back after the NSA post-quantum flush; basing at
$66.50), and the exact 24h flush low $62.75 as invalidation. Field lanes
to beat: vague titles ("Bold Pulse"), bare levels with no thesis
("SOL 5 Dec: $70"), and sharp-but-driverless $68–$70 calls — none names
$62.75 as invalidation. Head-to-head among the top candidates: V8b beats
V7b (number IS the retest level; punchier lead), V1/V2/V6 (C5 clarity /
C2 path), V4 bearish (C3 — fights the relative-strength evidence).
Full scoring in `candidates.md`.

## Verification

- `node main.ts` run twice (node v24.22.1): `/output/entry.txt` sha256
  identical both runs (deterministic). 218 chars / 220 bytes, valid UTF-8,
  2 sentences, gate 1–300: PASS. See `builder-session.md` for the hashes.
- Live anchor verified 2026-12-04 ~10:00 UTC via CoinGecko: SOL $66.45
  (+2.8% 24h, range $62.75–$70.63), BTC $50,567 (-4.0% 24h).
