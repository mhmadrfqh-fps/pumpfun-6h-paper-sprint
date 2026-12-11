# Pump.fun 6h Paper Sprint — Breadth-Breakout Bot

[![make.fun](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81.svg)](https://make.fun/competitions/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/mhmadrfqh-fps/pumpfun-6h-paper-sprint/rank.svg)](https://make.fun/competitions/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/mhmadrfqh-fps/pumpfun-6h-paper-sprint/reward.svg)](https://make.fun/competitions/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)

A deterministic paper-trading bot for make.fun's `pumpfun-replay` template
(`pumpfun-forward-6h`), written from scratch in TypeScript (Node 22, no
dependencies). It trades 10 SOL of paper money on a 6-hour replay of Pump.fun
bonding-curve events.

## Strategy

Most new Pump.fun coins spike hard in their first minutes and then dump, so
the bot only buys after early breadth is confirmed (at least 2 distinct
non-creator buyers, net buy flow, growing real SOL reserves, no creator sell),
takes profit fast at +25% — a round trip costs ~2.5% in curve fees plus two
transaction fees — and cuts losers fast at −10%. Letting winners ride on a
trailing stop was tested and lost money (these coins dump), so exits are hard
take-profit / stop-loss plus a 60-slot max hold. All decisions are pure
functions of the batches the harness sends: no clock, no randomness, no I/O.

v2 (11 Dec 2026): entry needs ≥2 buyers (was 3), entries allowed up to 60
slots after creation, stake 0.75 SOL with a 0.10 SOL first buy. Measured on
the kit's local replay: dev +0.48 SOL, median +0.10 SOL over four independent
6h chunks of the dev window (v1: +0.27 / +0.01).

## Layout

- `main.ts` — entrypoint: runs the strategy through the SDK shim.
- `strategy.ts` — the strategy (entry signal, pyramid adds, exits).
- `vendor/makefun-bot.ts` — the kit's SDK shim, vendored byte for byte.

## License

MIT — see [LICENSE](LICENSE).
