# Lessons learned

**Silent success is the worst failure.** Accepting an AI proposal reported success, but nothing changed: the database policy refused the write and my code marked the item "applied" anyway. Fixes: add the missing policy, throw on every write error, mark applied only after the write succeeds. *Row-level security fails quietly; check results, not intent.*

**Authorisation written for one user is wrong for two.** Found when adding the demo user ([details](security.md)). *Design policies for the second user before there is one.*

**A model that looks precise and is wrong.** My first valuation model produced fair values several times the share price for fast growers, because growth was held flat for ten years. Fixes were boring: fade growth, cap forecasts, stop assuming a higher multiple later, refuse to value unreliable inputs, and write the "this should never happen" cases as tests. *Show ranges, and test absurd outputs.*

**Staleness measured the wrong way.** Pages refreshed prices on every visit because I judged "old" from the data's own date rather than the fetch time. Stepping back showed a long-term portfolio does not need live data, so refresh moved to a schedule. *Question the requirement, not just the bug.*

**Edge gate versus self-authenticating routes.** The login gate also blocked scheduled jobs and the MCP endpoint, which authenticate differently. *List the routes that authenticate themselves, and test them from outside the browser.*

**Billing models differ.** A chat subscription and an API key are billed separately. That surprise led to the MCP connector, which became the more interesting design.

**Phone testing finds what desktop never will.** Date and number inputs on iOS ignore width rules, so two-column forms overlapped.

**Lockfiles carry platform assumptions.** CI failed because a native test-runner dependency was missing from a lockfile generated on another OS.

**Publishing is a security review.** Before opening anything up I scanned the full history, found personal data in early commits, rewrote the history, and chose to publish only a write-up. *Treat "make it public" as a release with its own checklist.*

## What I'd do differently
- Write the AI trust model first (read, propose, approve), then the first feature.
- Create a fake-data user on day one, for demos and tests.
- Put the numbers that matter under tests before building screens.
- Keep screenshots from the start; they document faster than prose.
