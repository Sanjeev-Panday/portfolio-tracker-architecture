# Designing an AI-assisted personal finance system

An architecture write-up of a system I designed and built end to end: a private portfolio tracker with Claude integrated as an analyst, a research assistant and a connected tool. It covers the decisions behind it, not the code.

**Live demo:** [demo.panday.uk](https://demo.panday.uk) (made-up holdings, real market prices, read-only, AI features switched off)

![Overview](assets/overview.jpg)

## Why this exists
A spreadsheet I relied on outgrew itself. I replaced it with an app, and used the project to work through problems I care about as an architect and AI engineer: how much autonomy to give a model, how to keep a single-user system safe when it gets a second user, and how to make AI output something you can trust enough to act on.

## What is interesting here
| Topic | The question | Read |
|---|---|---|
| **AI trust model** | What may the model read, propose and change, and who approves? | [AI approach](docs/ai-approach.md) |
| **MCP server** | How do you expose a private system to an assistant without an API bill or write access? | [MCP server design](docs/mcp-server.md) |
| **Security** | What are the real threats for a small, public-facing, single-user system with AI in it? | [Security and threat model](docs/security.md) |
| **System design** | How do the pieces fit, and why? | [Architecture](docs/architecture.md) |
| **Decisions** | The trade-offs, with alternatives I rejected | [Decision records](docs/adr/) |
| **Failures** | What broke and what I changed | [Lessons learned](docs/lessons-learned.md) |

## The system in one picture
```mermaid
flowchart LR
  subgraph Client
    B[Browser / phone]
    CA[Claude app]
  end
  subgraph Vercel
    APP[Next.js app<br/>server components + actions]
    ASK[Ask route<br/>read-only tools]
    RES[Research route<br/>web search, proposes only]
    MCP[MCP endpoint<br/>read tools + propose]
    CRON[Scheduled price refresh]
  end
  subgraph Supabase
    DB[(Postgres + RLS)]
    AUTH[Auth]
  end
  B --> APP --> DB
  B --> AUTH
  B --> ASK --> LLM[Claude API]
  ASK --> DB
  GH[GitHub Action, monthly] --> RES --> LLM
  RES --> Q[(Proposal queue)]
  CA --> MCP --> DB
  MCP --> Q
  Q -->|human accepts| DB
  CRON --> MKT[Market data] --> DB
```

## Principles I designed to
1. **AI can read and propose; a human commits.** No model has a path to write data unreviewed.
2. **Numbers come from the database, never from model memory.** Tools return values; prompts forbid quoting from memory.
3. **Authorisation lives in the data layer**, not only in application code.
4. **Smallest blast radius.** Secrets are scoped per deployment; the public demo runs with none of the real ones.
5. **Test the maths, not just the screens.** Parity with the original spreadsheet was a release gate.

## Stack
Next.js 16 and TypeScript on Vercel, Supabase (Postgres, Auth, row-level security), the Claude API with tool use and web search, a hand-built Model Context Protocol server, GitHub Actions for scheduled work.

## About
I'm a technical architect working on AI-enabled systems. This is a hobby project, built with Claude as a pairing partner. It is not investment advice, and the application code is private.
