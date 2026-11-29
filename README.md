# Calibrated Markets — Public Market Weather & Analyst Receipts Log

> **"Probabilities, not predictions."**  
> Live Dashboard & Weekly Brief: **[https://calibrated.markets](https://calibrated.markets)** · YouTube: **[@CalibratedMarkets](https://www.youtube.com/@CalibratedMarkets)** · X: **[@Calibrated80](https://x.com/Calibrated80)**

This repository is an append-only, timestamped public ledger of **Calibrated Markets'** daily market regime gauges, primary-sourced macro indicators, and objectively graded analyst predictions.

Commit timestamps serve as immutable verification that calls and regime states were logged before future market outcomes unfolded.

---

## Repository Structure

| File | Description |
| :--- | :--- |
| [`data/latest.json`](data/latest.json) | Latest sanitized cross-asset snapshot (5 Market Weather gauges, SEC Form 4 clusters, Polymarket macro/crypto odds, and audited analyst receipts). |
| [`data/market_weather_log.csv`](data/market_weather_log.csv) | Daily UTC time-series of the 5 Market Weather states and primary underlying metrics (`date_utc` keyed). |
| [`data/analyst_receipts_log.csv`](data/analyst_receipts_log.csv) | Daily UTC summary of tracked vs. resolved analyst calls (`CORRECT`, `PARTIALLY_CORRECT`, `INCORRECT`, `PENDING`, and weighted accuracy). |
| [`data/analyst_leaderboard_latest.csv`](data/analyst_leaderboard_latest.csv) | Tracked channel scorecard for channels with 5 or more resolved directional calls. |
| [`snapshots/YYYY-MM-DD.json`](snapshots/) | Immutable daily UTC JSON snapshots preserved by date. |

---

## Primary Data Sources

All metrics published here originate from primary or public-safe sources:
* **Macro Liquidity, Recession & Rates:** Federal Reserve Balance Sheet / M2 / Sahm Rule / ICE BofA High-Yield Spreads (`FRED`) and US Treasury Constant Maturity yields.
* **Corporate Insider Activity:** Public `SEC EDGAR Form 4` officer/director purchase clusters.
* **Prediction Odds:** Public `Polymarket` macro & Bitcoin markets.
* **Bitcoin Cycle Valuation:** On-chain buyer cost basis and public spot flow metrics.
* **Analyst Accountability:** Timestamped predictions extracted from public finance & macro broadcasts and graded systematically against market resolution.

---

## Transparency & Gap Policy

* **Zero Retroactive Edits:** Historical rows in `snapshots/` and `data/*_log.csv` are never quietly revised to improve historical accuracy.
* **Missed-Day Policy:** If an automated run misses a UTC calendar day, that date remains openly visible as a gap (or explicit `gap` entry) rather than backfilled retroactively.
* **Weighted Accuracy Formula:** `weighted_accuracy_pct = ((correct + 0.5 * partial) / total_resolved) * 100`.
* **Strict Privacy Separation:** Personal portfolio holdings, balances, and broker executions are strictly excluded from this repository.

---

*Disclaimer: General educational, statistical, and informational market research only. Nothing in this repository constitutes personal financial, investment, tax, or legal advice. Past calibration accuracy does not guarantee future results.*
