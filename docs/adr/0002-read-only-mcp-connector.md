# 0002: A read-only MCP connector
**Status:** accepted

**Context.** I wanted interactive analysis in my existing assistant without paying per API call, and without giving it write access.

**Decision.** Expose a small MCP endpoint with read tools plus one `propose` tool that feeds the same review queue as ADR 0001.

**Alternatives.** (a) Full CRUD tools; rejected on risk. (b) Only the in-app AI; rejected on cost and convenience. (c) A generic SQL tool; rejected: unbounded access and injection surface.

**Consequences.** + Zero marginal AI cost for interactive use. + Same numbers as the UI. − Can't make edits from chat. − I own the protocol surface.
