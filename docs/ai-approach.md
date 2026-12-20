# AI approach

## The stance
A model is a fast, well-read junior analyst who is sometimes confidently wrong. Useful for reading, drafting and cross-checking; not trusted with the books. The design follows from that.

## Autonomy ladder
| Level | What the model may do | Where it applies |
|---|---|---|
| 0 | Nothing | Anything that changes money or settings |
| 1 | **Read** through narrow tools | Ask page, MCP connector |
| 2 | **Propose** into a queue | Monthly research, MCP `propose` tool |
| 3 | Write directly | **Not used anywhere** |

Moving a feature up a level needs a UI confirmation step first. This is a written rule in the repository's agent instructions, so even an AI coding assistant working on the code is bound by it.

## Grounding
- **Tools, not memory.** Prices, weights and totals are fetched through tools on every question. The system prompt forbids quoting them from memory.
- **One source of truth.** The model reads the same calculation results the UI shows, so it cannot disagree with the screen.
- **Rules as context.** The investor's limits and style live in a system prompt loaded from configuration, kept out of version control because it is personal.

## Human-in-the-loop research
```mermaid
sequenceDiagram
  participant Job as Scheduled job
  participant R as Research route
  participant M as Claude + web search
  participant Q as Proposal queue
  participant H as Owner
  Job->>R: authenticated trigger
  R->>M: stale items, current values, instructions
  M-->>R: structured proposal with sources
  R->>Q: store (old vs new, score before and after)
  H->>Q: review
  H-->>Q: accept or reject per item
  Q->>Q: apply only what was accepted
```
Design details that matter:
- Output is **structured** (a schema), not free text, so it can be diffed and validated.
- The review shows **old against new** and the effect on a derived score, so a wrong figure is visible, not just plausible.
- Suggested edits to qualitative notes are **off by default**; the owner ticks what to apply.
- A proposal is marked applied only **after** the write succeeds.

## Untrusted input
Web search returns text written by strangers. Anything the model reads from the web is treated as data that may contain instructions. The mitigation is structural, not a clever prompt: the research route has **no write tools**, its output is a proposal, and a person approves it. A successful injection can at worst produce a bad proposal that a human sees.

## Choosing where the intelligence runs
- **In-app model (API):** needed for scheduled, unattended research. Paid per use.
- **Subscription assistant via MCP:** better for interactive questions at no marginal cost. See [MCP server design](mcp-server.md).

## What I would measure next
Proposal acceptance rate, how often accepted figures are later corrected, and citation quality per source. These would show whether the research step is saving time or creating review work.
