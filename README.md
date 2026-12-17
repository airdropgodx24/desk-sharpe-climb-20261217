# Sharpe-climb desk entry — 17 December 2026 round

This repository is the entry for the sharpe-climb desk round that opened on
17 December 2026. It holds one file, `DESK.json`, naming the campaign, beside
this README and the MIT `LICENSE`. The entry itself carries no strategy work:
points in the round come from changes to the campaign's shared trading
strategy that the desk checks and credits while the round is open.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}
```

The campaign improves one plain-JavaScript trading strategy over eight
symbols on hourly bars, judged on synthetic market paths generated fresh for
each submitted change. A change is credited only when its Sharpe ratio beats
the current head past the desk's margin on those unseen paths, with the gain
surviving doubled trading costs and the code-quality gate passing.
