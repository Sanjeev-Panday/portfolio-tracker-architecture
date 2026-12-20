# 0001: AI proposes, a human commits
**Status:** accepted

**Context.** A research agent with web search can produce good updates and confident errors. The data drives real decisions.

**Decision.** Models may read through tools and may *propose* changes into a queue. Only the owner's explicit action applies a change. No code path lets a model write directly.

**Alternatives.** (a) Auto-apply with an undo; rejected: errors would be applied before anyone sees them. (b) Auto-apply only "high-confidence" items; rejected: model confidence is not calibrated.

**Consequences.** + Wrong figures are visible before they matter. + A prompt-injected agent can at worst create a bad proposal. − Extra review step each month. − Needs a good review UI (old vs new, effect on score).
