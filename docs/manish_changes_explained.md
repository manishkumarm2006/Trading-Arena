# Manish Kumar Trader: Changes Explained Simply

This document explains the additions made for **Manish Kumar** to participate in
the Trading Arena with a custom AI Trader and a small research team.

## The simple idea

Before these changes, every participant used the same basic Trader flow.
Manish now has a dedicated Trader that can ask four specialised AI Researchers
for different views before it decides whether to buy, sell, or do nothing.

```mermaid
flowchart LR
    A[Trading Arena starts Manish's Trader] --> B[Manish Trader checks account and portfolio]
    B --> C[Research Coordinator]
    C --> D[News Researcher]
    C --> E[Company Researcher]
    C --> F[Price Trend Researcher]
    C --> G[Risk Researcher]
    D --> H[One combined research brief]
    E --> H
    F --> H
    G --> H
    H --> I[Manish Trader makes a recommendation]
    I --> J[Trading Arena account system records a simulated trade]
```

The important boundary is:

- **Researchers** collect facts and warnings. They do not place trades.
- **Manish Trader** considers the research, portfolio, cash and strategy, then
  decides what to recommend.
- **Trading Arena** continues to own the account, dashboard and simulated
  trade execution. The custom Trader does not access a real brokerage account.

## What was changed

| File or area | Plain-language explanation |
| --- | --- |
| `backend/roster.py` | Added Manish Kumar to the list of Arena participants and gave him a clear, risk-aware investment strategy. |
| `backend/manish_trader.py` | Created Manish's custom Trader. This is the decision-maker that receives the account information and the final research brief. |
| `backend/researchers/manish_research_team.py` | Created the four Researchers and the Coordinator that combines their findings into one short, usable brief. |
| `backend/trading_arena.py` | Tells the Arena to use `ManishTrader` for Manish Kumar, while all other participants keep using the normal Trader. |
| `backend/mcp_servers.py` | Gives the Trader and Researchers the correct tools: account/market tools for the Trader, and web/news/memory tools for research. |
| `backend/runtime_commands.py` and `backend/accounts_client.py` | Makes sure supporting local tools such as `uv`, `uvx` and `npx` can be found when the Arena starts its helper services. |
| `.env.example` | Shows that a Tavily API key is needed for web research, without putting any real key into Git. |
| `docs/configuration.md` and `docs/running.md` | Notes that Node.js and `npx` are needed for the research helper services. |
| `tests/test_manish_workflow.py` | Adds automatic checks that the special Manish flow is connected correctly. |
| Other `docs/` files | Add the technical design, workflow details and a general architecture view for future reference. |

## The four Researchers

Each Researcher has one job. This prevents one AI from trying to do everything
at once.

| Researcher | What it looks for | Why it helps |
| --- | --- | --- |
| News Researcher | Recent company news, events and market sentiment | Finds fresh information that may affect the share price. |
| Company/Fundamentals Researcher | Revenue, profit, earnings and business quality | Checks whether the underlying company appears financially healthy. |
| Price Trend Researcher | Current price, past prices and price movement | Shows whether the market is moving up, down or sideways. |
| Risk Researcher | Risks, uncertainty, concentration and reasons not to trade | Helps avoid impulsive or overly risky decisions. |

They work at the same time to make the workflow faster. Their findings are then
shortened and combined by the Coordinator. This keeps the final decision
focused and avoids sending a very large amount of text to the Trader.

## What happens in one trading cycle

1. The Trading Arena starts Manish Kumar's Trader.
2. The Trader checks the simulated cash balance, portfolio and previous trades.
3. The Trader asks the Research Coordinator to investigate a possible share or
   market question.
4. The Coordinator asks all four Researchers for their separate findings.
5. The Coordinator returns one combined research brief, including risks and
   uncertainty.
6. The Trader uses that brief together with Manish's strategy and account
   position to decide: **buy, sell, hold, rebalance, or do nothing**.
7. If a simulated trade is approved by the normal Arena process, the central
   account system records it and the dashboard can show the result.

## What Manish needs to provide locally

Keep these only in the local `.env` file. Do not upload them to GitHub.

```text
OPENAI_API_KEY=...
TAVILY_API_KEY=...
```

`OPENAI_API_KEY` lets the AI Trader and Researchers reason about information.
`TAVILY_API_KEY` lets the research team search for recent web information.

Node.js (which includes `npx`) is also required because two research helper
services run through it.

## What did not change

- This does **not** connect to a real broker or spend real money.
- This does **not** change other participants' Traders.
- Manish's API keys, local account database and local AI memory are excluded
  from Git and were not pushed to GitHub.
- The central Trading Arena still controls accounts, dashboard and simulated
  trade records.

## Where to make future changes

| If you want to change... | Main file to edit |
| --- | --- |
| Manish's investment style | `backend/roster.py` |
| What the Trader is allowed to decide | `backend/manish_trader.py` |
| The jobs or instructions of the Researchers | `backend/researchers/manish_research_team.py` |
| Which tools each role can use | `backend/mcp_servers.py` |
| The overall technical plan | `docs/manish_multi_researcher_workflow.md` |

For a more technical description, see
[`manish_multi_researcher_workflow.md`](manish_multi_researcher_workflow.md).
