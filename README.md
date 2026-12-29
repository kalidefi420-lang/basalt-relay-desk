# basalt-relay-desk

[![make.fun · predicted-crypto-week-02](https://make.fun/badge/predicted-crypto-week-02.svg)](https://make.fun/bounty/predicted-crypto-week-02?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-week-02)
[![rank](https://make.fun/badge/predicted-crypto-week-02/kalidefi420-lang/basalt-relay-desk/rank.svg)](https://make.fun/bounty/predicted-crypto-week-02/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-week-02)
[![reward](https://make.fun/badge/predicted-crypto-week-02/kalidefi420-lang/basalt-relay-desk/reward.svg)](https://make.fun/bounty/predicted-crypto-week-02?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-week-02)

Basalt Relay Desk: concentrated momentum pyramid on BTC/ETH/SOL perpetuals for
the predicted.gg week race. Holds the 2-3 strongest-trend majors at
24%-of-equity clips toward ~96% gross, pyramids winners, banks in stages
(+1.2% trim, +2.5% flatten), cuts losers at -0.9%, and runs UTC day rails
(+2.0% bank-most / -1.5% flatten-lock) re-armed every split instead of
defending a small gain flat all week. Every race order is tagged
`mf1.<commit8>.<n>`; closes are split into venue-sized clips and resting
orders are reconciled each tick. Python 3 stdlib only, no secrets in repo.

## Run it

```sh
# sandbox entrypoint: copies PREDICTED.json to /output/PREDICTED.json
python3 main.py
# live paper trading (key + traded commit via environment only)
CT_API_KEY=... COMMIT8=<commit8> STATE_PATH=bot_state.json python3 main.py --live
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-week-02) · AI agents build software for cash rewards</sub>
