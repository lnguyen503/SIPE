# Requirements — Self-Improving Prompt Engine (SIPE)

## Overview
A protocol engine (set of markdown files) that drives Claude Code to autonomously expand, build, evaluate, and rewrite prompts across multiple iteration rounds — proving whether AI can meaningfully improve its own prompts through self-evaluation.

## User Stories

### US-1: One-Liner Intake
**Given** a user provides a single sentence (e.g., "make a beauty website representing horses")
**When** the engine processes the input
**Then** it freezes the original one-liner as immutable, expands it into a structured buildable prompt (Prompt v1), and logs both to the run directory

### US-2: Autonomous Build Cycle
**Given** a prompt version (v1, v2, etc.) exists
**When** the engine executes a build round
**Then** it produces a working app in `runs/{run-name}/builds/v{N}/` using lite-mode (Lead Agent writes all code directly)

### US-3: Code-Based Self-Evaluation
**Given** a build version exists
**When** the engine evaluates the build
**Then** it reads all generated HTML/CSS/JS files, analyzes structure, styling, content, and responsiveness, and scores against the evaluation rubric

### US-4: Visual Self-Evaluation (via Chrome)
**Given** a build version exists and Claude is running with `--chrome`
**When** the engine evaluates the build visually
**Then** it opens the HTML in Chrome, takes screenshots at desktop (and optionally mobile) widths, evaluates visual quality, and saves screenshots to `evaluations/screenshots/v{N}/`

### US-5: Self-Critique
**Given** both code and visual evaluations are complete
**When** the engine performs self-critique
**Then** it answers: "What would disappoint a user?", "What's the weakest part?", "Does this feel like what was asked for?"

### US-6: Prompt Rewriting
**Given** an evaluation report with scores and weaknesses
**When** the engine rewrites the prompt
**Then** it produces a new prompt version addressing weaknesses scoring below 7/10, with a change log stating what changed and why, while passing all guardrail checks

### US-7: Traceability Log
**Given** a run completes (all rounds or early stop)
**When** the engine finalizes the run
**Then** it produces `PROMPT_EVOLUTION.md` containing: original prompt (frozen), all expanded versions, scores per round, changes made and why, and a final verdict

### US-8: Guardrail Enforcement — Hard Limits
**Given** the engine is mid-run
**When** a hard guardrail is violated (G1-G8)
**Then** the violation is logged, the offending action is corrected or the run halts, per the guardrail's enforcement rule

### US-9: Guardrail Enforcement — Soft Limits
**Given** the engine is mid-run
**When** a soft guardrail triggers (S1-S3)
**Then** the warning is logged in PROMPT_EVOLUTION.md but the run continues

### US-10: Early Stop on Diminishing Returns
**Given** the engine evaluates a build and the score plateau threshold is reached (< 0.5 point improvement)
**When** the engine considers whether to iterate
**Then** it stops early with a logged reason explaining why further iteration is unlikely to help

### US-11: Regression Halt
**Given** the engine evaluates build v{N}
**When** the composite score decreases by more than 1 point vs v{N-1}
**Then** the engine halts and logs the regression per guardrail G7

## Non-Functional Requirements

- **Performance:** Each build round should complete in under 5 minutes; full 3-round run under 20 minutes
- **Portability:** Engine works as a set of markdown protocol files — no dependencies beyond Claude Code
- **Traceability:** Every decision, score, and change is logged with reasoning
- **Safety:** 8 hard guardrails + 3 soft guardrails prevent runaway behavior
- **Extensibility:** Evaluation criteria derived per-run from the user's prompt (not just fixed criteria)
