# Security and threat model

Small system, high sensitivity, a public demo beside it. I modelled it the way I would a larger one.

## Assets
Holdings and balances; research and investing rules; the keys that reach them (database privileged key, scheduled-job secret, AI key, MCP token).

## Actors and trust boundaries
```mermaid
flowchart LR
  O[Owner] --> APP
  V[Public demo visitor] --> DEMO[Demo deployment]
  W[Web content the model reads] -.untrusted.-> LLM
  subgraph Trusted
    APP[Main app] --> DB[(Database)]
    JOBS[Scheduled jobs] --> DB
  end
  DEMO --> DB
  LLM[Model] --> TOOLS[Narrow tools] --> DB
```

## Threats and controls
| Threat | Control |
|---|---|
| Stranger reaches the app | Single allowed identity, enforced server-side on every request; sign-ups disabled at the identity provider |
| Application bug leaks another user's rows | **Row-level security on every table**; the database refuses even if the code is wrong |
| Second user (the demo) can see or change owner data | Owner-scoped policies, plus **restrictive deny-write policies** for the demo identity |
| Secrets leak | Secrets only in deployment environment variables; never in the repository, chat or client bundle; repository history audited before publishing |
| Scheduled endpoints abused | Shared bearer secret, privileged route isolated from the user-facing app |
| Prompt injection via web search | No write tools on the research path; output is a proposal that a human reviews |
| Model invents numbers | Tools return values; prompts forbid quoting memory; UI shows old against new |
| Runaway AI cost | AI keys absent from the demo; spend cap on the provider account; interactive use via subscription |
| Public demo abused | Read-only by database policy, no privileged keys, AI routes return 403, sign-in is automatic so there are no credentials to guess |
| Personal data in a public repository | Profile loaded from configuration; history rewritten and audited; the public write-up contains no code |

## Defence in depth, by layer
1. **Edge:** gate every request to a single identity.
2. **Application:** validate inputs; keep privileged paths minimal.
3. **Database:** row-level security as the last line.
4. **AI:** narrow tools, structured output, human approval.
5. **Process:** secret scanning of full history before any publication.

## A real finding
When I added a second user for the demo, I found two policies that let *any* signed-in user read market and research data, and write research rows. With one user it was harmless; the moment a second identity existed it was a flaw. I replaced them with owner-scoped policies and tested the demo identity directly: it saw none of the owner's rows and its writes changed nothing.

**Takeaway:** write authorisation as if a second user already exists, and test with that user before you need to.

## Residual risks I accept
- URL-token auth on the MCP endpoint (see [MCP server design](mcp-server.md)).
- Reliance on an unofficial market-data source for prices (reliability, not confidentiality).
- A single owner means no separation of duties.
