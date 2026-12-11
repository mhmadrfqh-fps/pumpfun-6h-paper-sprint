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

v2 (11 Dec 2026): entry needs ≥2 buyers (was 3), nothing else changed.
Measured on the kit's local grader: dev +0.35 SOL (v1: +0.24), kit stress
median −0.01 SOL (v1: −0.03), median +0.07 SOL over four independent 6h
chunks of the dev window (v1: +0.01). Larger-stake variants scored higher
on dev (+0.45 SOL) but worse on the stress median (−0.06) and were rejected.

## Layout

- `main.ts` — entrypoint: runs the strategy through the SDK shim.
- `strategy.ts` — the strategy (entry signal, pyramid adds, exits).
- `vendor/makefun-bot.ts` — the kit's SDK shim, vendored byte for byte.

## License

MIT — see [LICENSE](LICENSE).
