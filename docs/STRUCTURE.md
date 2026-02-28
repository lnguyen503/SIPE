# SIPE Directory Structure

Complete layout of every file and folder in `D:\ai-self-improving-prompts\`.

---

## Full Directory Tree

```
D:\ai-self-improving-prompts\
│
├── CLAUDE.md                              ← MASTER ORCHESTRATOR (read this first)
├── SELF_IMPROVE.md                        ← Build-evaluate-rewrite cycle protocol
├── GUARDRAILS.md                          ← All guardrail rules (G1-G8, S1-S3)
├── EVALUATION.md                          ← Scoring rubric and evaluation protocol
├── LAUNCH.md                              ← User-facing launch prompts
├── README.md                              ← Setup, prerequisites, first-run guide
│
├── docs/
│   ├── ORIGINAL_SPEC.md                   ← Original spec (for traceability)
│   ├── REQUIREMENTS.md                    ← User stories in Given/When/Then format
│   ├── SCOPE.md                           ← MVP vs future features
│   ├── ARCHITECTURE.md                    ← This engine's architecture (this file's neighbor)
│   ├── STRUCTURE.md                       ← This file
│   ├── adr/
│   │   └── 001-protocol-engine-design.md  ← Key design decision ADR
│   └── reviews/                           ← Devil's Advocate + Scalability review outputs
│
├── templates/
│   └── PROMPT_EVOLUTION_TEMPLATE.md       ← Template for run traceability logs
│
├── runs/                                  ← All run outputs live here (gitignored or not)
│   ├── horse-website/                     ← Example run (name slugified from one-liner)
│   │   ├── prompts/
│   │   │   ├── original.md               ← FROZEN: exact user one-liner, never modified
│   │   │   ├── v1.md                     ← Expanded prompt (no change log)
│   │   │   ├── v2.md                     ← Rewritten prompt + change log table
│   │   │   └── v3.md                     ← Rewritten prompt + change log table
│   │   ├── builds/
│   │   │   ├── v1/
│   │   │   │   ├── index.html            ← Main HTML file (must be openable in browser)
│   │   │   │   ├── styles.css            ← All styles (or style.css — consistent per build)
│   │   │   │   ├── script.js             ← Optional — only if interactivity needed
│   │   │   │   └── assets/
│   │   │   │       └── *.jpg / *.png     ← Images sourced via Chrome during build
│   │   │   ├── v2/
│   │   │   │   ├── index.html
│   │   │   │   ├── styles.css
│   │   │   │   ├── script.js
│   │   │   │   └── assets/
│   │   │   └── v3/
│   │   │       ├── index.html
│   │   │       ├── styles.css
│   │   │       ├── script.js
│   │   │       └── assets/
│   │   ├── evaluations/
│   │   │   ├── eval-v1.md                ← Evaluation report: scores, assessment, critique
│   │   │   ├── eval-v2.md
│   │   │   ├── eval-v3.md
│   │   │   └── screenshots/
│   │   │       ├── v1/
│   │   │       │   ├── desktop.png       ← Screenshot at 1440px viewport
│   │   │       │   └── mobile.png        ← Screenshot at 375px (if responsiveness tested)
│   │   │       ├── v2/
│   │   │       │   ├── desktop.png
│   │   │       │   └── mobile.png
│   │   │       └── v3/
│   │   │           ├── desktop.png
│   │   │           └── mobile.png
│   │   └── PROMPT_EVOLUTION.md           ← Final deliverable: full traceability log
│   └── {next-run}/                       ← Each run gets its own directory
│
└── output/                               ← (Optional) Copies of PROMPT_EVOLUTION.md
    └── horse-website-evolution.md        ← For easy access without navigating runs/
```

---

## File Descriptions

### Protocol Files (Root Level)

#### `CLAUDE.md`
The entry point and master orchestrator. Claude Code reads this first on every session start. Contains:
- Engine identity and purpose statement
- Instruction to load all other protocol files before executing
- Run initialization protocol (create directory structure, write original.md)
- Main iteration loop definition (N rounds, how to sequence each phase)
- Global constraints (lite-mode only, max round time, tech defaults)
- Guardrail authority declaration (GUARDRAILS.md rules are binding)
- Immutability rules (what can never be modified)

#### `SELF_IMPROVE.md`
The cycle protocol. Contains the detailed how-to for every phase of each round:
- **§ Intake:** How to freeze original.md, how to name runs
- **§ Expand:** How to turn a one-liner into a structured buildable prompt
- **§ Build:** Lite-mode build instructions, image sourcing via Chrome, file naming conventions
- **§ Evaluate:** How to call EVALUATION.md, how to write eval-v{N}.md
- **§ Round Decision:** Logic for ITERATE / STOP_EARLY / HALT
- **§ Rewrite:** How to read eval report, target weaknesses, draft improvements
- **§ Finalize:** How to write the final PROMPT_EVOLUTION.md verdict section

#### `GUARDRAILS.md`
All safety constraints. Contains:
- G1–G8 hard guardrails with exact violation detection logic
- S1–S3 soft guardrails with warning format
- Violation logging format (what to write to PROMPT_EVOLUTION.md)
- Violation counter rules (how to count, when G8 triggers)
- Correction procedures for each guardrail type (strip / compress / revert)
- Examples of violations and correct resolutions

#### `EVALUATION.md`
The scoring rubric. Contains:
- Fixed criteria table with weights (Intent Alignment 25%, Visual Quality 20%, etc.)
- How to derive prompt-specific criteria from the one-liner
- Weight rescaling formula when extra criteria are added
- Code review checklist (HTML structure, CSS, JS, responsiveness, content)
- Visual review checklist (color, typography, layout, images, prompt feel-match)
- Self-critique questions (the three mandatory questions)
- Composite score formula
- `eval-v{N}.md` output format (the exact markdown template to use)
- Strength-locking rules (7/10+ elements are protected per G6)

#### `LAUNCH.md`
User-facing. Contains two ready-to-paste launch prompts:
1. **Standard Run:** "Run SIPE on: [one-liner]" — uses default 3 rounds
2. **Custom Rounds:** "Run SIPE on: [one-liner] | max-rounds: N" — up to 5 rounds
Includes a brief explanation of what will happen and where to find outputs.

#### `README.md`
Human-readable setup guide. Contains:
- Prerequisites checklist (Claude Code version, Chrome extension)
- Step-by-step: install Chrome extension, launch `claude --chrome`
- Quick-start example (horse website)
- Explanation of outputs (what PROMPT_EVOLUTION.md contains)
- Troubleshooting: what to do if Chrome integration fails

---

### Template Files

#### `templates/PROMPT_EVOLUTION_TEMPLATE.md`
The structural template for every run's traceability log. Pre-populated sections:
- Run metadata (name, one-liner, date, max rounds)
- Original prompt (frozen)
- Per-round section template (score table, changes, screenshots reference)
- Guardrail violation log table
- Soft guardrail warning log
- Final verdict section (score trajectory, verdict type, human-readable summary)

---

### Docs Files (Factory Artifacts)

#### `docs/ORIGINAL_SPEC.md`
Original spec from the user — preserved for traceability. Not used by the engine during runs.

#### `docs/REQUIREMENTS.md`
User stories in Given/When/Then format. Not used by the engine during runs — used by the factory build process.

#### `docs/SCOPE.md`
MVP features vs out-of-scope features. Not used by the engine during runs.

#### `docs/ARCHITECTURE.md`
This engine's architecture document. Describes file inventory, execution flow, data flow, guardrail integration, evaluation pipeline, and CLAUDE.md's role.

#### `docs/STRUCTURE.md`
This file. Complete directory map.

#### `docs/adr/001-protocol-engine-design.md`
Architecture Decision Record: why markdown protocol files (not a coded application) is the right approach.

#### `docs/reviews/`
Output directory for Devil's Advocate and Scalability Review agents during the factory build process. Not relevant during normal SIPE runs.

---

### Run Artifacts (Generated Per Run)

#### `runs/{run-name}/prompts/original.md`
The user's exact one-liner, nothing else. Created once at intake. NEVER modified. All guardrail checks reference this file to verify alignment.

**Format:**
```markdown
# Original Intent (FROZEN)

{user's exact one-liner}

Frozen: {date}
Run: {run-name}
```

#### `runs/{run-name}/prompts/v1.md`
The expanded prompt for round 1. Contains structured instructions derived from the one-liner. No change log (it's the first version). Structured as:
- Goal / Purpose
- Visual Style Requirements
- Content Requirements
- Technical Requirements
- Section Structure
- Evaluation Criteria (prompt-specific ones derived here)

#### `runs/{run-name}/prompts/v{N}.md` (N > 1)
Expanded prompt from round N-1's evaluation, rewritten to address weaknesses. Same structure as v1.md, plus an appended change log:

```markdown
---
## Changes from v{N-1} → v{N}
| Change | Reason | Weakness Addressed |
|--------|--------|--------------------|
| ... | ... | ... |
```

#### `runs/{run-name}/builds/v{N}/`
Complete app built from `prompts/v{N}.md`. Default structure:
- `index.html` — single-page app, fully self-contained
- `styles.css` — all styles
- `script.js` — only if interactivity is needed
- `assets/` — images downloaded via Chrome (Unsplash/Pexels)

Once the engine begins evaluating v{N}, the `builds/v{N}/` directory is never modified.

#### `runs/{run-name}/evaluations/eval-v{N}.md`
Full evaluation report for round N. Contains:
- Prompt reference
- Screenshot references
- Per-criterion scores with written justification
- Composite score
- Visual assessment (from screenshot review)
- Strengths (protected for next round per G6)
- Weaknesses (drive next prompt rewrite)
- Self-critique answers
- Round recommendation: ITERATE / STOP_EARLY / HALT_REGRESSION

#### `runs/{run-name}/evaluations/screenshots/v{N}/desktop.png`
Full-page screenshot of `builds/v{N}/index.html` taken at 1440px viewport width via Chrome.

#### `runs/{run-name}/evaluations/screenshots/v{N}/mobile.png`
Screenshot at 375px viewport width. Created only if responsiveness is an active evaluation criterion.

#### `runs/{run-name}/PROMPT_EVOLUTION.md`
The final deliverable. Created from template at run start, updated after each round, finalized at run end. Contains the full story of the run: where it started, what changed, why, and whether it worked.
