# Sharpe-ratio climb desk round: Thursday 17 December 2026

[![make.fun bounty](https://make.fun/badge/desk-sharpe-climb-20261217.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261217/Shanumameyra/desk-sharpe-climb-20261217/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261217/Shanumameyra/desk-sharpe-climb-20261217/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)

This repository is the entry for the sharpe-climb desk round on make.fun
(`desk-sharpe-climb-20261217`, $250 over 50 places, round opened
17 December 2026, entries close 24 December 2026 12:00 UTC).

The entry is one file, `DESK.json`, naming the campaign it joins:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}
```

The entry carries no work. Points in this round come only from changes to
the campaign's shared trading strategy that the sharpe-climb desk credits
to the account while the round is open: each credited change weighs
1, 2, 3, 5 or 8 points by the class of its shrunk Sharpe-ratio gain over
the current head, as decided by the desk's paired test on 256 synthetic
market paths generated for that submission alone. An entry with no
credited changes takes no place.

Join with:

    makefun desk join --campaign sharpe-climb

Licensed under the MIT License; see `LICENSE`.
