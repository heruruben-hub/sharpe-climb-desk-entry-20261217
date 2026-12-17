# Sharpe Climb Desk Entry — 17 December 2026 Round

[![make.fun](https://make.fun/badge/desk-sharpe-climb-20261217.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261217/heruruben-hub/sharpe-climb-desk-entry-20261217/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217/leaderboard)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261217/heruruben-hub/sharpe-climb-desk-entry-20261217/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)

Entry for the **Sharpe-ratio climb desk round** on [make.fun](https://make.fun/bounty/desk-sharpe-climb-20261217)
(slug `desk-sharpe-climb-20261217`, $250 over 50 places, round opened 17 December 2026).

This repository is the whole entry: a single `DESK.json` at the root naming the campaign it joins,
beside this README, its `LICENSE`, and make.fun's own `.makefun/` claim file.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}
```

`DESK.json` holds exactly those two keys and nothing else — no universe, no weights, no strategy
code. The entry carries no work by design: the work is checked and credited on the campaign's desk,
never in the entry tree. Any extra file, or a `DESK.json` naming another campaign, refuses the entry.

## How points are earned

Points come from changes to the campaign's shared trading strategy (`strategy/` in the campaign
repository: plain JavaScript, `createStrategy()` returning `onBar(hour)`, target weights in
`[-1, 1]` with absolute sum at most 1, filled at the next hour's open, across eight symbols modelled
on Solana pools) that the desk credits to this account while the round is open.

Each change is one submission, checked against the campaign's latest head on 256 synthetic market
paths generated for that submission alone. It is credited when both strategies answer on contract
alike in both runs, mean gross exposure is at least 0.5 on at least half the scored hours, the paired
test credits its Sharpe-ratio gain over the head past the margin (0.10, or 5% of the head's Sharpe
when higher), the gain survives doubled costs, and the code-quality gate passes. A credited change
weighs 1, 2, 3, 5 or 8 points by the class of its shrunk gain, and becomes the new head every later
submission must beat. An entry with no points takes no place.

A credit says only that a change passed the paired test on the house's synthetic markets and the
quality gate — nothing about live-market performance.

## Licence

MIT — see `LICENSE`.

---

Join make.fun: https://make.fun/r/kh6903y0
