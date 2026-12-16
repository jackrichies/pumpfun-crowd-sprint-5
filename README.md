# Pump.fun Crowd Sprint 5

[![make.fun bounty](https://img.shields.io/badge/make.fun-bounty-6c5ce7)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)
[![paper trading](https://img.shields.io/badge/paper-trading_only-00b894)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)
[![deterministic](https://img.shields.io/badge/bot-deterministic-fdcb6e)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)

A deterministic paper-trading bot for the make.fun Pump.fun 6H Paper
Sprint (Dec 16). No real funds, no wallet, no network: it only answers
the replay harness.

## Idea

Fresh coins that draw a tight crowd of distinct non-creator buyers in
their first few slots sometimes keep running; coins that are already
repriced, or whose opening flow is sell-heavy, are refused. Positions
are small, exits are mechanical (take-profit, stop-loss, trailing
give-back after a peak, max hold, creator-sell), and a tiny probe lane
opens only when the round-trip pace is behind the guardrail schedule.

## Run

`main.ts` is the entrypoint (Node 22.18+); `vendor/makefun-bot.ts` is
the kit SDK it builds on. Grade it with the kit's `grade-local`.

MIT licensed. Paper money only — this is not financial advice.
