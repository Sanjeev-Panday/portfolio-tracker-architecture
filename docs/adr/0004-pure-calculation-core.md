# 0004: A pure, dependency-free calculation core
**Status:** accepted

**Context.** The product replaced a spreadsheet, so correctness meant matching it exactly.

**Decision.** All valuation, goal, scoring, limit and technical calculations live in one module with no I/O, framework or clock. The app fetches data, calls the core and renders.

**Alternatives.** Calculations inside components or queries; rejected: untestable and duplicated.

**Consequences.** + Deterministic, unit-tested, reusable by the AI tools so the model sees the same results as the screen. + Parity with the original became a release gate. − Slightly more plumbing.
