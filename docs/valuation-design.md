# Decision-support design: valuation

Included to show how I design analytical features, not as a recommendation tool.

**Principle:** a model that outputs one confident number is worse than one that shows its assumptions and a range.

- **Inputs are explicit and editable:** required return, exit multiple, margin of safety. Change them and the answer moves visibly.
- **Range, not point:** bear, base and bull cases.
- **Reverse view:** instead of "what is it worth", also "what growth does today's price already assume", which is often more informative.
- **Guardrails:** growth fades toward a long-run rate; forecasts are capped; the model never assumes the market pays more later; inputs that look unreliable are refused with a reason.
- **Context, not commands:** trend zones and support and resistance are shown as zones where price turned before, labelled as context for a decision the owner makes.
- **Honesty text on the page:** states what the model cannot know (for example, whether a thesis is broken).

The earlier version of this model failed in an instructive way: see [lessons learned](lessons-learned.md).
