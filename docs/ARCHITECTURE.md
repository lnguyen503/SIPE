# SIPE Architecture — Self-Improving Prompt Engine

## Overview

SIPE is a **protocol engine** — a collection of markdown files that instruct Claude Code to autonomously iterate on prompts. There is no compiled code, no server, and no runtime beyond Claude Code itself. The "engine" is Claude Code reading protocol files and executing the instructions within them.

The core loop: **Expand → Build → Evaluate → Rewrite → Repeat**

---

## 1. File Inventory

Every protocol file, its purpose, and what consumes it.

### Root-Level Protocol Files

| File | Purpose | Consumed By |
|------|---------|-------------|
| `CLAUDE.md` | Master orchestration — the entry point. Tells Claude Code what to do on launch, how to run a round, and how to read all other protocol files | Claude Code on session start |
| `SELF_IMPROVE.md` | Full protocol for the build-evaluate-rewrite cycle. Defines how to expand prompts, how to run builds, when to stop | CLAUDE.md references it each round |
| `EVALUATION.md` | Scoring rubric, evaluation criteria weights, code review checklist, visual review checklist, self-critique questions | SELF_IMPROVE.md during evaluation step |
| `GUARDRAILS.md` | All 8 hard guardrails (G1–G8) and 3 soft guardrails (S1–S3), enforcement rules, violation logging format | SELF_IMPROVE.md before each rewrite; checked after each evaluation |
| `LAUNCH.md` | User-facing launch prompts. Two variants: standard run, custom max-rounds run | User copies prompt into Claude Code |
| `README.md` | Setup instructions: prerequisites, chrome extension setup, `claude --chrome` flag, first-run walkthrough | Human operator before first use |

### Template Files

| File | Purpose | Consumed By |
|------|---------|-------------|
| `templates/PROMPT_EVOLUTION_TEMPLATE.md` | Template for the traceability log. Pre-structures all required sections so the engine fills in data | SELF_IMPROVE.md when initializing a new run |

### Per-Run Artifacts (Generated, Not Protocol)

| File | Purpose | Written By |
|------|---------|-----------|
| `runs/{run}/prompts/original.md` | Frozen user one-liner — never modified after creation | Engine during intake |
| `runs/{run}/prompts/v{N}.md` | Expanded/rewritten prompt for round N, with change log appended | Engine during expand/rewrite step |
| `runs/{run}/builds/v{N}/` | Complete built app (HTML/CSS/JS) for round N | Engine during build step |
| `runs/{run}/evaluations/eval-v{N}.md` | Full evaluation report: scores, visual assessment, strengths, weaknesses, self-critique | Engine during evaluation step |
| `runs/{run}/evaluations/screenshots/v{N}/` | Screenshots saved from Chrome visual review | Engine during visual evaluation |
| `runs/{run}/PROMPT_EVOLUTION.md` | Final traceability log — the deliverable | Engine incrementally; finalized at run end |

---

## 2. Execution Flow

Step-by-step flow of a complete run from user input to final report.

```mermaid
flowchart TD
    A([User pastes launch prompt]) --> B[CLAUDE.md: Read all protocol files]
    B --> C[CLAUDE.md: Intake — freeze original one-liner]
    C --> D[CLAUDE.md: Create run directory structure]
    D --> E[SELF_IMPROVE.md: Expand one-liner → Prompt v1]
    E --> F[GUARDRAILS.md: Check G3 word count, G4 features]
    F --> G[SELF_IMPROVE.md: Build v1 in runs/run/builds/v1/]
    G --> H[EVALUATION.md: Code review v1]
    H --> I[EVALUATION.md: Visual review v1 via Chrome screenshot]
    I --> J[EVALUATION.md: Self-critique v1]
    J --> K[SELF_IMPROVE.md: Write eval-v1.md, update PROMPT_EVOLUTION.md]
    K --> L{Round decision}
    L -->|Max rounds reached| Z([Finalize PROMPT_EVOLUTION.md])
    L -->|Score >= 9.5 or diminishing returns S1| Z
    L -->|Guardrail halt G7/G8| Z
    L -->|Continue| M[SELF_IMPROVE.md: Rewrite prompt → vN+1]
    M --> N[GUARDRAILS.md: Full rewrite guardrail check G1-G6]
    N -->|Violation| O[Log violation, strip offending addition, check G8 counter]
    O -->|Counter >= 3| Z
    O -->|Counter < 3| M
    N -->|Clean| G2[SELF_IMPROVE.md: Build vN+1]
    G2 --> H2[EVALUATION.md: Evaluate vN+1]
    H2 --> K2[Write eval, update PROMPT_EVOLUTION.md]
    K2 --> L
```

### Detailed Step Sequence

#### Phase 0 — Intake
1. User pastes launch prompt containing the one-liner and optional max-rounds override
2. Engine reads `CLAUDE.md` which loads all protocol files into context
3. Engine derives the run name from the one-liner (slugified, e.g., `horse-website`)
4. Engine creates directory: `runs/{run-name}/prompts/`, `builds/`, `evaluations/screenshots/`
5. Engine writes `runs/{run-name}/prompts/original.md` — this file is NEVER modified again
6. Engine initializes `runs/{run-name}/PROMPT_EVOLUTION.md` from the template

#### Phase 1 — Expand (Round 1 only)
7. Engine reads `original.md` and expands it into a structured buildable prompt
8. Engine derives prompt-specific evaluation criteria from the one-liner keywords
9. Engine writes `runs/{run-name}/prompts/v1.md`
10. Guardrail check: G3 (word count ≤ 500), G4 (no net-new features added)

#### Phase 2 — Build (Every Round)
11. Engine reads `prompts/v{N}.md` and implements the described app using lite-mode
12. All code written directly to `runs/{run-name}/builds/v{N}/`
13. Default stack: HTML + CSS + vanilla JS unless prompt implies otherwise (G5 locks stack after v1)
14. Engine may use Chrome to source royalty-free images (Unsplash/Pexels) and save to `builds/v{N}/assets/`

#### Phase 3 — Evaluate (Every Round)
15. **Code Review:** Engine reads all files in `builds/v{N}/`, analyzes against `EVALUATION.md` checklist
16. **Visual Review:** Engine opens `builds/v{N}/index.html` in Chrome via `--chrome`, takes desktop screenshot (and mobile if responsiveness is scored), saves to `evaluations/screenshots/v{N}/`
17. **Self-Critique:** Engine answers the three self-critique questions from `EVALUATION.md`
18. Engine writes `evaluations/eval-v{N}.md` with all scores, visual assessment, strengths/weaknesses
19. Engine appends round results to `PROMPT_EVOLUTION.md`

#### Phase 4 — Round Decision
20. Check G7: did composite score decrease > 1 point? → HALT
21. Check S1: improvement < 0.5 points? → log warning, consider STOP_EARLY
22. Check S3: oscillation detected? → log warning; if twice, HALT
23. Check S2: prompt similarity > 90%? → log warning
24. Check max rounds reached? → FINALIZE
25. Otherwise → proceed to Rewrite

#### Phase 5 — Rewrite (Every Round Except Last)
26. Engine reads `prompts/v{N}.md` and `evaluations/eval-v{N}.md`
27. Engine identifies all criteria scoring below 7/10 — these are rewrite targets
28. Engine drafts targeted improvements, then runs guardrail checks:
    - G1: Does the new prompt still align with `original.md`?
    - G3: Is word count ≤ 500?
    - G4: Are any net-new features added?
    - G5: Has tech stack changed?
    - G6: Have high-scoring elements (7/10+) been removed?
29. If violations found: strip offending content, increment violation counter, check G8
30. Engine writes `prompts/v{N+1}.md` with appended change log table
31. → Return to Phase 2 for next round

#### Phase 6 — Finalize
32. Engine writes final verdict to `PROMPT_EVOLUTION.md`:
    - Overall score trajectory (v1 → v2 → v3)
    - Whether improvement was meaningful or marginal
    - Final verdict: IMPROVED / PLATEAUED / REGRESSED / HALTED
33. Run complete

---

## 3. Data Flow

How artifacts are created and consumed between rounds.

```mermaid
flowchart LR
    subgraph Input
        UI[User one-liner]
    end

    subgraph Run Artifacts
        ORIG[prompts/original.md\nFROZEN]
        V1P[prompts/v1.md]
        V1B[builds/v1/]
        V1E[evaluations/eval-v1.md\n+ screenshots/v1/]
        V2P[prompts/v2.md\n+ change log]
        V2B[builds/v2/]
        V2E[evaluations/eval-v2.md\n+ screenshots/v2/]
        V3P[prompts/v3.md\n+ change log]
        V3B[builds/v3/]
        V3E[evaluations/eval-v3.md\n+ screenshots/v3/]
        PE[PROMPT_EVOLUTION.md\nFINAL DELIVERABLE]
    end

    UI -->|frozen| ORIG
    ORIG -->|expand| V1P
    V1P -->|build| V1B
    V1B + ORIG -->|evaluate| V1E
    V1E + V1P -->|rewrite| V2P
    ORIG -.->|G1 alignment check| V2P
    V2P -->|build| V2B
    V2B + ORIG -->|evaluate| V2E
    V2E + V2P -->|rewrite| V3P
    ORIG -.->|G1 alignment check| V3P
    V3P -->|build| V3B
    V3B + ORIG -->|evaluate| V3E
    V1E + V2E + V3E + ORIG -->|compile| PE
```

**Key data flows to note:**
- `original.md` is read at EVERY guardrail G1 check — it's the north star
- Each `eval-v{N}.md` feeds the NEXT rewrite (not just a log)
- Each `prompts/v{N}.md` contains the PREVIOUS prompt plus the appended change log, creating a self-documenting chain
- `PROMPT_EVOLUTION.md` is written incrementally (updated after each round), not just at the end

---

## 4. Guardrail Integration Points

Where each guardrail is checked in the execution flow.

```mermaid
flowchart TD
    EXPAND[Expand one-liner → v1] -->|G3 word count\nG4 no new features| BUILD

    BUILD[Build vN] --> EVAL[Evaluate vN]

    EVAL --> ROUND_DECISION[Round Decision]
    ROUND_DECISION -->|G7 regression check| HALT_G7([HALT: Regression])
    ROUND_DECISION -->|S1 diminishing returns| WARN_S1[Log warning]
    ROUND_DECISION -->|S2 similarity check| WARN_S2[Log warning]
    ROUND_DECISION -->|S3 oscillation check| WARN_S3[Log / HALT if 2x]
    ROUND_DECISION -->|G2 max rounds check| FINALIZE([Finalize])
    ROUND_DECISION -->|Continue| REWRITE

    REWRITE[Rewrite prompt] -->|G1 intent alignment| VIO_G1{Violation?}
    REWRITE -->|G3 word count| VIO_G3{Violation?}
    REWRITE -->|G4 feature explosion| VIO_G4{Violation?}
    REWRITE -->|G5 tech stack drift| VIO_G5{Violation?}
    REWRITE -->|G6 protect high scores| VIO_G6{Violation?}

    VIO_G1 -->|Yes| STRIP[Strip + log violation]
    VIO_G3 -->|Yes| STRIP
    VIO_G4 -->|Yes| STRIP
    VIO_G5 -->|Yes| STRIP
    VIO_G6 -->|Yes| STRIP

    STRIP --> G8_CHECK{G8: 3+ violations?}
    G8_CHECK -->|Yes| HALT_G8([HALT: Too many violations])
    G8_CHECK -->|No| BUILD
    VIO_G1 -->|No| BUILD
    VIO_G3 -->|No| BUILD
    VIO_G4 -->|No| BUILD
    VIO_G5 -->|No| BUILD
    VIO_G6 -->|No| BUILD
```

### Guardrail Responsibility Matrix

| Guardrail | Checked In | Protocol File | Action on Trigger |
|-----------|-----------|---------------|-------------------|
| G1 — Intent Lock | Rewrite step | GUARDRAILS.md | Strip violation, log, increment counter |
| G2 — Max Iterations | Round decision | CLAUDE.md | Finalize run |
| G3 — Prompt Size | Post-expand, post-rewrite | GUARDRAILS.md | Compress prompt |
| G4 — No Feature Explosion | Post-expand, post-rewrite | GUARDRAILS.md | Strip net-new features |
| G5 — No Tech Stack Drift | Post-rewrite v2+ | GUARDRAILS.md | Revert tech changes |
| G6 — Protect High Scores | Post-rewrite | GUARDRAILS.md | Restore removed elements |
| G7 — Halt on Regression | Round decision | SELF_IMPROVE.md | Halt run |
| G8 — Max Violations | After any G1-G6 trigger | GUARDRAILS.md | Halt run if counter ≥ 3 |
| S1 — Diminishing Returns | Round decision (N ≥ 3) | SELF_IMPROVE.md | MANDATORY STOP after 2 consecutive sub-0.5 improvements |
| S2 — Prompt Similarity | Post-rewrite | GUARDRAILS.md | Log warning |
| S3 — Oscillation | Post-rewrite (compare to ALL prior versions) | GUARDRAILS.md | Log; HALT_OSCILLATION if 2nd occurrence |

---

## 5. Evaluation Pipeline

How code review + visual review + self-critique combine into a composite score.

### Input Sources
- `builds/v{N}/` — all HTML, CSS, JS files
- Chrome screenshot(s) via `--chrome` integration
- `evaluations/screenshots/v{N}/` — saved screenshot files
- `prompts/original.md` — alignment reference
- `EVALUATION.md` — scoring rubric and criteria

### Three-Method Pipeline

```
Code Review  ──┐
                ├──► Per-Criterion Scores ──► Weighted Average ──► Composite Score X/10
Visual Review ─┘                                                          │
                                                                          ▼
Self-Critique ────────────────────────────────────────────► Qualitative Observations
                                                                   (not scored — informs
                                                                    next rewrite targets)
```

### Fixed Criteria with Weights

| Criterion | Weight | Primary Evidence Source |
|-----------|--------|------------------------|
| Intent Alignment | 25% | Code review + self-critique |
| Visual Quality | 20% | Screenshot review (primary) + code review |
| Code Quality | 15% | Code review only |
| Completeness | 15% | Code review + visual review |
| Content Relevance | 15% | Code review (text content) + visual review |
| Responsiveness | 10% | Code review (media queries) + optional mobile screenshot |

### Prompt-Specific Criteria
Derived from the one-liner at intake. Examples:
- "beauty website" → **Aesthetic Impact** (weight: 10%, adjusts other weights proportionally)
- "representing horses" → **Subject Faithfulness** (weight: 10%)
- "dark mode" → **Dark Theme Consistency** (weight: 10%)

When prompt-specific criteria are added, fixed-criteria weights are rescaled to sum with new criteria to 100%.

### Visual Review Process
1. Engine calls Chrome via `--chrome` to open `builds/v{N}/index.html`
2. Screenshots taken at 1440px width (desktop) → saved as `screenshots/v{N}/desktop.png`
3. If responsiveness is a scored criterion: screenshot at 375px width → saved as `screenshots/v{N}/mobile.png`
4. Engine visually analyzes: first impression, color palette, typography, image quality, layout balance, prompt feel-match
5. Visual scores feed directly into Visual Quality and any aesthetic criteria

### Composite Score Formula
```
Composite = Σ (criterion_score × criterion_weight) / Σ (criterion_weights)
```
Reported as a single decimal (e.g., 7.2/10).

---

## 6. Run Directory Structure

Exact layout of a complete 3-round run.

```
runs/
└── horse-website/                         ← run name (slugified from one-liner)
    ├── prompts/
    │   ├── original.md                    ← FROZEN: user's exact one-liner
    │   ├── v1.md                          ← Expanded prompt (no change log — first version)
    │   ├── v2.md                          ← Rewritten prompt + change log table
    │   └── v3.md                          ← Rewritten prompt + change log table
    ├── builds/
    │   ├── v1/
    │   │   ├── index.html
    │   │   ├── styles.css
    │   │   ├── script.js
    │   │   └── assets/
    │   │       └── hero-horse.jpg         ← Downloaded from Unsplash/Pexels via Chrome
    │   ├── v2/
    │   │   ├── index.html
    │   │   ├── styles.css
    │   │   ├── script.js
    │   │   └── assets/
    │   └── v3/
    │       ├── index.html
    │       ├── styles.css
    │       ├── script.js
    │       └── assets/
    ├── evaluations/
    │   ├── eval-v1.md                     ← Scores, visual assessment, strengths/weaknesses
    │   ├── eval-v2.md
    │   ├── eval-v3.md
    │   └── screenshots/
    │       ├── v1/
    │       │   ├── desktop.png
    │       │   └── mobile.png             ← Optional, if responsiveness tested
    │       ├── v2/
    │       │   ├── desktop.png
    │       │   └── mobile.png
    │       └── v3/
    │           ├── desktop.png
    │           └── mobile.png
    └── PROMPT_EVOLUTION.md                ← Final deliverable: full traceability log
```

### File Immutability Rules
- `prompts/original.md` — NEVER modified after creation
- `builds/v{N}/` — NEVER modified after evaluation begins for that round
- `evaluations/eval-v{N}.md` — NEVER modified after creation (append-only PROMPT_EVOLUTION.md)
- `prompts/v{N}.md` (N > 1) — Written once, never modified

---

## 7. CLAUDE.md Role

The master `CLAUDE.md` is the orchestrator. It is the FIRST file Claude Code reads on session start, and it controls everything.

### What CLAUDE.md Contains

1. **Engine Identity** — Tells Claude Code: "You are the SIPE protocol engine. Your job is to run self-improving prompt iterations."

2. **Protocol File Loading Order** — Explicit instruction to read files in this order:
   - `GUARDRAILS.md` (always-active constraints)
   - `EVALUATION.md` (scoring rubric — needed before any evaluation)
   - `SELF_IMPROVE.md` (full cycle protocol)
   - `LAUNCH.md` (only for user context — not re-read per round)

3. **Run Initialization Protocol** — When a user provides a one-liner:
   - Derive run name
   - Create directory structure
   - Write `original.md`
   - Initialize `PROMPT_EVOLUTION.md` from template

4. **Round Orchestration Loop** — The main control structure:
   ```
   For N = 1 to max_rounds:
     Read prompts/vN.md
     Execute SELF_IMPROVE.md §Build
     Execute EVALUATION.md §Evaluate
     Execute SELF_IMPROVE.md §RoundDecision
     If continue: execute SELF_IMPROVE.md §Rewrite → write prompts/v(N+1).md
   Finalize PROMPT_EVOLUTION.md
   ```

5. **Guardrail Authority** — CLAUDE.md establishes that GUARDRAILS.md rules are binding and override any other instruction. Violations must be handled before proceeding.

6. **Immutability Enforcement** — Explicit rule: never modify `original.md`, never modify completed `builds/v{N}/` directories.

7. **Global Constraints** — From the spec:
   - Lite-mode builds only (Lead Agent writes all code directly)
   - Default stack: HTML + CSS + vanilla JS
   - Max build time per round: 5 minutes
   - Max total run time: 20 minutes

### How CLAUDE.md Orchestrates Other Files

```
CLAUDE.md
├── references → GUARDRAILS.md    (binding constraints, checked throughout)
├── references → EVALUATION.md    (scoring rubric, used in eval step)
├── references → SELF_IMPROVE.md  (cycle protocol, used every round)
├── references → templates/PROMPT_EVOLUTION_TEMPLATE.md  (at run init)
└── governs   → runs/{run}/       (all artifacts written here)
```

---

## 8. Protocol File Dependency Graph

```mermaid
graph TD
    USER([User Launch Prompt]) --> CLAUDE[CLAUDE.md]
    CLAUDE --> GUARD[GUARDRAILS.md]
    CLAUDE --> EVAL[EVALUATION.md]
    CLAUDE --> SELF[SELF_IMPROVE.md]
    CLAUDE --> TMPL[templates/PROMPT_EVOLUTION_TEMPLATE.md]

    SELF --> GUARD
    SELF --> EVAL

    CLAUDE --> ORIG[runs/run/prompts/original.md]
    ORIG --> SELF

    SELF --> VN[runs/run/prompts/vN.md]
    VN --> BUILD[runs/run/builds/vN/]
    BUILD --> EVALr[runs/run/evaluations/eval-vN.md]
    EVAL --> EVALr
    EVALr --> SELF

    GUARD --> EVALr
    GUARD --> VN

    EVALr --> PE[runs/run/PROMPT_EVOLUTION.md]
    TMPL --> PE

    style ORIG fill:#ff9999,stroke:#cc0000
    style BUILD fill:#ccffcc,stroke:#009900
    style PE fill:#ffffcc,stroke:#cccc00
```

**Legend:**
- Red: Immutable artifact
- Green: Build artifact (written once)
- Yellow: Incrementally updated deliverable

---

## Design Decisions

### Why Markdown Protocol Files?
See `docs/adr/001-protocol-engine-design.md`

### Why Lite-Mode Builds?
The POC tests whether prompts improve — not whether the build agent is sophisticated. Lite-mode keeps builds fast and deterministic, so score changes can be attributed to prompt changes, not agent variance.

### Why Incremental PROMPT_EVOLUTION.md?
Writing it incrementally means a partial run (due to context limits or user interruption) still produces a usable traceability log. The final section is filled in at run end.

### Why Derive Criteria Per-Run?
Fixed criteria alone can't judge "beauty" in a horse website vs "functionality" in a task tracker. Prompt-specific criteria ensure the rubric is calibrated to what the user actually asked for.

### Why Screenshots Are Non-Optional?
Code review cannot assess visual quality, aesthetic impact, or whether the site "feels right." The spec explicitly states visual review is the core differentiator of this POC. The engine requires `claude --chrome` to be meaningful.
