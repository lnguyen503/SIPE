# ADR-001: Protocol-Driven Engine Using Markdown Files

**Status:** Accepted
**Date:** 2026-02-25
**Deciders:** Architect Agent (Phase 1)
**Context:** Initial architecture for the Self-Improving Prompt Engine (SIPE)

---

## Context

SIPE answers the question: *can an AI meaningfully improve its own prompts through self-evaluation?* The engine must:

1. Accept a one-liner from a user
2. Expand it into a structured buildable prompt
3. Build a static site from that prompt
4. Evaluate the build using code review and visual screenshot review
5. Rewrite the prompt to address weaknesses
6. Repeat 2-3 times with strict guardrails
7. Produce a traceability log that proves (or disproves) improvement

The fundamental architectural question is: **what form should the "engine" take?**

---

## Alternatives Considered

### Option A: Python/Node.js Script
A CLI application that orchestrates the build → evaluate → rewrite loop programmatically.

**Pros:**
- Deterministic execution flow
- Easy to add unit tests
- Can handle state persistence natively (JSON/SQLite)
- Error handling is explicit

**Cons:**
- Requires an executable runtime environment — user must install Python or Node.js
- Script logic and AI inference are separate layers — the script calls Claude APIs, adding a dependency on Anthropic API keys and rate limits
- Substantial boilerplate for something that is fundamentally an AI reasoning task
- Debugging requires reading code, not just reading log files
- The evaluation step (visual quality judgment) cannot be scripted — it requires AI vision capabilities that must be injected separately

**Rejected because:** The core value of SIPE is AI self-evaluation, which requires AI inference at every step. A script would be a thin wrapper around API calls, and the real logic would still be in prompts. We would be adding code complexity without reducing AI complexity.

---

### Option B: Claude Code Custom Commands (via `.claude/commands/`)
Define slash commands (e.g., `/sipe-expand`, `/sipe-build`, `/sipe-evaluate`) that the user invokes manually at each step.

**Pros:**
- Lightweight — no runtime dependencies
- User has explicit control at each step
- Each command is isolated and testable independently

**Cons:**
- Requires user intervention at every transition — not autonomous
- State must be passed between commands manually or via files, creating a fragile handoff
- The "self-improving" part becomes "user-driven with AI assistance" — different product
- No enforcement of guardrails between manual steps

**Rejected because:** The core requirement is **autonomous** iteration. The engine must run from one-liner to final report without human intervention between rounds. Manual command invocation breaks the autonomy contract.

---

### Option C: Protocol-Driven Markdown Files (Selected)
Define the entire engine as a set of markdown files that Claude Code reads and executes as a single-session agent. CLAUDE.md is the master orchestrator; other files define specific protocols that are consulted at different lifecycle stages.

**Pros:**
- Zero runtime dependencies — works anywhere Claude Code works
- The "engine" and the "AI" are the same entity — no abstraction layer
- Protocol files are readable, auditable, and editable by humans without code skills
- State machine is defined in prose, which is Claude's native language
- Guardrails are enforced by the same reasoning engine that runs the lifecycle — no translation layer
- Visual evaluation via Chrome screenshots is a first-class capability (via `claude --chrome`)
- Protocol files can be iterated and improved without changing any code
- The system is self-documenting — the protocol files describe exactly what the engine does

**Cons:**
- Relies on Claude Code following instructions faithfully — no mechanical enforcement
- State persistence between sessions is via files (PROMPT_EVOLUTION.md) — not in-memory
- Cannot unit test the engine itself (only the outputs)
- A sufficiently confused or context-overloaded session could drift from protocol

**Mitigations for cons:**
- Protocol files are written with explicit, mandatory language ("MUST", "BEFORE EVERY", "NEVER") to maximize adherence
- PROMPT_EVOLUTION.md is the state record — if a session is interrupted, it can be resumed by reading the log
- Output quality is validated by the guardrail system and the human-verifiable audit trail
- Protocol files are short and focused — no single file exceeds ~300 lines to avoid context overload

---

## Decision

**Option C: Protocol-Driven Markdown Files** is selected.

The engine is a set of markdown files that Claude Code reads and executes as a single-session agent. The state machine, guardrails, evaluation rubric, and iteration protocol are all defined in prose. Claude Code is the runtime.

This is the right choice because:
1. **The AI is the engine.** SIPE is fundamentally an AI reasoning task — using AI to evaluate AI output. Making Claude Code both the orchestrator AND the evaluator eliminates the AI-as-tool antipattern where the "real" logic is in the wrapper code.
2. **No dependencies means no friction.** The POC can be run by anyone with Claude Code and Chrome. No Python, no Node.js, no API keys, no package managers.
3. **Protocol files are the product.** The question SIPE answers is about AI self-improvement. The protocol files (how the engine reasons about prompts, evaluation, and rewriting) are as much the product as the builds they produce.
4. **Alignment with the AI Factory pattern.** The team already uses markdown protocol files to drive multi-agent SDLC pipelines (CLAUDE.md, DEBATE.md, etc.). SIPE extends this pattern to a single-agent self-improvement loop.

---

## Consequences

### Positive
- Engine is immediately usable — no build step, no install
- Protocol changes are instant — edit a markdown file, next run uses the new behavior
- Full transparency — every decision the engine makes is documented in protocol files and run logs
- Chrome visual review is a native capability, not an integration challenge

### Negative / Accepted Tradeoffs
- Engine behavior depends on Claude Code following protocol — not mechanically enforced
- Cannot run automated regression tests on the engine itself (only on its outputs)
- Session length is bounded by Claude's context window — very long runs (5+ rounds) could hit limits

### Constraints This Decision Imposes
- All state must be written to files — the engine cannot hold state in memory across tool calls
- Protocol files must be written carefully to avoid ambiguity that could cause drift
- PROMPT_EVOLUTION.md must be append-only — the engine cannot retroactively modify its own log
- The engine runs as a single session — no sub-agents, no parallel execution

---

## Protocol File Architecture Decision

Within Option C, the file architecture follows the **single-responsibility principle**: each file owns one aspect of the engine's behavior. CLAUDE.md is the only entry point. This prevents protocol conflicts and makes each file independently readable and auditable.

**Alternative considered:** A single mega-file containing all protocols.
**Rejected because:** A single file would be too long for reliable protocol adherence and would make targeted updates difficult. Separate files allow the engine to consult only the relevant protocol for the current state, reducing cognitive load and context window usage per operation.
