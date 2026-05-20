# Template — PROJECT_REQ.md

Use this structure when generating the artifact. Replace placeholders; remove empty optional sections.

```markdown
# [Project Name]

## Vision

[2–4 paragraphs: problem, who uses it, main system behavior in domain language. No glossary table.]

## MVP scope

**Includes:**
- [item]

**Out of scope (for now):**
- [item]

## Functional requirements

1. [Observable capability]
2. [Observable capability]
...

## Non-functional requirements

| Constraint | Metric / criterion | Target |
|------------|-------------------|--------|
| Performance | e.g. response time p95 | [value or TBD] |
| Availability | e.g. monthly % uptime | [value or TBD] |
| Security | e.g. authentication required before … | [criterion] |
| Privacy | e.g. data X not exposed in logs | [criterion] |

(Add rows only for relevant categories: space, reliability/MTBF/MTTR, robustness, usability, portability.)

## User stories (optional)

### [Short title]

As a [actor], I want [action], so that [benefit].

**Confirmation:** [testable criterion]

_Related use case:_ [Use case name, if any]

## Use cases

---

### [Name — verb + object]

**Actor:** [who]

**Objective:** [one sentence]

**Preconditions:** [optional]

**Normal flow:**

1. [step]
2. [step]
...

**Extensions:**

- **2a** — [condition]: [behavior]
- **3a** — [error/exception]: [behavior]

**Rules:**

- [verifiable business rule]
- [verifiable business rule]

**Postconditions:** [optional]

---

(repeat for each use case)

## Open items (TBD)

- [open question or decision]
```

## Notes for the agent

- In use cases inspired by trading-style APIs, document **conceptual inputs/outputs** only if they aid clarity (e.g. "account must exist") — do not list HTTP endpoints.
- Extension numbering: always reference the normal-flow step (`3a`, `5b`).
- If the project is very small (≤3 FRs), a single aggregated use case may suffice; do not inflate sections.
