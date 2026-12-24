# Gainshore AI Plugin

Connect **Google Antigravity**, **Claude Code** or **Claude on the web** to your Gainshore equity research workspace (`https://app.gainshore.com`) using Microsoft Entra ID sign-in.

No API keys or database credentials are required on your machine — authentication uses OAuth 2.0 (PKCE) with your Gainshore Microsoft account, and all research sets stay scoped to your user account.

---

## Install in Google Antigravity

In Antigravity chat, run:

```text
/plugin install https://github.com/SemionSheludko/gainshore-plugin
```

Or from a terminal with the Antigravity CLI:

```bash
agy plugin install https://github.com/SemionSheludko/gainshore-plugin
```

On your first Gainshore question (for example, *"List my Gainshore research sets"*), Antigravity will open your browser to sign in with your Gainshore Microsoft Entra ID account.

---

## Install in Claude Code

```bash
claude mcp add --transport http gainshore https://gainshorerankcalc.azurewebsites.net/api/mcp
```

Then run `/mcp` inside Claude Code (or `claude mcp login gainshore`) to sign in with Microsoft Entra ID.

---

## Install in Claude on the Web

1. Open [claude.ai/customize/plugins](https://claude.ai/customize/plugins) and choose **Add → Add marketplace**.
2. Enter `SemionSheludko/gainshore-plugin`, then install **gainshore** from it.
3. On the plugin's page, under **Connectors**, connect **gainshore** and sign in with your Gainshore Microsoft account.

On Team and Enterprise plans, an Owner adds the connector for the organization first.

---

## Included Capabilities

- **Discovery & Research Sets**: `search_tickers`, `list_research_sets`, `get_research_set`
- **Live Data Sync & Calculations**: `estimate_analysis_time`, `run_analysis`, `check_analysis_status`
- **Set-Level Views**: `get_signal_board`, `get_peer_benchmark`, `get_coverage_data`
- **Company Deep-Dives**: `get_company_profile`, `get_company_scores`, `get_valuation_insights`, `get_financial_statements`, `get_ratios_and_metrics`, `get_historical_prices`

> **Secondary database (`appf.gainshore.com` / `gainshore`)**: Replace `/api/mcp` with `/api/mcpf` in `mcp_config.json` (Antigravity) or `claude mcp add` (Claude Code).
