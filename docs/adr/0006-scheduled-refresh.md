# 0006: Scheduled refresh instead of refresh-on-open
**Status:** accepted

**Context.** The first version refreshed prices whenever the overview opened. It was slow, wasteful and, because of a bug in judging staleness, ran on every visit.

**Decision.** Refresh twice per weekday on a schedule, with a manual button for exceptions. Pages read stored data.

**Alternatives.** Live quotes; rejected: a long-term portfolio does not need them and the data source is unofficial.

**Consequences.** + Fast pages, predictable load. − Prices can be hours old; each page shows its price date.
