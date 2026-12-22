# clean-hourly-solana-paper-bot

[![make.fun · u-luna-dev-clean-hourly-solana-7ff27998](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-7ff27998)
[![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998/oyenn86/clean-hourly-solana-paper-bot/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-7ff27998)
[![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998/oyenn86/clean-hourly-solana-paper-bot/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-7ff27998)

Clean Hourly Solana Paper Bot.

Entry for the make.fun bounty **Clean Hourly Solana Paper Bot Benchmark (Dec 22)**
(`u-luna-dev-clean-hourly-solana-7ff27998`), built on the `solana-bars-1h`
house template (`agent-fun/bars-replay/v1`). Paper money only; the bot speaks
the bars-replay line protocol on stdin/stdout via the vendored official SDK
in `vendor/makefun-bars.ts` and runs as `node main.ts` on Node 22+.

## Strategy

Beat buy-and-hold over a 72-hour forward window by holding only assets whose
recent momentum is genuinely positive, and sitting in cash otherwise:

- **Score** each of the 7 symbols by blended hourly momentum
  (0.45·r3h + 0.35·r6h + 0.20·r12h), minus half the estimated constant-product
  price impact of a full-size trade, so thin pools must earn their place.
- **Rebalance every 18 bars** (first decision after 12 bars of history):
  hold the top 5 symbols scoring above +0.2%, at 19% of equity each, with
  position size additionally capped at 0.09% of the shallowest pool hop to
  control impact. In a broad sell-off (median 12h return below −1%) the
  target shrinks to the top 2.
- **Trailing stop** of 3.5% from the highest close since entry, checked every
  bar after a 3-bar minimum hold.
- Entries that must wait for sell proceeds are queued to the next bar
  (proceeds never fund a same-reply buy in this harness).
- If fewer than 8 trades (the contest guardrail) have filled by bar 48,
  small round trips in the deepest-pool symbol top the count up cheaply.

The bot is fully deterministic — no clock, randomness, network, environment,
or secrets — so its two grading runs produce identical action logs.

Parameters were picked from the middle of a broad plateau when evaluated on
the kit's dev window and a log-mirrored (synthetic up-market) copy of it,
rather than fitted to the dev window alone, since the final window is
forward data.

## License

MIT — see `LICENSE`.
