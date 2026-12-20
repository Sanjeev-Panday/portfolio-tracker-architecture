# Architecture

## Context
Single owner, one app, small data (hundreds of rows), high sensitivity (it describes someone's wealth), and three ways an AI touches it. The architecture optimises for **safety and clarity over scale**.

## Building blocks
```mermaid
flowchart TB
  subgraph Presentation
    UI[Responsive UI: sidebar on desktop, tab bar on phone]
    PM[Privacy mode: masks amounts client-side]
  end
  subgraph Application
    SC[Server components: load and render]
    SA[Server actions: validated writes]
    CALC[Calculation library: pure functions, no I/O]
  end
  subgraph AI
    ASK[Ask: read-only tool loop]
    RESR[Research: web search, proposals]
    MCPS[MCP endpoint]
  end
  subgraph Data
    PG[(Postgres)]
    RLS[Row-level security]
    Q[(Proposal queue)]
  end
  UI --> SC --> CALC
  UI --> SA --> PG
  SC --> PG
  ASK --> PG
  MCPS --> PG
  RESR --> Q
  MCPS --> Q
  PG --- RLS
```

## Key structural choices
- **Pure calculation core.** Every figure on screen comes from one dependency-free module: valuation, goal path, scoring, limit checks, technical levels. It has no database, framework or clock, so it is deterministic and unit-tested. The app fetches data, calls it, and renders.
- **Server-first rendering.** Pages are server components. The browser gets finished HTML and only small interactive islands (sortable tables, charts). Secrets and queries never reach the client.
- **Two kinds of database access.** A user-session client under row-level security for the app; a privileged client only in a few server routes that have no user session (scheduled jobs, the MCP endpoint). Each privileged route authenticates itself.
- **Scheduled work is external to the request path.** Price refresh runs on a cron; monthly research runs as a GitHub Action calling an authenticated endpoint. Page loads never wait on third parties.

## Data flows
**Prices:** cron → market data provider → store latest quote and daily history → pages read from the database.
**Research:** monthly job → research route → Claude with web search → structured proposal → review queue → human accepts or rejects → applied.
**Ask:** question → model → read-only tool calls → grounded answer, with limits flagged.
**MCP:** assistant → authenticated endpoint → read tools (or a proposal) → same queue.

## Environments
| | Main app | Public demo |
|---|---|---|
| Deployment | Own project | Separate project, same codebase |
| Data | Owner's | A fake-data user, read-only by database policy |
| AI | On | Off |
| Privileged keys | Present | **Absent** |
| Sign-in | Owner only | Automatic as the demo user |

## Non-functional notes
- **Scale:** irrelevant by design; chosen for correctness and cost (free tiers).
- **Availability:** a stale price is acceptable, a wrong number is not. Unpriced items are excluded from totals and flagged.
- **Cost control:** the Claude API is billed separately from a chat subscription, so the in-app AI is optional and capped, and the MCP route lets a subscription do the interactive work.
- **Observability:** minimal by choice. Errors surface in the UI rather than being swallowed (see lessons learned on silent failures).
