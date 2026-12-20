# 0005: The public demo is a separate deployment
**Status:** accepted

**Context.** I wanted a live demo with no risk to real data, keys or AI spend.

**Decision.** Deploy the same codebase a second time, in demo mode, pointed at a fake-data identity. The demo deployment holds none of the privileged secrets and has AI routes disabled. Sign-in is automatic as the demo user.

**Alternatives.** (a) Switch demo mode by hostname in the main deployment; rejected: demo traffic would run beside real keys. (b) Static screenshots only; kept as a complement.

**Consequences.** + Compromising the demo yields nothing valuable. + Visitors see the real product. − A second project to maintain; platform limits on scheduled jobs per account need care.
