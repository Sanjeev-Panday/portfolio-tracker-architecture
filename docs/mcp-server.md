# MCP server design

## Goal
Let an assistant such as Claude query my portfolio in conversation ("which positions break my limits?", "which research is stale?") without an API bill, and without any way to change my data.

## Shape
A small HTTP endpoint implementing the Model Context Protocol (JSON-RPC over HTTP), written by hand to keep the surface tiny and the behaviour obvious.

```mermaid
flowchart LR
  A[Assistant] -->|JSON-RPC, secret in path| E[MCP endpoint]
  E --> V{Token valid?}
  V -- no --> X[404]
  V -- yes --> T[Tool dispatcher]
  T --> R[Read tools]
  T --> P[propose tool]
  R --> DB[(Database, read only)]
  P --> Q[(Proposal queue)]
```

## Tool surface
- **Read:** portfolio summary, holdings, limit alerts, goal progress, a single note, list of notes, switches, investments, stale research.
- **One write-like tool:** `propose` an update to research figures. It only inserts into the review queue.
- Nothing can approve, apply, edit, delete or change settings.

Tool descriptions state units and rules ("all values in GBP", "use these tools for every number"), because the description is part of the prompt the model sees.

## Design decisions
| Decision | Why | Cost |
|---|---|---|
| Read-only by default | A connector with write access to financial data is a liability even when it works | Cannot "just fix it" from chat |
| Proposals instead of writes | Keeps the human-approval invariant intact | Extra review step |
| Return computed results, not raw tables | Same numbers as the UI; fewer tokens; fewer chances to mis-add | Less flexible queries |
| Hand-written server | Tiny surface, no framework magic, easy to audit | I own protocol compatibility |

## Authentication, and its honest limits
The endpoint is protected by a **long random token in the URL path**. That suits a single-user personal tool: no OAuth server to run, works with a connector UI that takes a URL.

Known weaknesses, and how I treat them:
- URLs end up in logs, history and screenshots. → The connector is read-only, so a leaked URL exposes data but cannot change it. Rotating the token is one setting.
- No per-client identity or revocation granularity. → Acceptable with one user; not with several.
- **For a multi-user or shared service I would use OAuth 2.1 with per-client scopes and short-lived tokens**, which the MCP specification supports, and log every tool call with the caller.

## The endpoint's database access
It uses a privileged client because there is no browser session. That makes it the most sensitive route in the system. Mitigations: it exposes only fixed, parameter-light queries; it never accepts SQL or table names from the caller; and it is absent from the public demo deployment.

## Testing
I tested it from a real assistant, not just by calling it: ask a question, check the figures against the screen, then try to make it do something it shouldn't (change a value, reveal a secret). It should fail safely every time.
