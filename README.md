# Self-Improving Prompt Engine (SIPE)

An AI that autonomously improves its own prompts through build-evaluate-rewrite cycles.

## What Is This?

SIPE takes a prompt describing what to build — anything from a quick one-liner to a detailed multi-paragraph description (up to 2000 characters) — and expands it into a buildable prompt, builds a working static site, evaluates the result visually (via Chrome screenshots) and through code review, rewrites the prompt to address weaknesses, and repeats for up to 5 rounds. The deliverable is **PROMPT_EVOLUTION.md** — a traceability log proving whether AI can meaningfully improve its own prompts through autonomous cycles. No frontend, no backend — this is a set of markdown protocol files that drive Claude Code.

## Prerequisites

Before running SIPE, ensure:

- [ ] **Claude Code** is installed and accessible
- [ ] **Claude in Chrome extension** is installed from the [Chrome Web Store](https://chromewebstore.google.com)
- [ ] **Chrome browser** is open with the extension connected
- [ ] You will launch with: **`claude --chrome`** (not just `claude`)

## Quick Start

1. **Open terminal** in any directory
2. **Navigate to SIPE:**
   ```bash
   cd /path/to/ai-self-improving-prompts
   ```
3. **Launch Claude Code with Chrome integration:**
   ```bash
   claude --chrome
   ```
4. **Copy and paste this launch prompt** into Claude Code:

```
Read CLAUDE.md first, then follow its Protocol Loading Order to read GUARDRAILS.md, EVALUATION.md, and SELF_IMPROVE.md. You are the Self-Improving Prompt Engine (SIPE).

Run SIPE on this prompt:
> make a beauty website representing horses

Execute 3 rounds of build-evaluate-rewrite. Follow CLAUDE.md as the master protocol.
Use Chrome (--chrome) for visual evaluation. Log everything to PROMPT_EVOLUTION.md.
```

5. **Wait for completion** (~15-20 minutes for a 3-round run)
6. **Open the results** at `runs/{run-name}/PROMPT_EVOLUTION.md` to see the full traceability log

## Example Prompts

SIPE works best with visual or aesthetic prompts. Your input can range from a short one-liner to a detailed description — the engine handles both.

### Short prompts (one-liners)

- "create a minimalist portfolio for a photographer"
- "build a dark mode task dashboard with a glassmorphism aesthetic"
- "make a cozy landing page for a coffee shop"
- "design a vibrant music festival website"
- "make a retro 80s arcade game website"

### Detailed prompts

- "Build a luxury real estate landing page with a hero video section, property cards with hover animations, a neighborhood guide with interactive maps, and a contact form. Use a palette of charcoal, gold, and white with serif headings."
- "Create a unified design system for a product family of 3 mobile apps that share a common design language. Include design tokens for colors, typography, spacing, and shadows. Show mockups for key screens across all 3 apps with a migration guide."
- "Design a UX review for a sales training app — audit the first-time user flow, empty states, error states, and onboarding screens. Produce annotated mockups with specific recommendations for each screen."

Prompts can be up to 2000 characters. Minimum 3 words.

## How It Works

SIPE executes a deterministic cycle for each round:

1. **Intake** → Freeze the user's prompt and extract intent keywords
2. **Expand** → Generate a structured, buildable prompt v1
3. **Build** → Create a working static site in `runs/{run-name}/builds/v{N}/`
4. **Evaluate** → Code review + Chrome screenshot review + self-critique
5. **Rewrite** → Address weaknesses in the prompt with specific, traceable changes
6. **Repeat** → Up to max rounds (default 3, max 5)
7. **Finalize** → Generate PROMPT_EVOLUTION.md with full audit trail

**Termination Conditions:**
- Max rounds reached
- Diminishing returns detected (improvement plateau)
- Regression detected (score drops > 1.0 point)
- 3 guardrail violations triggered

## Guardrails

SIPE operates under **8 hard guardrails** (violations halt the run) and **3 soft guardrails** (violations log warnings):

### Hard Guardrails (G1-G8)
- **G1 — Original Intent Lock:** Intent keywords from the original prompt are frozen and protected
- **G2 — Max Iterations Cap:** Default 3 rounds, max 5
- **G3 — Prompt Size Limit:** Rewritten prompts must stay ≤ 500 words
- **G4 — No Feature Explosion:** Rewrites may refine existing features but cannot add entirely new ones
- **G5 — No Tech Stack Drift:** Tech stack is locked after v1 (no React → vanilla JS switches mid-run)
- **G6 — No Deletion of Working Elements:** High-scoring elements (7/10+) are protected and cannot be removed
- **G7 — Halt on Regression:** Stops immediately if score drops > 1.0 point
- **G8 — Max Guardrail Violations:** Halts after 3 total violations

### Soft Guardrails (S1-S3)
- **S1 — Diminishing Returns:** Warns if improvement is < 0.5 points; mandatory stop after 2 consecutive sub-0.5 rounds
- **S2 — Prompt Similarity:** Warns if rewritten prompt is > 90% identical to previous version
- **S3 — Oscillation Detection:** Warns if changes are reversed; halts after 2 oscillations

All guardrails are deterministic and binding. See `GUARDRAILS.md` for full enforcement details.

## Output Structure

After a run completes, the directory tree looks like this:

```
.
└── runs/
    └── {run-name}/
        ├── prompts/
        │   ├── original.md            ← Frozen user prompt (immutable)
        │   ├── v1.md                  ← Expanded prompt v1
        │   ├── v2.md                  ← Rewritten prompt v2
        │   ├── v3.md                  ← Rewritten prompt v3 (if applicable)
        │   └── features.md            ← Frozen feature list from v1
        ├── builds/
        │   ├── v1/                    ← Static site code from prompt v1
        │   ├── v2/                    ← Static site code from prompt v2
        │   └── v3/                    ← Static site code from prompt v3
        ├── evaluations/
        │   ├── eval-v1.md             ← Evaluation report for v1
        │   ├── eval-v2.md             ← Evaluation report for v2
        │   ├── eval-v3.md             ← Evaluation report for v3
        │   └── screenshots/
        │       ├── v1/                ← Screenshots of v1 rendered in Chrome
        │       ├── v2/                ← Screenshots of v2 rendered in Chrome
        │       └── v3/                ← Screenshots of v3 rendered in Chrome
        └── PROMPT_EVOLUTION.md        ← Full traceability log (the main output)
```

**Open `PROMPT_EVOLUTION.md`** to see:
- Original prompt and extracted intent keywords
- All prompt versions with change logs
- Evaluation scores per round (intent alignment, visual quality, code quality, completeness, content relevance, responsiveness)
- Comparison of scores across rounds
- Reasons the run terminated (max rounds, diminishing returns, regression, etc.)
- Full guardrail violation log (if any)

## Without Chrome

If you cannot use `--chrome`, visual evaluation is **degraded**:
- Code review still runs (HTML structure, CSS, component design)
- Screenshot review is skipped
- Evaluation scores are marked as **UNVERIFIABLE** (code-inferred only)
- The final verdict will note that visual quality assessment was incomplete

**Recommended:** Use Chrome for the most meaningful evaluation.

## Limitations (v1.0)

- **Static sites only** — HTML + CSS + vanilla JS (or React if the prompt implies a full app)
- **No backend** — No databases, APIs, or server-side logic
- **No deployment** — Builds are local only
- **One run at a time** — Cannot run multiple SIPE instances in parallel
- **Visual evaluation requires Chrome** — Without it, subjective quality assessment is limited
- **No Lighthouse/PageSpeed testing** — Evaluation is screenshot and code-based, not performance tooling

## What Each File Does

| File | Purpose |
|------|---------|
| **CLAUDE.md** | Master rules — orchestrates the entire engine. Read this first. |
| **GUARDRAILS.md** | All 8 hard + 3 soft guardrails with enforcement logic. |
| **EVALUATION.md** | Scoring rubric, evaluation criteria (fixed + derived), report format. |
| **SELF_IMPROVE.md** | Full cycle protocol: intake, expand, build, evaluate, rewrite, finalize. |
| **LAUNCH.md** | Pre-written launch prompts for users to copy-paste. |
| **README.md** | This file — setup and usage guide. |
| **templates/PROMPT_EVOLUTION_TEMPLATE.md** | Template for the traceability log. |

## Running a Custom Prompt

To run SIPE on your own prompt:

1. Launch: `claude --chrome`
2. Paste the launch prompt template (from Quick Start above), replacing the example with your own prompt
3. Optionally specify max rounds (1-5): `Execute 3 rounds` → change to `Execute 5 rounds` if desired
4. The engine creates a run directory, builds all versions, evaluates each, and logs results

Your prompt can be as short as a single sentence or as detailed as a multi-paragraph specification — SIPE expands short prompts and works directly from detailed ones.

## Success Criteria

A successful run demonstrates:
1. **Composite score increases** (or holds steady) across all rounds
2. **PROMPT_EVOLUTION.md clearly logs WHY each change was made**
3. **Changes are meaningful** (not just rearranging adjectives)
4. **No critical guardrail violations** (or violations caught and handled gracefully)
5. **A human reviewer would agree** that the final build is better than v1

## Troubleshooting

**Chrome extension not connecting?**
- Ensure the extension is installed from the Chrome Web Store
- Restart Chrome
- Try reconnecting from the Claude Code UI

**Build fails partway through?**
- SIPE will log the error in PROMPT_EVOLUTION.md
- Check the build directory at `runs/{run-name}/builds/v{N}/` for clues
- You can manually edit the prompt and retry by passing it back to SIPE

**Runs take too long?**
- Runs typically complete in 15-20 minutes
- Each build (v1, v2, v3) takes ~3-4 minutes
- Evaluation and rewrite add ~1-2 minutes per round
- Consider reducing max rounds to 2

**How do I re-run with a different prompt?**
- Just paste a new launch prompt with a different prompt
- SIPE will create a new run directory with a new slug
- Previous runs are preserved

## License

MIT

---

For full technical details, see:
- **CLAUDE.md** — Engine orchestration and protocol loading
- **GUARDRAILS.md** — Hard/soft guardrail enforcement
- **EVALUATION.md** — Scoring rubric and evaluation methods
- **SELF_IMPROVE.md** — Self-evaluation and rewrite protocol
