[![make.fun · u-cukimbekk-the-daily-solana-research-formula-6210d10f](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![rank](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/akunclipsai-dot/daily-solana-research-formula/rank.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![reward](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/akunclipsai-dot/daily-solana-research-formula/reward.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f)

# The Daily Solana Research Formula

A make.fun bounty entry: a practical AI workflow formula that automates daily Solana market research and alerting — built to survive a week of real Solana data, not just to sound impressive.

## The formula

> DAILY SOLANA LOOP 07:00 UTC. 1) Helius RPC+DAS pulls watchlist txns; Birdeye gives price/OHLCV/security; DexScreener gives pair liq/vol; Jupiter Price API gives SOL price; Dune SQL gives weekly DEX trend. 2) Score: +2 if 24h vol>$1M and liq>$200k, +1 if holders +5% w/w, -2 if Birdeye flags mint/freeze authority. 3) Telegram alert only if score>=3 AND 24h move >+15% or <-10%: max 1 alert/token/6h (dedup token+signal), digest 18:00. 4) Ops: cache DexScreener; retry 3x backoff 2s/8s/30s, missing data=UNKNOWN, skip scoring; 3 failed runs page Telegram, halt — fail loud.

(572 characters, counted by running `main.py`.)

## How it works

`main.py` (Python 3.13, standard library only, deterministic — no clock, no random, no network) writes that one formula to `entry.txt` in the output directory (`$MAKEFUN_OUTPUT_DIR`, default `/output`). It validates the gate itself before writing: 1–600 UTF-8 characters, not only whitespace.

Run it:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
# wrote out/entry.txt: 572 characters
```

## Why this formula

It answers the judge's five criteria in order, inside one text:

1. **Ordered workflow** — four numbered steps, from data pull to scoring to alerting to operations.
2. **Named tools, named contributions** — Helius RPC+DAS (on-chain txns), Birdeye (price/OHLCV/security), DexScreener (pair liquidity/volume, free), Jupiter Price API (SOL reference price, free and keyless), Dune SQL (weekly DEX trend). Every tool's role is stated, so the workflow could be built without guesswork.
3. **Daily loop** — runs 07:00 UTC, checks the watchlist, triggers on score ≥ 3 plus a ±15%/−10% move, then alerts on Telegram with an 18:00 digest.
4. **Alerting design** — what (score + move), thresholds (±15%/−10%), routing (Telegram), suppression (max 1 alert per token per 6h, dedup key token+signal).
5. **Real-world handling** — cache the free tier, retry 3× with 2s/8s/30s backoff, mark missing data UNKNOWN and skip scoring, page Telegram and halt after 3 failed runs — fail loud, never silent.

## Bounty

- Bounty: [The Daily Solana Research Formula](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f) — $2 total, 10 paid places, no entry fee.
- Deadline: 9 Dec 2026, 07:05 WIB.
- Research report: `research-solana-formula.md` (tools verified against current sources, Dec 2026).
