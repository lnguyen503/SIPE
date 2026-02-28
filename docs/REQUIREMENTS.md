# Requirements — Self-Improving Prompt Engine (SIPE)

## Overview
A protocol engine (set of markdown files) that drives Claude Code to autonomously iterate on prompts. Given a one-liner, the engine expands it into a buildable prompt, builds a static site, evaluates the output via code review AND visual screenshot review, rewrites the prompt to fix weaknesses, and repeats — with strict guardrails.

## User Stories

### US-1: One-Liner Intake
**Given** a user provides a single sentence (e.g., "make a beauty website representing horses")
**When** they launch the engine via the LAUNCH.md prompt
**Then** the engine expands the one-liner into a structured, buildable prompt (Prompt v1) and freezes the original as immutable for the entire run

### US-2: Autonomous Build Cycle
**Given** a prompt version exists (e.g., v1, v2, v3)
**When** the engine starts a build round
**Then** it builds a working static site from the prompt in `runs/{run-name}/builds/v{N}/` using lite-mode (Lead Agent writes all code directly)

### US-3: Self-Evaluation (Code Review)
**Given** a build is complete
**When** the engine evaluates it
**Then** it reads all generated HTML/CSS/JS files and analyzes structure, styling, architecture, responsiveness, content quality, and completeness

### US-4: Self-Evaluation (Visual Review)
**Given** a build is complete and Chrome integration is available
**When** the engine evaluates it
**Then** it opens the HTML in Chrome, takes screenshots at desktop (and optionally mobile) viewport widths, and evaluates visual quality, color cohesion, typography, layout balance, and overall feel against the prompt's intent

### US-5: Self-Evaluation (Self-Critique)
**Given** both code and visual reviews are complete
**When** the engine writes the evaluation report
**Then** it answers: "What would disappoint a user?", "What's the weakest part?", "Does this feel like what the prompt asked for?" — and produces a scored evaluation report

### US-6: Prompt Rewrite
**Given** an evaluation report with scores and weaknesses
**When** the engine rewrites the prompt
**Then** every change states what was wrong, what changed, and why — and the rewrite passes all guardrail checks (intent alignment, word limit, no feature explosion, no tech stack drift, no deletion of high-scoring elements)

### US-7: Traceability Log
**Given** a run completes (all rounds or early stop)
**When** the engine writes PROMPT_EVOLUTION.md
**Then** it contains: frozen original prompt, each expanded prompt version, evaluation scores per round, specific changes made and why, and a final verdict on whether the prompt improved

### US-8: Guardrail Enforcement (Hard Limits)
**Given** the engine is mid-run
**When** any hard guardrail is violated (G1-G8)
**Then** the violation is logged, the offending action is corrected or the run is halted (depending on guardrail type)

### US-9: Guardrail Enforcement (Soft Limits)
**Given** the engine is mid-run
**When** a soft limit is triggered (S1-S3: diminishing returns, prompt similarity, oscillation)
**Then** the violation is logged as a warning; oscillation detected twice triggers a halt

### US-10: Early Stop on Plateau
**Given** evaluation scores show diminishing improvement (< 0.5 points between rounds)
**When** the engine decides whether to continue
**Then** it may stop early, logging the reasoning in PROMPT_EVOLUTION.md

### US-11: Prompt-Specific Evaluation Criteria
**Given** a user one-liner with subjective qualities (e.g., "beauty", "dark mode", "minimalist")
**When** the engine creates the evaluation rubric
**Then** it derives additional criteria beyond the 6 fixed ones, tailored to the prompt's intent

### US-12: Score Regression Detection
**Given** composite scores from consecutive rounds
**When** the score decreases by more than 1 point
**Then** the engine halts the run and logs the regression (G7)

## Non-Functional Requirements

### NFR-1: Performance
- Each build round should complete in under 5 minutes
- Full 3-round run should complete in under 20 minutes

### NFR-2: Traceability
- Every decision, score, and change must be logged
- Screenshots saved for visual audit trail

### NFR-3: Immutability
- Original one-liner is never modified
- Tech stack locked after v1 build

### NFR-4: Idempotency
- Each run is self-contained in its own directory
- Multiple runs can coexist without interference
