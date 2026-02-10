# Pine Seeds — Bitcoin Hyper Levels

TradingView Pine Seeds data feed for [Bitcoin Hyper](https://www.youtube.com/@BitcoinHyper) support/resistance levels.

## Usage

In TradingView Pine Script v6:

```pine
s1 = request.seed("Yellow-Cake", "BTC_HYPER_LEVELS", "s1")
```

## Structure

- `BTC_HYPER_LEVELS/EOD.csv` — End-of-day level data

## Updating

```bash
./scripts/update-pine-seed.sh --s1 67900 --s2 68200 --s3 64000 --s4 60000 --s5 50000 --r1 69000 --r2 85000 --r3 100000
```
