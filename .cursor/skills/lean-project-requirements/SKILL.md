---
name: lean-project-requirements
description: Produces lean FRs, NFRs with metrics, and use cases for personal projects. Use when starting a project, organizing scope, writing functional or non-functional requirements, user stories, use cases, PROJECT_REQ.md, or documenting what the system must do. Do NOT use for ubiquitous language, API contracts, ADRs, data models, endpoints, or architecture decisions.
license: CC-BY-4.0
metadata:
  author: Raphael Anjos
  version: 1.0.0
---

# Lean Requirements for Personal Projects

Guides the agent to turn a vague idea into a short, actionable document: vision, functional requirements, measurable non-functional requirements, and use cases with normal flow and extensions. Goal: give development direction without bureaucracy.

## Scope and boundaries

**Include:** problem vision, FRs, NFRs (prefer metrics), optional user stories (card format), detailed use cases.

**Do not include in this skill:** glossary / ubiquitous language, API endpoints or contracts, ADRs, DDL, WebSocket, architecture diagrams. If the user asks for those, suggest another conversation or skill — do not mix them into the same artifact.

## Principles

- **Functional (FR):** what the system must do — capabilities observable by the user or by the system on their behalf.
- **Non-functional (NFR):** constraints under which the system operates — performance, security, availability, etc. Whenever possible, tie NFRs to a **verifiable metric** (number, threshold, percentage, time).
- **User story:** short card + (in conversation) details + testable confirmation criterion. Use only for features that benefit from this format; do not replace use cases.
- **Use case:** more detailed textual specification than a story — actor, numbered normal flow, extensions referencing flow steps (detail or exception/error).
- **Requirement quality:** precise, complete (for the agreed scope), consistent with each other, verifiable.

Useful NFR categories (pick only what is relevant): performance, space (disk/RAM/cache), reliability/availability (SLA, MTBF, MTTR), robustness (data loss), usability, portability, security, privacy.

Metric examples: transactions/s, response time, latency, throughput; disk/RAM usage; % availability; MTBF/MTTR; confirmation acceptance criteria for stories.

## Workflow

Execute in order. Ask short questions when information is missing; do not invent critical business rules.

### 1. Understand the idea

- Provisional project name and problem it solves (1–2 sentences).
- Who uses it (primary actor) and context (e.g. just me, family, public on the internet).
- MVP scope: what is **in** and what is explicitly **out**.

**Partial output:** Vision section (narrative paragraphs, domain style — like the trading example, no term table).

### 2. Functional requirements

- List capabilities in user language, one idea per item.
- Group by area if there are more than ~8 items.
- Avoid mixing FRs with implementation (e.g. "use Redis") — that is a technical decision, not an FR.

**Format:** numbered list or bullets; each item must be testable at a high level.

### 3. Non-functional requirements

For each NFR relevant to the MVP:

1. Constraint name (e.g. Performance).
2. Metric or criterion (e.g. p95 response below 200 ms for reads).
3. Numeric target if known; otherwise mark `TBD` and a question for the user.

Do not list generic NFRs without a criterion ("be fast", "be secure") without at least a future verification method.

### 4. Use cases (core of the document)

Prioritize flows that define the MVP (usually 3–8 use cases).

For **each** use case:

| Field | Content |
|-------|---------|
| Name | verb + object (e.g. Transfer funds between accounts) |
| Actor | who initiates |
| Objective | one sentence |
| Preconditions | optional, only if needed |
| Normal flow | numbered steps, active voice, one step = one action |
| Extensions | `Np` or `Npa` referencing step N — detail, error, cancel, or variant |
| Postconditions | optional |

**Extensions:** may elaborate a normal-flow step or handle exceptions (insufficient balance, invalid data, etc.).

Business rules specific to the case go under **Rules** beneath the use case (like the deposit/withdrawal example), not scattered in the vision.

### 5. User stories (optional)

Include this section **only** if the user asks or if it helps prioritize the backlog.

Format per item:

```text
As a [actor], I want [action], so that [benefit].

Confirmation: [high-level testable criterion]
```

Do not duplicate the entire use case in the story; the story points to the corresponding use case when one exists.

### 6. Quality review

Before delivering the document, verify:

- [ ] Each MVP FR has at least one use case or is marked as cross-cutting?
- [ ] Critical NFRs have a metric or `TBD` with a clear question?
- [ ] Flows and extensions do not contradict each other?
- [ ] No API/ADR/data model content leaked into the doc?
- [ ] Out-of-MVP scope is listed under **Out of scope**?

Present the user a summary of gaps (`TBD`) and open questions.

## Output artifact

- Create or update a single Markdown file at the project root, unless the user specifies another path.
- Default name: `PROJECT_REQ.md`.
- Full structure: read [references/output-template.md](references/output-template.md) when generating the file.

## Conversation style

- One round of questions at a time (vision → FR → NFR → use cases).
- Propose concrete drafts for the user to correct ("Does this cover X, Y, Z?").
- Keep the document **lean**: prefer fewer well-written use cases over dozens of shallow ones.

## Minimal example (excerpt)

**FR:** Report balance; Issue statement; Transfer between accounts; Pay bill.

**NFR:** Performance — balance query p95 below 1 s (TBD load). Security — authentication before any financial operation.

**Use case — Transfer funds between accounts**

- Actor: bank customer
- Normal flow: (1) authenticate … (6) ask for another transfer
- Extensions: 3a amount above balance → request new amount; 5b future date → schedule

## When to stop

Stop when the MVP is covered by vision, FRs, essential NFRs, and use cases for the main flows. Offer to iterate later (new use cases, refined NFRs) without expanding into API or architecture in this skill.
