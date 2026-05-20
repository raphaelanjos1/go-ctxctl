# ctxctl — Context Control CLI

## Vision

Developers working with LLMs need to see and control **context in real tokens**, not word estimates or heuristics like the “Caveman SKILL.” Without a BPE tokenizer aligned to the model, truncation policies and file packing stay opaque: the prompt can exceed the window, cost more than necessary, or drop the wrong sections without deterministic feedback.

**ctxctl** is a Unix CLI, composable in pipes, that exposes real BPE counting, model profiles with per-role budgets (system/user/assistant), explicit truncation, and file packing within a token limit. The primary actor is the developer (local use and scripts/CI), in prompt-preparation flows before calling APIs or agents — without replacing an HTTP gateway in this phase.

Desired behavior follows Unix philosophy: input from stdin or files, output on stdout, predictable exit codes, **audit** mode (report usage and violations without changing essentials) and **enforce** mode (apply policy and emit the adjusted artifact). The project also serves as a Go and context-engineering lab for portfolio work, with verifiable numbers and named policies.

## MVP scope

**Includes:**

- Understanding and demonstration of BPE (vocab + merges), with a visual reference tool (tiktokenizer) and working integration via **tiktoken-go** for at least one encoding (e.g. `cl100k_base`).
- **ModelProfile**: model → encoding mapping, context window, output reservation, per-role counting (system, user, assistant, etc.).
- CLI with subcommands (`count`, `truncate`, `pack`), stdin reads, stdout writes, consistent flags and exit codes.
- **truncate**: configurable truncation strategies (e.g. keep system + tail, drop middle) with a `--max` token limit.
- **pack**: file ranking by relevance/heuristic, greedy knapsack-style selection under a `--max` budget, system prompt and file globs.
- Conceptual pipeline: Source → Normalize → Count → Policy → Render.
- Automated tests (incl. golden files) for counting and stable outputs.

**Out of scope (for now):**

- HTTP server, OpenAI-style proxy, SSE/streaming, vLLM, queues, rate limiting, Prometheus metrics.
- Embeddings, RAG, persistent memory (`memctl`), spec runner (`specrunner`), intercept proxy (`llmproxy`).
- LLM summarization to fit the budget (may be a future experiment behind an explicit flag).
- Full chat templates per provider (nice-to-have post-MVP).
- Reimplementing BPE “from scratch” as the production library — production path uses a wrapper; BPE study is pedagogical and for validation.

## Delivery plan (phases)

Reference implementation order (not a rigid weekly calendar):

| Phase | Focus | Verifiable deliverable |
|-------|--------|-------------------------|
| 1–2 | BPE + visual reference + tiktoken-go | Encode/decode and basic counting with `cl100k_base` (or chosen encoding); notes/README linking tiktokenizer to observed behavior |
| 3 | ModelProfile + per-role counting | Per-model profile with window, output reserve, and per-role breakdown on structured prompts |
| 4 | CLI skeleton | `cobra`, stdin/stdout, skeleton subcommands, exit codes, pipe smoke test |
| 5–6 | Truncation | Implemented strategies + working `ctxctl truncate` with golden tests |
| 7–8 | Pack | File ranking + greedy knapsack + working `ctxctl pack` with tests |

## Functional requirements

### Tokenization and model

1. Integrate a BPE tokenizer via a Go library (tiktoken-go) for encode, decode, and token counting on arbitrary text.
2. Support at least one encoding in the MVP (initial target: `cl100k_base`), with a clear path to add others.
3. Maintain a **ModelProfile** per model identifier: associated encoding, context window size, tokens reserved for model output.
4. Count tokens **per role** when the prompt is structured (system, user, assistant, and agreed extensions).
5. Expose aggregate and per-role counts suitable for audit mode (report) without requiring transformation.

### CLI and composition

6. Provide a `ctxctl` binary with `count`, `truncate`, and `pack` subcommands.
7. Accept input via file arguments, globs, and **stdin** when no file is passed (pipe-friendly).
8. Emit primary results on **stdout**; diagnostics on stderr; distinct exit codes for success, usage error, and policy failure (e.g. impossible budget).
9. Support a model flag (`-m` / `--model`) that selects ModelProfile for operations that depend on window/encoding.

### Counting (`count`)

10. Compute and display total tokens and, when applicable, per-role breakdown for the given content.
11. Compare usage against the model’s usable budget (window minus output reserve) and flag overflow in audit mode.

### Truncation (`truncate`)

12. Apply a named truncation policy (e.g. `keep=system,tail`) to fit within `--max` tokens.
13. Preserve semantic order agreed by the strategy (e.g. system intact, recent tail, remove middle).
14. Operate in enforce mode producing truncated text (or structure) on stdout; in audit mode, report what would be removed without necessarily emitting only the truncated output.

### Packing (`pack`)

15. Accept a file list via globs and an optional system prompt (`--system`).
16. Rank candidates by a configurable heuristic (e.g. explicit priority, size, declaration order — detail in use case).
17. Select a file subset with a greedy knapsack-style algorithm so total tokens including system do not exceed `--max`.
18. Emit the assembled pack (concatenated content or agreed format) and a report of included/omitted files.

### Quality and documentation

19. Include automated tests with golden cases for counting and stable truncate/pack outputs.
20. Document in the README the contrast between Caveman-style estimates and ctxctl’s deterministic counting.

## Non-functional requirements

| Constraint | Metric / criterion | Target |
|------------|-------------------|--------|
| Performance | Time for `count` on a 100 KB prompt on a dev machine | p95 below 500 ms (TBD reference hardware) |
| Performance | Time for `pack` with up to 50 medium files (under 50 KB each) | p95 below 2 s (TBD ranking heuristic) |
| Accuracy | Count vs tiktoken reference on golden corpus | 100% match on agreed fixtures |
| Reliability | Same input + same flags → same byte output | Deterministic; golden tests required in CI |
| Usability | Pipe composition without a TTY | `echo "..." \| ctxctl count -m gpt-4o` works; documented |
| Usability | Error messages | Indicate missing flag, unknown model, or missing file with non-zero exit |
| Portability | Build | Go 1.26+; Linux, macOS, Windows (author’s local dev) |
| Maintainability | Test coverage on core packages (tokenizer, policy, pack) | ≥ 70% lines in critical `internal/` packages (TBD after Phase 3) |
| Security / privacy | Sensitive data in prompts | No network send of content; local processing only in MVP |

## Use cases

---

### Count prompt tokens

**Actor:** developer

**Objective:** Know how many tokens a prompt consumes and whether it fits the model window before calling the API.

**Preconditions:** ModelProfile for the given model exists or a default encoding is configured.

**Normal flow:**

1. The developer invokes `ctxctl count` with `-m <model>` and text via file or stdin.
2. The system loads the ModelProfile (encoding, window, output reserve).
3. The system tokenizes the content with the profile’s encoding.
4. The system computes total tokens and, if the format allows, per-role breakdown.
5. The system prints a report on stdout (total, per role, usable budget, remaining margin).
6. The system exits with code 0 for audit-only; if a “hard limit” policy is active, it may exit non-zero on overflow (extension).

**Extensions:**

- **1a** — empty stdin and no file: usage message on stderr, exit non-zero.
- **2a** — unknown model: clear message and exit non-zero (or generic profile TBD).
- **5a** — usage above usable budget: highlight overflow on stderr; exit 2 if `--strict` flag is set (TBD flag name).

**Rules:**

- Usable budget = model window − tokens reserved for response.
- Counting must use the same encoding defined in ModelProfile.

**Postconditions:** Developer has deterministic numbers to decide whether to truncate or pack.

---

### Truncate context under policy

**Actor:** developer

**Objective:** Shrink a large prompt to fit within `--max` tokens while keeping critical parts per strategy.

**Preconditions:** Input text and `--max` provided; supported strategy (e.g. `keep=system,tail`).

**Normal flow:**

1. The developer invokes `ctxctl truncate` with `--max`, strategy, and input (file or stdin).
2. The system loads ModelProfile when `-m` is passed (for consistent counting).
3. The system parses relevant segments (e.g. system block vs body).
4. The system applies the strategy: preserves mandatory parts, removes or cuts the rest until ≤ `--max`.
5. The system recounts tokens on the result.
6. The system emits truncated text on stdout (enforce mode) and a summary of removed tokens on stderr.
7. The system exits with code 0.

**Extensions:**

- **3a** — input lacks system markers but strategy requires system: treat entire body as truncatable or fail with a message (TBD: prefer explicit failure).
- **4a** — even preserving mandatory parts, cannot fit in `--max`: exit non-zero, stderr explains conflict.
- **6a** — audit-only mode: does not rewrite stdout with truncated text; report cuts only.

**Rules:**

- Post-truncation count ≤ `--max`.
- Parts listed in `keep` are not fully removed except extension 4a.

**Postconditions:** Prompt fits the budget or fails explicitly without silent incorrect output.

---

### Pack files into context budget

**Actor:** developer

**Objective:** Assemble a context pack from multiple files and a system prompt without exceeding `--max` tokens.

**Preconditions:** Globs resolve to at least one file; `--max` and model/encoding defined.

**Normal flow:**

1. The developer invokes `ctxctl pack` with `--max`, `--files <globs>`, optionally `--system <file>`, and `-m <model>`.
2. The system expands globs and skips inaccessible files with a warning on stderr.
3. The system tokenizes the system prompt and each candidate (or estimates by header for ranking — must re-count final selection).
4. The system ranks candidates per the configured heuristic.
5. The system applies greedy selection (knapsack): includes files in order until system + files ≤ `--max`.
6. The system emits packed content on stdout and included/omitted list on stderr.
7. The system exits with code 0.

**Extensions:**

- **2a** — no files match globs: exit non-zero, stderr lists globs.
- **5a** — no file fits besides system: exit non-zero if system alone exceeds `--max`; otherwise system only.
- **5b** — ranking tie: stable order by lexicographic path.

**Rules:**

- System prompt, if present, counts against the budget before files.
- Omitted files must appear in the stderr report with reason (e.g. budget exhausted).

**Postconditions:** Pack ready to pipe into a downstream tool or save via the shell.

---

### Inspect BPE behavior (learning phase)

**Actor:** developer (study)

**Objective:** Validate BPE understanding by cross-checking a visual reference with ctxctl output.

**Normal flow:**

1. The developer observes tokenization in tiktokenizer (or equivalent) for test strings.
2. The developer runs encode/decode or `count` locally on the same strings.
3. The developer compares counts and token boundaries; records discrepancies.

**Extensions:**

- **3a** — discrepancy between library and reference: open an internal issue or adjust encoding/map until golden tests pass.

**Rules:**

- Test string corpus documented in the repository for regression.

**Postconditions:** Confidence in the tokenization layer before trunc/pack policies.

---

## Open items (TBD)

- Exact flag names for audit vs enforce (`--dry-run`, `--audit`, `--enforce`?).
- Initial ModelProfile list (which models in MVP: e.g. `gpt-4o`, `gpt-4o-mini`, Claude — and source for window limits).
- Definitive model → encoding map (confirm via find-docs / provider documentation).
- Ranking heuristic for `pack` (glob order, size, file type, manual priority?).
- `pack` output format (simple concatenation vs markdown separators).
- `--strict` flag and exit code table (0 success, 1 usage error, 2 policy violation, etc.).
- Reference hardware for p95 performance targets.
- Truncation strategies beyond `system,tail` in Phase 5–6 (minimum closed list at phase start).
