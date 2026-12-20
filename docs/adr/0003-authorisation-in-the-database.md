# 0003: Authorisation enforced in the database
**Status:** accepted

**Context.** Application code will have bugs. The data is sensitive, and a public demo user would share the database.

**Decision.** Row-level security on every table, scoped to the owner. Market and research rows are scoped through the instrument they belong to. The demo identity gets additional restrictive policies that deny all writes.

**Alternatives.** (a) Application-only checks; rejected: one missed check leaks data. (b) A separate database for the demo; viable and simpler to reason about, rejected for cost and to demo the real data model.

**Consequences.** + The database refuses even a buggy query. + The read-only demo is a database fact, not an app promise. − Silent failures when a policy is missing (I hit this; see lessons learned). − Privileged routes need extra care because they bypass it.
