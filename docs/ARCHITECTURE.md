# Architecture — Self-Improving Prompt Engine (SIPE)

## Overview

SIPE is a **protocol-driven engine** — not a traditional application. There is no executable, no server, no build tool. The engine is a set of markdown files that define rules, lifecycle states, evaluation rubrics, and guardrail constraints. Claude Code reads these files and executes the protocol as a single-session agent.

The "product" is not code. The product is `PROMPT_EVOLUTION.md`: a traceability log that answers the question — *can an AI meaningfully improve its own prompts through self-evaluation?*

---

## Protocol File Interactions

Each file has a single responsibility. CLAUDE.md is the only file Claude Code reads first — it then directs which other files to consult at each lifecycle stage.

```
CLAUDE.md (master orchestrator)
│
├── reads → LAUNCH.md (user input, run config)
├── reads → SELF_IMPROVE.md (iteration loop protocol)
├── reads → EVALUATION.md (scoring rubric, report format)
├── reads → GUARDRAILS.md (constraint rules, violation handling)
└── uses → templates/PROMPT_EVOLUTION_TEMPLATE.md (log format)
```

### File Responsibilities

| File | Role | Consulted When |
|------|------|----------------|
| `CLAUDE.md` | Master orchestrator — defines the run lifecycle and orchestration rules | Always — first file read |
| `SELF_IMPROVE.md` | Defines the expand → build → evaluate → rewrite loop and round management | At the start of each round |
| `EVALUATION.md` | Scoring rubric, fixed + dynamic criteria, code/visual/self-critique protocol, report template | During EVALUATE state |
| `GUARDRAILS.md` | All G1-G8 hard limits and S1-S3 soft limits, violation logging, halt conditions | Before every REWRITE and at every state transition |
| `LAUNCH.md` | User-facing launch prompts, run configuration options | At INIT — extracted from the user's launch prompt |
| `templates/PROMPT_EVOLUTION_TEMPLATE.md` | Template for the traceability log | At INIT (to initialize the log) and at FINALIZE |

---

## Run Lifecycle — State Machine

Each run is a deterministic progression through the following states. Guardrail checks occur at every transition. The engine tracks current state in `runs/{run-name}/PROMPT_EVOLUTION.md`.

```mermaid
stateDiagram-v2
    [*] --> INIT
    INIT --> EXPAND : Read one-liner, create run dir
    EXPAND --> BUILD_V1 : Prompt v1 written, guardrail checks pass
    BUILD_V1 --> EVALUATE_V1 : Static site built in builds/v1/
    EVALUATE_V1 --> REWRITE_1 : Eval report written, scores logged
    REWRITE_1 --> BUILD_V2 : Prompt v2 written, guardrail checks pass
    BUILD_V2 --> EVALUATE_V2 : Static site built in builds/v2/
    EVALUATE_V2 --> CHECK_2 : Eval report written, scores compared
    CHECK_2 --> REWRITE_2 : Scores pass gates (no regression, rounds remain)
    CHECK_2 --> FINALIZE : Early stop triggered (plateau, max violations, or regression)
    REWRITE_2 --> BUILD_V3 : Prompt v3 written, guardrail checks pass
    BUILD_V3 --> EVALUATE_V3 : Static site built in builds/v3/
    EVALUATE_V3 --> FINALIZE : All rounds complete
    FINALIZE --> [*] : PROMPT_EVOLUTION.md written, verdict declared

    note right of REWRITE_1 : Guardrail checks: G1,G3,G4,G5,G6
    note right of CHECK_2 : Score comparison: G7, S1, S2, S3
    note right of FINALIZE : Final verdict: IMPROVED / PLATEAU / REGRESSED
```

### State Descriptions

| State | Entry Condition | Actions | Exit Condition |
|-------|----------------|---------|----------------|
| `INIT` | User launches engine | Read one-liner, read all protocol files, create run dir, initialize PROMPT_EVOLUTION.md from template, derive dynamic evaluation criteria | Run dir exists, evaluation rubric is finalized |
| `EXPAND` | Run is initialized | Expand one-liner into structured Prompt v1, freeze `original.md`, write `prompts/v1.md` | v1.md written, word count ≤ 500 |
| `BUILD_VN` | Prompt vN is ready | Build static site in `builds/vN/` using lite-mode (lead agent writes all code directly) | All HTML/CSS/JS written, site opens in browser |
| `EVALUATE_VN` | Build vN is complete | Code review → visual review (Chrome screenshots) → self-critique → write `evaluations/eval-vN.md` | Evaluation report written with composite score |
| `REWRITE_N` | Evaluation complete, rounds remain | Read eval-vN.md, identify weaknesses, draft improvements, run guardrail checks, write `prompts/v{N+1}.md` with change log | Prompt v{N+1} written and passes all guardrail checks |
| `CHECK_N` | Evaluation complete after round 2+ | Compare composite scores: check G7 (regression), S1 (plateau), S2 (similarity), S3 (oscillation) | Decision: ITERATE or FINALIZE |
| `FINALIZE` | Max rounds reached OR early stop triggered | Write final PROMPT_EVOLUTION.md with verdict, log all scores and changes, declare IMPROVED / PLATEAU / REGRESSED | Log complete |

---

## Key Design Decisions

### 1. Deriving Prompt-Specific Evaluation Criteria from the One-Liner

**Mechanism:** At INIT, the engine parses the one-liner for adjectives, subject nouns, and implied qualities using keyword extraction heuristics defined in EVALUATION.md.

- Adjectives (beauty, dark, minimalist, vibrant) → aesthetic criteria
- Subject nouns (horses, dashboard, portfolio) → faithfulness criteria
- Implied context (website → layout; dashboard → data density) → structural criteria

These become additional criteria in the dynamic rubric, each scored 1-10 with the same justification format as fixed criteria. The composite score is a weighted average of fixed (fixed weights) + dynamic (equal weight, normalized to sum to 100%).

**Anti-drift:** Dynamic criteria are finalized at INIT and do not change mid-run. Scores for the same criterion can only be compared across rounds if the criterion existed in all rounds. New criteria cannot be added after v1 evaluation.

### 2. Preventing Scoring Drift (Score Inflation)

The engine is the evaluator of its own work — a natural conflict of interest. Four mechanisms prevent score inflation:

1. **Criteria are fixed at INIT.** The rubric cannot be redefined to make scoring easier.
2. **Scores require written justification.** Every score entry must answer "what specifically justifies this score?" Generic justifications (e.g., "looks good") are invalid.
3. **G7 regression halt.** If scores decrease by more than 1 point between rounds, the engine halts. This creates symmetric accountability — the engine cannot both inflate and deflate scores arbitrarily.
4. **Human-verifiable audit trail.** PROMPT_EVOLUTION.md contains all scores AND the actual builds. A human can open `builds/v1/index.html` and `builds/v3/index.html` side by side to verify whether the score improvement is honest. The log is designed so a skeptical human reviewer can falsify any score claim.

### 3. How "Protect High-Scoring Elements" (G6) Works in Practice

At EVALUATE_VN, the engine identifies all elements scoring ≥ 7/10 and logs them explicitly in the "Strengths (Protect These)" section of the evaluation report.

At REWRITE_N, before finalizing the next prompt, the engine must:
1. Read the "Strengths" list from the most recent evaluation
2. Verify each protected element is still present or explicitly preserved in the new prompt
3. If a protected element is absent from the draft, either re-add it or log a G6 violation

"Elements" are tracked at the prompt language level, not the code level. For example: if "hero image with horse photography" scored 8/10 in v1, then v2's prompt must still contain an instruction that produces a hero image with horse photography. The engine cannot simply delete the instruction because it's inconvenient for a different change.

### 4. Visual Review via Chrome Screenshots Integration

**Happy Path (Chrome available):**
1. After `BUILD_VN` completes, the engine instructs Chrome (via `claude --chrome` integration) to open `builds/vN/index.html`
2. Engine uses Chrome tools to take a full-page screenshot at 1440px viewport width (desktop)
3. Engine optionally resizes to 375px and takes a second screenshot (mobile)
4. Screenshots saved to `evaluations/screenshots/vN/desktop.png` and `mobile.png`
5. Engine reads the screenshot images and scores visual criteria (Visual Quality, Aesthetic Impact, etc.) based on what it sees — not what the code says
6. Visual Assessment section of the evaluation report records first impression, color/palette, layout balance, image quality, and overall feel

**The key insight:** Code review can verify a CSS color property exists. Only visual review can verify the colors *look cohesive*. The two methods are complementary, not redundant.

### 5. Handling Chrome Integration Unavailability

**Detection:** At INIT, the engine attempts to connect to Chrome tools. If tools are unavailable, it logs a warning in PROMPT_EVOLUTION.md: `[WARNING] Chrome integration unavailable. Visual review will be code-only.`

**Degraded Mode:**
- Visual Quality criterion is scored based on CSS/style code analysis only (not screenshot)
- Score confidence is flagged as `[code-only]` in the evaluation report
- Screenshots section is omitted
- A human-readable note explains the limitation in PROMPT_EVOLUTION.md

**Impact on scoring:** The engine applies a 10% confidence penalty to Visual Quality scores in degraded mode, reflecting the reduced signal. This is documented in EVALUATION.md.

The engine does NOT halt on Chrome unavailability — the POC can still run and produce meaningful code-quality improvements. But the final verdict notes whether visual review was performed.

### 6. PROMPT_EVOLUTION.md as a Human-Verifiable Audit Trail

The traceability log is designed for a skeptical human reviewer. It must contain enough information that a human can independently verify every claim. Specifically:

- **The frozen original** — verbatim, unmodified, with timestamp
- **Each prompt version** — full text, not a diff, not a summary
- **Each evaluation score** — criterion, score, and the written justification that produced it
- **Each change from rewrite** — structured as: `[Change] | [Reason] | [Weakness Addressed]`
- **Screenshot references** — file paths that a human can open to verify visual claims
- **Guardrail checks** — which checks ran, which passed, which triggered
- **Final verdict** — IMPROVED / PLATEAU / REGRESSED, with score trajectory

The log is append-only during a run. The engine writes to it after each state transition. It never goes back and edits previous entries — only appends new sections.

---

## Guardrail Architecture

Guardrails are enforced by a two-pass check at every REWRITE state and a score comparison at every CHECK state.

### Pass 1 — Pre-Rewrite (before writing v{N+1}.md)
Checks: G1, G4, G5, G6 (intent, features, stack, high-scoring elements)

### Pass 2 — Post-Rewrite (after writing v{N+1}.md, before BUILD)
Checks: G3 (word count), G8 (violation counter)

### Score Comparison (at CHECK state)
Checks: G7 (regression), S1 (plateau), S2 (similarity), S3 (oscillation)

**Violation Handling:**
- Hard limit (G1-G8): Log the violation, attempt auto-correction (e.g., strip offending addition for G4). Increment violation counter. If correction impossible or G8 threshold reached, halt.
- Soft limit (S1-S3): Log warning, continue. S3 triggered twice → halt.

---

## Run Directory Structure (Per Run)

```
runs/{run-name}/
├── prompts/
│   ├── original.md        ← Frozen one-liner (never modified after INIT)
│   ├── v1.md              ← Expanded prompt from EXPAND state
│   ├── v2.md              ← Rewritten prompt (includes change log)
│   └── v3.md              ← Rewritten prompt (includes change log)
├── builds/
│   ├── v1/                ← Static site from prompt v1
│   │   ├── index.html
│   │   ├── style.css
│   │   ├── script.js
│   │   └── assets/
│   ├── v2/
│   └── v3/
├── evaluations/
│   ├── eval-v1.md         ← Evaluation report for v1
│   ├── eval-v2.md
│   ├── eval-v3.md
│   └── screenshots/
│       ├── v1/
│       │   ├── desktop.png
│       │   └── mobile.png
│       ├── v2/
│       └── v3/
└── PROMPT_EVOLUTION.md    ← Append-only traceability log
```

---

## Evaluation Flow (Per Round)

```
BUILD complete
    │
    ▼
[Code Review]
Read all HTML/CSS/JS → Score: structure, styling, responsiveness, content, completeness
    │
    ▼
[Visual Review]
Open in Chrome → Screenshot desktop (+ mobile) → Score: visual quality, cohesion, aesthetic impact
    │
    ├── Chrome unavailable → Code-only degraded mode (flag confidence)
    │
    ▼
[Self-Critique]
Answer 3 questions: disappoint?, weakest part?, feel of prompt?
    │
    ▼
[Write eval-vN.md]
Scores per criterion + composite score + strengths (protected) + weaknesses (targeted)
    │
    ▼
[Guardrail Check: G7, S1, S2, S3]
    │
    ├── Regression → HALT
    ├── Plateau → FINALIZE (early stop)
    └── Continue → REWRITE
```

---

## Constraints Governing All Protocol Files

1. No network calls except Chrome browser (for images and page rendering)
2. No sub-agents — the engine is a single Claude Code session
3. All file writes are in `runs/{run-name}/` — never overwrite protocol files
4. Tech stack locked after v1 build (G5) — cannot switch HTML→React mid-run
5. `original.md` is written once at INIT and never modified
6. PROMPT_EVOLUTION.md is append-only — entries are never edited, only appended
