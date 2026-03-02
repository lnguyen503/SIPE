# ADR 001 — Protocol Engine Design: Markdown Files vs Coded Application

**Date:** 2026-02-27
**Status:** Accepted
**Deciders:** Architect Agent (Phase 1), subject to Devil's Advocate review

---

## Context

SIPE must orchestrate a complex multi-phase workflow: intake → expand → build → evaluate → rewrite → repeat. We had two fundamentally different implementation approaches available.

**Option A: Build a coded application**
Write a Node.js or Python script that programmatically reads files, calls Claude's API, manages state, counts rounds, enforces guardrails, and generates reports. The code itself is the engine.

**Option B: Write markdown protocol files**
Author a set of `.md` files containing explicit, structured instructions that Claude Code reads and follows as its operating protocol. Claude Code IS the engine — the markdown files are its instruction set.

The question: which approach actually solves the problem?

---

## Decision

**We chose Option B: markdown protocol files.**

CLAUDE.md, SELF_IMPROVE.md, GUARDRAILS.md, and EVALUATION.md are the engine. There is no compiled code, no runtime dependency, and no external API calls.

---

## Rationale

### 1. The Engine IS Claude Code — Not a Wrapper Around It

The capability being exercised (building apps, evaluating them visually, rewriting prompts) lives entirely within Claude Code. Writing a coded wrapper that calls Claude's API would introduce a translation layer with no benefit: the wrapper would do nothing except pass text to Claude and relay its output. Every interesting decision — "is this prompt better?", "does this screenshot look professional?", "what should change?" — would still be made by Claude.

Markdown protocol files are the right abstraction: they give Claude Code precise instructions without adding an unnecessary runtime layer.

### 2. Visual Evaluation Requires Claude Code's Chrome Integration

The spec's core differentiator is screenshot-based visual evaluation via `claude --chrome`. This capability is specific to Claude Code running with Chrome integration. A coded application calling Claude's API cannot take screenshots of a locally-built HTML file through Chrome's extension bridge. The only way to use this capability is to run inside Claude Code — which makes markdown protocol files the natural driver.

### 3. Zero Dependencies Beyond What the User Already Has

Option A requires:
- Node.js or Python installed
- Package management (npm/pip)
- Environment variables for API keys
- A running process that can hang, crash, or have version conflicts

Option B requires:
- Claude Code (already required to use the factory)
- Chrome with extension (required for visual review regardless of approach)

The target user is a "Factory Operator" already using a companion AI build tool. They have Claude Code. They do not need a Node.js application to be set up, debugged, and maintained.

### 4. Guardrails Are Easier to Audit and Modify as Prose

The 8 hard guardrails and 3 soft guardrails require nuanced judgment: "Is the new prompt contradicting the original intent?" is not a deterministic string-comparison problem — it's a semantic judgment. Encoding guardrails as code would require either:
- Hardcoded heuristics (fragile, gaming-prone)
- Another Claude API call to evaluate (defeats the purpose)

As prose in `GUARDRAILS.md`, the guardrails are:
- Human-readable and auditable
- Expressible with nuance ("fundamentally alter the original intent" is clear to Claude, ambiguous to a regex)
- Easy to modify without touching code
- Directly enforced by the same Claude model doing the rest of the work (no context switching)

### 5. The POC Is About Prompts — Not Software Architecture

The research question is: **can an AI meaningfully improve its own prompts through self-evaluation?**

The answer to that question lives in `runs/{run}/PROMPT_EVOLUTION.md` — the traceability log. It does not require a production-grade application. A set of protocol files that produces rigorous, traceable, reproducible run logs is sufficient to prove (or disprove) the hypothesis.

Building a full Node.js application would take longer to write, introduce bugs unrelated to the POC's thesis, and create maintenance overhead that distracts from the experiment.

### 6. Iteration and Maintenance Favors Prose

When the evaluation rubric needs to be adjusted, or a new guardrail needs to be added, the protocol-file approach requires editing one markdown file. The coded approach requires changing code, re-testing, and potentially dealing with regressions in the orchestration layer.

The factory operator running multiple SIPE experiments over time will want to tune the engine. Markdown files are tunable without code changes.

---

## Tradeoffs and Mitigations

### Tradeoff: Claude Code Session State Is Ephemeral

**Problem:** If the Claude Code session is interrupted mid-run (context limit, user closes terminal), session state is lost. A coded application could checkpoint state to disk and resume.

**Mitigation:** The protocol files mandate incremental writes to `PROMPT_EVOLUTION.md` after each round. If a session ends, the partial log exists on disk. The user can restart Claude Code, point it at the run directory, and resume from the last completed round by reading the existing artifacts.

### Tradeoff: No Automated Loop — Requires Human Launch

**Problem:** A coded application could loop indefinitely (within guardrails) without user interaction. Claude Code requires a human to initiate each session.

**Mitigation:** This is by design for the POC. The spec explicitly requires `max_rounds` (2–5), and each run completes in under 20 minutes. The human "launching" the session IS the automation. Future versions could integrate with the factory's agent spawning to fully automate, but that's out of scope for v1.0.

### Tradeoff: Behavior Depends on Model Quality

**Problem:** A coded application has deterministic logic. Markdown protocol files produce behavior that depends on Claude's reasoning. The engine might misinterpret an instruction.

**Mitigation:** Protocol files are written with explicit, unambiguous language. Guardrail checks are enumerated with concrete criteria ("word count > 500 = violation", "score decreased by > 1 point = halt"). The evaluation rubric has explicit weights. Self-critique questions are fixed prose. Determinism is achieved through specificity, not code.

### Tradeoff: Hard to Regression-Test the Engine Itself

**Problem:** You can't unit-test a markdown file. If GUARDRAILS.md instructions change, there's no automated way to verify all guardrails still work correctly.

**Mitigation:** The engine's test suite is its run history. Each successful run in `runs/` demonstrates correct behavior. The PROMPT_EVOLUTION.md logs provide a permanent audit trail. For the POC, this is sufficient. A future hardened version could add automated integration tests using Claude's API.

---

## Alternatives Considered

### Option A: Node.js Application with Claude API
- **Pros:** Deterministic loops, easy to unit test, restartable with checkpointing
- **Cons:** Requires API key management, cannot use `--chrome` integration, adds Node.js dependency, guards are harder to express, takes longer to build
- **Rejected because:** The visual evaluation requirement makes this non-viable without the `--chrome` bridge, and all other concerns are either mitigated or acceptable for a POC

### Option C: Hybrid — Coded Loop + Markdown Rubrics
- Read guardrails and evaluation criteria from markdown, but orchestrate the loop in code
- **Pros:** Deterministic round counting, file management in code
- **Cons:** Still can't do visual review without `--chrome`, adds a Node.js layer, splits logic across two paradigms (confusing to maintain)
- **Rejected because:** The hybrid adds complexity without resolving the core limitation (no chrome integration in API calls), and the benefits (deterministic loop) are achievable through explicit protocol instructions

---

## Consequences

**Immediate:**
- CLAUDE.md, SELF_IMPROVE.md, GUARDRAILS.md, and EVALUATION.md must be written with exceptional precision — ambiguity in protocol files causes engine misbehavior
- The engine is only as reliable as Claude Code's instruction-following; protocol files must be tested via actual runs
- Users must understand they're directing Claude Code, not running a script

**Long-term:**
- Engine improvements are markdown edits — low barrier for iteration
- The protocol-file approach is transferable: SIPE's architecture pattern (markdown-driven autonomous workflow) could be applied to other AI automation problems
- If SIPE proves the hypothesis, a coded version could be built on top of the proven protocol logic — the markdown files become the specification for that implementation
