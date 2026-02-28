# File Structure — Self-Improving Prompt Engine (SIPE)

## Engine Root: `D:\ai-self-improving-prompts\`

This is the engine directory. It contains only protocol files and run outputs. No app code is ever written here at the root level. All generated builds live under `runs/`.

---

## Protocol Files (Root Level)

These files define the engine's behavior. They are read by Claude Code at the start of each run and referenced throughout the lifecycle. They are never modified during a run.

```
D:\ai-self-improving-prompts\
├── CLAUDE.md
├── SELF_IMPROVE.md
├── GUARDRAILS.md
├── EVALUATION.md
├── LAUNCH.md
├── README.md
└── spec.md
```

### `CLAUDE.md`
**Role:** Master orchestrator. The first and only file Claude Code reads automatically when launched in this directory.

**Contents:**
- Declares that this is SIPE and links to all other protocol files
- Defines the run lifecycle state machine (INIT → EXPAND → BUILD → EVALUATE → REWRITE → FINALIZE)
- Specifies which file to consult at each lifecycle state
- Defines global engine rules (no sub-agents, append-only log, original.md is immutable, etc.)
- Tells the engine how to handle its own errors and unexpected states

**When consulted:** Always — it is the entry point.

---

### `SELF_IMPROVE.md`
**Role:** Iteration loop protocol. Defines what happens inside each round.

**Contents:**
- EXPAND protocol: how to turn a one-liner into a structured prompt v1
- BUILD protocol: how to build a static site in lite-mode (lead agent writes directly)
- EVALUATE trigger: when to switch to EVALUATION.md
- REWRITE protocol: how to read the evaluation and produce the next prompt version
- Round management: how to count rounds, detect max reached, trigger early stop
- Change log format: the structured table appended to each prompt file

**When consulted:** At the start of each round (EXPAND, BUILD, REWRITE states).

---

### `GUARDRAILS.md`
**Role:** Constraint enforcement. The rulebook consulted before every state transition.

**Contents:**
- G1: Original Intent Lock — definition, detection method, correction protocol
- G2: Max Iterations Cap — default 3, max 5, enforcement timing
- G3: Prompt Size Limit — 500-word ceiling, compression protocol
- G4: No Feature Explosion — feature comparison method, stripping protocol
- G5: No Tech Stack Drift — stack locking mechanism, enforcement timing
- G6: No Deletion of Working Elements — element tracking, protection verification protocol
- G7: Halt on Regression — score comparison threshold (>1 point decrease), halt procedure
- G8: Max Guardrail Violations — counter mechanism, threshold (3 violations), halt procedure
- S1: Diminishing Returns — threshold (<0.5 points), early stop recommendation
- S2: Prompt Similarity — similarity detection (>90% identical), warning protocol
- S3: Oscillation Detection — change reversal detection, double-trigger halt
- Violation log format: how violations are written to PROMPT_EVOLUTION.md

**When consulted:** Before every REWRITE (G1, G3, G4, G5, G6), after every EVALUATE (G7, G8, S1, S2, S3).

---

### `EVALUATION.md`
**Role:** Scoring rubric and evaluation methodology.

**Contents:**
- Fixed criteria definitions and weights: Intent Alignment (25%), Visual Quality (20%), Code Quality (15%), Completeness (15%), Content Relevance (15%), Responsiveness (10%)
- Dynamic criteria derivation: keyword extraction rules for one-liner parsing, how additional criteria are added to the rubric, normalization of weights when dynamic criteria are added
- Code review protocol: what to read, what to look for, how to score each criterion from code
- Visual review protocol: Chrome integration steps, screenshot procedure, how to score from screenshot, degraded mode (Chrome unavailable)
- Self-critique protocol: the three mandatory questions and how answers map to scores
- Evaluation report template (eval-vN.md format): complete section-by-section format with field descriptions
- Score confidence flags: `[code-only]` flag for degraded mode, 10% confidence penalty rule
- Composite score calculation: weighted average formula

**When consulted:** During EVALUATE state (after each build).

---

### `LAUNCH.md`
**Role:** User-facing launch prompts.

**Contents:**
- Standard launch prompt (copy-paste ready): includes one-liner placeholder, max rounds config, Chrome prerequisite reminder
- Custom config launch prompt: for advanced users who want to override defaults (max rounds, evaluation weight adjustments)
- Pre-flight checklist: Chrome extension installed, `claude --chrome` flag, Chrome open and connected
- Example runs with expected output descriptions
- How to interpret PROMPT_EVOLUTION.md after a run

**When consulted:** By the user — not by the engine. The engine reads the user's launched prompt to extract the one-liner and config.

---

### `README.md`
**Role:** Human setup and usage guide.

**Contents:**
- What SIPE is and what question it answers
- Prerequisites: Claude Code, Chrome, Claude in Chrome extension
- Setup steps: how to install, how to launch with `claude --chrome`
- How to read the output (PROMPT_EVOLUTION.md, builds/)
- Example output descriptions
- Known limitations and degraded mode explanation
- How to run multiple experiments (runs are self-contained)

**When consulted:** By humans, not the engine.

---

### `spec.md`
**Role:** Original product specification (traceability artifact).

**Contents:** The original spec as authored. Not modified after initial build. Preserved for traceability.

**When consulted:** Reference only. Not part of the engine's runtime.

---

## Templates Directory

```
templates/
└── PROMPT_EVOLUTION_TEMPLATE.md
```

### `templates/PROMPT_EVOLUTION_TEMPLATE.md`
**Role:** Blank template for the traceability log. Copied to `runs/{run-name}/PROMPT_EVOLUTION.md` at INIT.

**Contents:**
- Header with run metadata fields (run name, one-liner, max rounds, Chrome available, date)
- Frozen Original Prompt section (filled at INIT)
- Evaluation Rubric section (fixed + dynamic criteria, filled at INIT)
- Per-round sections (repeated for each round): prompt used, scores table, composite score, strengths, weaknesses, guardrail check results
- Violations Log section (append-only during run)
- Final Verdict section (filled at FINALIZE): score trajectory, IMPROVED/PLATEAU/REGRESSED verdict, reasoning

**When consulted:** Copied at INIT. Appended to throughout the run. Never modified in-place — only appended.

---

## Docs Directory (Build-Time Artifacts)

```
docs/
├── ORIGINAL_SPEC.md        ← Copy of spec.md (traceability)
├── REQUIREMENTS.md         ← User stories in Given/When/Then format
├── SCOPE.md                ← MVP features vs. out of scope
├── ARCHITECTURE.md         ← This architecture document
├── STRUCTURE.md            ← This file
├── adr/
│   └── 001-initial-architecture.md   ← Architecture decision record
└── reviews/                ← Checkpoint review outputs (from build process)
```

These are factory build artifacts — produced during the SIPE engine's own construction, not during user runs. They document the engine's own design decisions.

---

## Runs Directory (Runtime Outputs)

```
runs/
└── {run-name}/             ← One directory per run (e.g., "horse-website", "dark-dashboard")
    ├── prompts/
    │   ├── original.md     ← Frozen one-liner (written at INIT, never modified)
    │   ├── v1.md           ← Expanded prompt (written at EXPAND)
    │   ├── v2.md           ← Rewritten prompt with change log (written at REWRITE_1)
    │   └── v3.md           ← Rewritten prompt with change log (written at REWRITE_2)
    ├── builds/
    │   ├── v1/             ← Static site from prompt v1
    │   │   ├── index.html
    │   │   ├── style.css
    │   │   ├── script.js
    │   │   └── assets/     ← Images downloaded via Chrome (royalty-free sources)
    │   ├── v2/
    │   └── v3/
    ├── evaluations/
    │   ├── eval-v1.md      ← Full evaluation report for v1
    │   ├── eval-v2.md
    │   ├── eval-v3.md
    │   └── screenshots/
    │       ├── v1/
    │       │   ├── desktop.png   ← 1440px viewport screenshot
    │       │   └── mobile.png    ← 375px viewport screenshot (if applicable)
    │       ├── v2/
    │       └── v3/
    └── PROMPT_EVOLUTION.md ← Append-only traceability log (master record of the run)
```

### Run Naming Convention
Run names are derived from the one-liner by the engine at INIT:
- Take the subject noun(s) from the one-liner
- Slugify: lowercase, hyphens for spaces, strip special chars
- Examples: "make a beauty website representing horses" → `horse-website`
- Examples: "build a dark mode developer dashboard" → `dark-dev-dashboard`
- If a collision occurs (run dir already exists), append a numeric suffix: `horse-website-2`

### Run Isolation Guarantee
Each run is fully self-contained. Protocol files are read but never modified. Multiple runs can coexist. Deleting a run directory removes all trace of that run without affecting others or the engine.

---

## Factory Infrastructure

```
.claude/
└── factory-rules.md        ← Inherited factory rules from D:\ai-factory
```

This file contains the factory's master CLAUDE.md rules, copied here for reference. The engine does not require the factory to operate — this is a standalone system.

---

## File Count Summary

| Category | Count | Notes |
|----------|-------|-------|
| Protocol files | 6 | CLAUDE.md, SELF_IMPROVE.md, GUARDRAILS.md, EVALUATION.md, LAUNCH.md, README.md |
| Templates | 1 | PROMPT_EVOLUTION_TEMPLATE.md |
| Docs (build artifacts) | 5 | ARCHITECTURE.md, STRUCTURE.md, REQUIREMENTS.md, SCOPE.md, ADR |
| Per-run outputs | Variable | 3 prompts + 3 builds + 3 eval reports + screenshots + 1 evolution log |
| Factory infra | 1 | .claude/factory-rules.md |
