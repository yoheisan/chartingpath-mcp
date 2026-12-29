# ChartingPath for Claude

**How unusual was today's move, and what followed similar moves?** ChartingPath is a remote MCP server that answers that for US stocks, ETFs and major currency pairs, always with the number of past cases and the as-of date.

It describes the past. It never gives buy or sell signals, price targets or advice.

- Website: https://chartingpath.com/use-with-claude
- MCP Registry: `io.github.yoheisan/chartingpath`
- Server URL (streamable HTTP): `https://api.chartingpath.com/functions/v1/mcp`

## Use it in Claude

ChartingPath currently works in **Claude** (claude.ai and the Claude desktop and mobile apps):

1. In Claude's connector settings, add a custom connector.
2. Paste the server URL above.
3. Sign in with a free ChartingPath account when Claude asks (Google sign-in creates one). Free accounts get 60 calls an hour.

Other MCP clients can connect and list the tools, but tool calls are answered only for Claude. This keeps every answer within our market-data licence: derived figures only, for signed-in users, never raw prices.

## Things to ask

- "Was NVDA's move today unusual, and how much of it was the market?"
- "What happened after similar drops in SPY?"
- "Give me today's market context."
- "Scan for big drops the market doesn't explain."
- "Add MSFT and AAPL to my watchlist and alert me when either makes a 95th-percentile move."
- "How did my portfolio hold up in past market shocks?"

## Tools (20)

| Tool | Title | What it does | Effect |
|---|---|---|---|
| `is_move_unusual` | Is this move unusual? | How a stock's or index's latest daily move compares with its own past 52 weeks, and how much of it was market-wide. | read-only |
| `what_happened_next` | What happened after similar moves? | What followed similar past daily moves in the same instrument after 5 and 21 sessions, with the number of cases. | read-only |
| `same_mistake_check` | Same mistake? | Before acting on a symbol, compares it with the signed-in user's own imported trading record: which conditions the symbol meets on the latest session, and how this user's past entries or exits under the same conditions turned out (median, how often, against SPY, with case counts). Needs an imported record. Describes the past; it never says whether to trade. | read-only |
| `check_action` | Anything worth a second look? | Given what the user is thinking of doing with a symbol, lists the same "worth a second look" flags as chartingpath.com. It never tells the user what to do. | records a private item |
| `market_context` | Market context | The latest session for US index stand-ins, how many large US stocks we track rose or fell, participation (including % above 50/200-day averages and any recent breadth extreme), and the count of rare moves. | read-only |
| `manage_watchlist` | Manage my ChartingPath watchlist | Add, remove or list ChartingPath watchlist symbols. Names such as Apple are resolved through instrument search; an ambiguous name returns the matching instruments instead of being added. Members and early access are unlimited up to the 500-symbol abuse cap. | changes saved settings |
| `set_alert` | Set my ChartingPath watchlist alerts | Create, update, pause, resume, soft-delete or list watchlist alerts. Choose type, symbols or whole watchlist, 90/95/99th percentile, horizon, lookback years and email daily, email weekly or Claude only. | changes saved settings |
| `manage_rules` | Manage my ChartingPath rules | List, save, pause, resume or remove the user's own close-only educational rules. Lab ids include stop_15_cash, cooling_5, trend_200_spy, breakout_252, rare_sell_21, cap_25 and rebalance_yearly. | changes saved settings |
| `check_my_watchlist` | Check my watchlist today | One calm derived table for the latest completed session: move percentage, own-year rarity, not explained by the market or moved with the market, unusual yes/no, and alerts that fired. | read-only |
| `log_decision` | Record a private decision | Record a ticker, decision and optional private reason for 30/90-session per-unit reviews. | records a private item |
| `review_my_decisions` | Review my decisions | Read the user's private 30/90-session comparisons with holding and SPY, including unfinished reviews. | read-only |
| `drawdown_check` | Drawdown check | Compare a covered ticker with its 52-week and three-year highs using percentages and historical case counts. | read-only |
| `overlap_check` | Holdings overlap | Group two to fifty covered tickers by shared one-year daily-return co-movement without exposing prices or a series. | read-only |
| `portfolio_analysis` | My portfolio analysis | Describe the signed-in user's own portfolio in their saved home currency, with verified asset/currency effects, SPY comparison, allocation and risk. Percentages and the user's own money only. | read-only |
| `stress_replay` | Stress replay | Past episodes replayed in the saved home currency with coverage; describes the past only. | read-only |
| `base_rates` | What usually followed this flag? | Read the same derived base rates as the public record, with complete counts, waiting cases and small-sample caveats. | read-only |
| `scan_market` | Scan the market | Find latest-complete-session matches with each instrument's own-history similar-day counts and 5/21-session outcomes, statistics withheld below 30 cases per horizon. Results are ordered by rarity, move size, liquidity or sector, not by past outcomes. | read-only |
| `my_saved_scans` | My saved scans | List, run, create or update the user's own saved scans (same conditions as scan_market). Email delivery uses the user's verified account preferences and one daily digest. | records a private item |
| `fx_context` | Currency focus | Home-currency comparison using at least three verified same-session major legs on both sides; under-review pairs stay withheld. | read-only |
| `daily_brief_setup` | Set up your daily brief | Return a weekday Claude task prompt using the user's saved language, currency, time and zone; never creates a task or sends anything. | read-only |

Every answer carries the as-of session, case counts, the line "Describes the past; not a signal or advice." and the data credit "Data provided by Twelve Data (https://twelvedata.com)".

## Data and privacy

- Market figures are derived from licensed Twelve Data prices: percentages, percentiles and case counts only. No raw prices or price series are returned.
- Personal tools (watchlist, alerts, rules, decisions, portfolio) act only on the signed-in user's own data.
- Results are for the user's personal, non-commercial use; do not redistribute them to other people, bots, newsletters or APIs.
- Privacy: https://chartingpath.com/privacy · Terms: https://chartingpath.com/terms

## Support

Questions or problems: open an issue in this repository, or use https://chartingpath.com.

This repository holds the public listing and documentation for the hosted server; the server itself is operated by ChartingPath.
