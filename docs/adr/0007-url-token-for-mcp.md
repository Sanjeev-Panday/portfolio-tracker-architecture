# 0007: URL-path token for MCP authentication
**Status:** accepted for single-user use; would change for multi-user

**Context.** The connector UI accepts a URL. Running an OAuth server for one user is disproportionate.

**Decision.** A long random token in the path, checked on every request. Compensating controls: the connector is read-only; the only write is a proposal; the token is rotated by changing one setting; the endpoint is absent from the public demo.

**Alternatives.** OAuth 2.1 with scoped, short-lived tokens, which is what I would build for more than one user.

**Consequences.** + Simple, works today. − The secret can appear in logs and history. − No per-client revocation or audit trail.
