---
name: gainshore
description: >-
  Run equity research, peer ranking benchmarks, valuation scenario analysis,
  and financial statement lookups using the Gainshore MCP server. Activate
  whenever the user asks about Gainshore research sets, Signal Board rankings,
  ticker scores/grades (A+ to E-), intrinsic value scenarios, or wants to
  sync and analyze stocks in Gainshore.
---

# Gainshore Equity Research Workflow

Gainshore stores financial statements, derived metrics, peer rankings, and
valuation scenarios in Azure SQL (`gainshore2` by default), scoped to the
signed-in Microsoft Entra ID user.

## Core Workflows

### 1. Inspect Existing Research Sets First
Before starting a new calculation, call `list_research_sets` to see what the
user already analyzed.
- Use `get_research_set(ticker_set_id)` to check constituent symbols.
- Use `get_signal_board(ticker_set_id)` for the set-level overview (3/5/10-year
  peer grades, near/mid/long-term ranks, current price vs. intrinsic value, and
  valuation label).
- Use `get_peer_benchmark(ticker_set_id)` for final peer grades and per-metric-group
  rankings. Pass `include_detailed_rules: true` only when the user asks for
  individual ranking rule breakdowns.

### 2. Deep-Dive on a Single Company
For ticker-level analysis, combine:
1. `get_company_profile(symbol)` — company overview, sector, price, market cap,
   Altman Z-Score, and Piotroski Score.
2. `get_company_scores(symbol)` — annual score percentages (`-1.0` to `+1.0`),
   letter grades (`A+` best down to `E-` worst) across horizons (TTM, 1yr, 2yr,
   Near-Term, 5yr, 10yr, 15yr, Mid-Term, Long-Term), plus short-term quarterly
   diagnostics (`QoQ`, `HoH`, `3Qo3Q`, `TTM`, `ShortTerm`).
3. `get_valuation_insights(symbol)` — valuation scenarios (`POSITIVE`, `MILD`,
   `STRESSED`, `INTRINSIC VALUE`), growth trajectories (diluted EPS, FCF/share,
   owner earnings), shareholder returns, and derived per-share/equity metrics.
4. `get_financial_statements(symbol, statement, report_type, years)` and
   `get_ratios_and_metrics(symbol, period, years)` — keep `years` focused
   (default `5` for statements, `10` for ratios) so outputs stay concise.
5. `get_historical_prices(symbol, months, interval)` — prefer `weekly` or
   `monthly` unless the user specifically asks for daily closes.

### 3. Run a New Analysis (Async Sync + Calculation)
When the user wants to analyze new tickers or refresh data:
1. If ticker symbols are ambiguous, verify them first with `search_tickers(query)`.
2. Optionally call `estimate_analysis_time(tickers, year)` to set expectations.
3. Call `run_analysis(tickers, year)` (`year`: `"latest"`, `"latest-1"`, or
   `"latest-2"`). This queues a background worker that syncs up to 14 FMP
   endpoints + FX rates per ticker and executes `sp_CalculateRankMetrics`.
   Note the returned `job_id`.
4. Poll `check_analysis_status(job_id)` until `status` is `"completed"` or
   `"failed"` (typically 20–120 seconds, but large sets of new tickers can take
   much longer; use `tickers_synced` to report progress). If it failed, tell the
   user the `error` and stop polling. If there is a `data_warning`, tell the user
   which downloads failed, because results may use old or missing data.
5. Once completed, use the returned `ticker_set_id` to fetch `get_signal_board`
   and summarize the results. The new set is automatically saved to the user's
   account on `https://app.gainshore.com`.

## Domain Conventions & Caveats
- **Letter grades**: `A+` (strongest) → `A` → `A-` → `B+` → `B` → `B-` → `C+` →
  `C` → `C-` → `D+` → `D` → `D-` → `E` → `E-` (weakest).
- **`calendarYear` is fiscal year**: e.g., a quarter ending in September may be
  recorded under the next fiscal year. Compare cross-company timing using `date`
  when exact calendar alignment matters.
- **Peer rankings require 2+ tickers**: A single-ticker analysis still computes
  all company dashboard scores, grades, trajectories, and valuation scenarios,
  while peer ranking tables (`f_rank_*`) are populated for sets of 2 or more
  tickers.
- **Currency**: Check `currency` in `get_company_profile` /
  `get_financial_statements`; valuation trajectories and scenarios already adjust
  for stored FX rates when reporting and trading currencies differ.
