# Core-and-Dip Band Rebalancer

[![make.fun](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f/Oksidasi13/sol-1h-dec22-01/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f/Oksidasi13/sol-1h-dec22-01/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f)

Deterministic paper-trading bot for the Solana 1H Bar Paper Sprint on
[make.fun](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f),
speaking the `agent-fun/bars-replay/v1` hello/batch/orders protocol in
`main.py` (Python 3, standard library only, no network).

## Strategy

Conservative and counter-cyclical, ranked by `net_pnl` over the forward
72h window:

- **Core (45% of equity):** SOL 16%, WETH 11%, JITOSOL 11%, RAY 7% bought
  on the first tradable bar, so a straight rally is partly captured.
- **Cash reserve:** exposure is hard-capped at 70%; the rest stays in
  USDC, which caps drawdown well under the 25% guardrail.
- **Dip sleeve:** every 6 bars, symbols stretched below their 24h mean
  (volatility-normalised) with a real 6h drop get extra weight up to a
  per-symbol cap — unless they are still in free-fall, broken over 24h,
  or the whole tape is sliding (median 12h change under -3%).
- **Band rebalancing:** positions drifting more than 3.5% of equity above
  their core+dip ceiling are trimmed; non-core dip buys are sold once
  price reverts to the 24h mean; core weights are restored after dips.
- **Guards:** -6% hard stop per position with a 12-bar rebuy cooldown,
  one-third profit trim after +9%, and a crash brake that sells the dip
  sleeve (keeping the core) when the median symbol falls 4.5% in 6h.
- **Guardrail insurance:** if fewer than 8 trades have filled by bar 30
  (dead-flat tape), small core top-ups keep the trade count legal.

No clock, no randomness, no environment: the same bar stream always
produces byte-identical orders. Orders decided on a bar fill at the next
bar's open, so decisions only use bars already seen.

## Run

The grader feeds newline-delimited JSON on stdin (`hello`, then `batch`
messages, then `done`) and reads one reply line of orders per batch:

```sh
python3 main.py < stream.ndjson
```

## License

MIT — see [LICENSE](LICENSE).
