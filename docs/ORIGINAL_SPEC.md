# App Spec: Self-Improving Prompt Engine (SIPE)

## Problem Statement

AI-driven app factories rely on prompts to define what gets built. Today, a human provides a prompt, reviews the output, manually writes feedback, and kicks off another iteration. This works but has two bottlenecks: (1) the human must evaluate subjective qualities like "visually stunning" or "intuitive," and (2) the human must translate that evaluation into actionable prompt improvements.

This engine removes the human from the iteration loop as a proof of concept. Given a one-liner like "make a beauty website representing horses," the AI expands it into a buildable prompt, builds it, evaluates its own output against the original intent, rewrites the prompt with improvements, and rebuilds — autonomously, with strict guardrails to prevent runaway behavior.

The question we're answering: **Can an AI meaningfully improve its own prompts through self-evaluation?**

## Target Users

1. **Factory Operator** — Someone who already uses the AI Factory (a companion AI build tool) and wants to see if autonomous prompt refinement produces better results than a single-shot build.
2. **Prompt Engineer** — Someone interested in whether AI can close the feedback loop on subjective requirements without human intervention.

## Core Features (MVP)

- [ ] Feature 1: **One-Liner Intake** — Accept a single sentence from the user (e.g., "make a beauty website representing horses") and expand it into a structured, buildable prompt (Prompt v1). The original one-liner is frozen and immutable for the entire run.
- [ ] Feature 2: **Autonomous Build Cycle** — Build a working app from the current prompt version using lite-mode (Lead Agent writes all code directly, no sub-agents). Each build version lives in its own subfolder under the run directory.
- [ ] Feature 3: **Self-Evaluation** — After each build, the engine reviews the generated code (HTML structure, CSS styling, component architecture, content, layout) and scores it against a set of evaluation criteria derived from the original prompt. Produces a structured evaluation report with scores and observations.
- [ ] Feature 4: **Prompt Rewriter** — Based on the evaluation, the engine rewrites the prompt to address identified weaknesses. Every change must state: what was wrong, what changed in the prompt, and why this should improve the next build. The rewriter cannot contradict or remove the original intent.
- [ ] Feature 5: **Traceability Log (PROMPT_EVOLUTION.md)** — A single document that records: the original prompt (immutable), each expanded prompt version, evaluation scores per round, specific changes made and why, and a final verdict on whether the prompt actually improved across rounds.
- [ ] Feature 6: **Guardrail Enforcement** — Hard limits that prevent the engine from going off the rails (see Guardrails section below). Violations are logged and halt the run.

## User Flows

### Flow 1: Standard Run (Happy Path)
1. User navigates to `the SIPE repository root` in Claude Code
2. User pastes the launch prompt with their one-liner and desired max rounds (default 3)
3. Engine reads CLAUDE.md and all protocol files
4. Engine creates a run directory: `runs/{run-name}/`
5. Engine expands the one-liner into Prompt v1 and logs it
6. Engine builds v1 of the app in `runs/{run-name}/builds/v1/`
7. Engine evaluates v1: reviews the code, scores against criteria, logs observations
8. Engine rewrites the prompt → Prompt v2, logging what changed and why
9. Engine builds v2 in `runs/{run-name}/builds/v2/`
10. Engine evaluates v2, compares to v1 scores
11. Engine rewrites the prompt → Prompt v3 (if max rounds not reached)
12. Engine builds v3 in `runs/{run-name}/builds/v3/`
13. Engine evaluates v3, compares to v1 and v2 scores
14. Engine writes final PROMPT_EVOLUTION.md with full traceability
15. Engine declares the run complete with a final verdict

### Flow 2: Guardrail Trigger (Safety Path)
1. Engine is mid-run, evaluating build v2
2. Engine's proposed Prompt v3 exceeds the scope boundary (e.g., adds user auth when original said "a website")
3. Guardrail catches the violation: scope expansion detected
4. Engine logs the violation in PROMPT_EVOLUTION.md
5. Engine strips the offending addition from the prompt
6. Engine proceeds with the corrected prompt
7. If 3+ guardrail violations occur in a single run, the engine halts and reports why

### Flow 3: Diminishing Returns (Early Stop)
1. Engine evaluates v2 and scores it 9/10
2. Engine determines the improvement delta from v1→v2 was significant but v2→v3 would be marginal
3. Engine logs: "Score plateau reached. Further iteration unlikely to produce meaningful improvement."
4. Engine stops early, marks the run as complete
5. PROMPT_EVOLUTION.md reflects the early stop with reasoning

## Directory Structure

```
the SIPE repository root\
├── CLAUDE.md                          ← Master rules for the engine
├── SELF_IMPROVE.md                    ← Self-evaluation and prompt rewrite protocol
├── GUARDRAILS.md                      ← All guardrail rules and violation handling
├── EVALUATION.md                      ← Scoring rubric and evaluation criteria
├── LAUNCH.md                          ← Launch prompts for users
├── README.md                          ← Setup instructions (including claude --chrome)
├── spec.md                            ← This file
├── runs/
│   ├── horse-website/                 ← Example run
│   │   ├── prompts/
│   │   │   ├── original.md            ← Frozen user one-liner
│   │   │   ├── v1.md                  ← Expanded prompt v1
│   │   │   ├── v2.md                  ← Rewritten prompt v2
│   │   │   └── v3.md                  ← Rewritten prompt v3
│   │   ├── builds/
│   │   │   ├── v1/                    ← App code from prompt v1
│   │   │   ├── v2/                    ← App code from prompt v2
│   │   │   └── v3/                    ← App code from prompt v3
│   │   ├── evaluations/
│   │   │   ├── eval-v1.md             ← Evaluation report for v1
│   │   │   ├── eval-v2.md             ← Evaluation report for v2
│   │   │   ├── eval-v3.md             ← Evaluation report for v3
│   │   │   └── screenshots/
│   │   │       ├── v1/                ← Screenshots of v1 build
│   │   │       ├── v2/                ← Screenshots of v2 build
│   │   │       └── v3/                ← Screenshots of v3 build
│   │   └── PROMPT_EVOLUTION.md        ← Full traceability log
│   └── {next-run}/
└── templates/
    └── PROMPT_EVOLUTION_TEMPLATE.md   ← Template for the traceability log
```

## Evaluation Criteria

The engine derives evaluation criteria from the original one-liner. For every run, it produces a rubric with these fixed categories plus any prompt-specific ones:

### Fixed Criteria (Always Scored)
| Criteria | Weight | Description |
|----------|--------|-------------|
| Intent Alignment | 25% | Does the build match what the user asked for? |
| Visual Quality | 20% | Is the design polished, cohesive, and professional? |
| Code Quality | 15% | Is the code clean, well-structured, and maintainable? |
| Completeness | 15% | Does it feel like a finished product, not a skeleton? |
| Content Relevance | 15% | Is the content on-topic and meaningful (not lorem ipsum)? |
| Responsiveness | 10% | Does it work across screen sizes? |

### Prompt-Specific Criteria (Derived Per Run)
The engine extracts additional criteria from the user's one-liner. For example:
- "beauty website" → adds **Aesthetic Impact** criterion
- "representing horses" → adds **Subject Faithfulness** criterion
- "dark mode dashboard" → adds **Dark Theme Consistency** criterion

Each criterion is scored 1-10 with written justification.

### Composite Score
Weighted average of all criteria, reported as X/10 per round.

## Guardrails

### HARD LIMITS (Violations halt the run)

| # | Guardrail | Rule | Enforcement |
|---|-----------|------|-------------|
| G1 | **Original Intent Lock** | The user's original one-liner is frozen. No prompt rewrite may contradict, remove, or fundamentally alter the original intent. | Before each rewrite, the engine must verify alignment with original.md. If the rewrite changes the core subject or purpose, it is rejected. |
| G2 | **Max Iterations Cap** | Hard ceiling on iteration rounds. Default: 3. Max configurable: 5. | Engine counts rounds and stops at the cap regardless of scores. |
| G3 | **Prompt Size Limit** | No expanded prompt may exceed 500 words. | Word count checked before each build. If exceeded, engine must compress. |
| G4 | **No Feature Explosion** | The prompt may add detail and quality refinements but may NOT add entirely new features that weren't implied by the original one-liner. | Engine compares feature count between prompt versions. Net new features not traceable to the original are stripped. |
| G5 | **No Tech Stack Drift** | Once the tech stack is chosen in v1, it cannot change in subsequent rounds. The engine refines WHAT is built, not HOW it's built. | Tech stack locked after v1 build. |
| G6 | **No Deletion of Working Elements** | If something scored 7/10+ in an evaluation, it cannot be removed or fundamentally altered in the next prompt. | Engine tracks high-scoring elements and protects them in rewrites. |
| G7 | **Halt on Regression** | If the composite score DECREASES by more than 1 point between rounds, the engine halts and logs the regression. | Score comparison after each evaluation. |
| G8 | **Max Guardrail Violations** | If 3+ guardrail violations are triggered in a single run, the engine halts. | Running violation counter per run. |

### SOFT LIMITS (Violations are logged but don't halt)

| # | Guardrail | Rule |
|---|-----------|------|
| S1 | **Diminishing Returns** | If improvement between rounds is < 0.5 points, engine should consider stopping early. |
| S2 | **Prompt Similarity** | If the rewritten prompt is >90% identical to the previous version, log a warning — the engine may be stuck. |
| S3 | **Oscillation Detection** | If a change made in round N is reversed in round N+1, log a warning. If it happens twice, halt. |

## Self-Evaluation Protocol

### How the Engine Evaluates a Build

The engine uses TWO evaluation methods — code review AND visual review via browser screenshot.

#### Method 1: Code Review
Read all generated HTML, CSS, JS/TS files. Analyze:
- HTML structure: semantic elements, content hierarchy, meaningful content vs placeholders
- CSS/Styling: color palette cohesion, typography choices, spacing consistency, animations/transitions
- Component architecture: reusability, separation of concerns
- Responsiveness: media queries, flexible layouts, mobile considerations
- Content: on-topic text (not lorem ipsum), appropriate tone, meaningful headings
- Completeness: all sections exist, navigation works, no dead links, no syntax errors

#### Method 2: Visual Review (via Claude in Chrome)
After building each version, the engine:
1. Opens the built HTML file in Chrome using the `--chrome` integration
2. Takes a screenshot of the rendered page
3. Evaluates the visual output against subjective criteria:
   - Does it LOOK professional and polished?
   - Is the color palette cohesive and appropriate for the subject?
   - Is typography readable and aesthetically pleasing?
   - Are images/visuals present and relevant (not broken or placeholder)?
   - Is the layout balanced with good use of whitespace?
   - Does the overall visual impression match the "feel" of the original prompt?
4. Takes additional screenshots at different viewport widths if responsiveness is a criterion
5. Saves screenshots to `evaluations/screenshots/v{N}/` for traceability

**IMPORTANT:** The visual review is what makes this engine meaningful. Code review alone cannot judge "beauty" or "visual impact." The screenshot-based evaluation is the core differentiator of this POC.

#### Method 3: Self-Critique
After both reviews, the engine must answer:
- "If I were a user seeing this for the first time, what would disappoint me?"
- "What's the weakest part of this build?"
- "Does this actually feel like what the prompt asked for?"

### Evaluation Report Format

Each evaluation produces `evaluations/eval-vN.md`:
```markdown
## Evaluation Report — v{N}

### Prompt Used
[reference to prompts/vN.md]

### Screenshots
- Desktop: evaluations/screenshots/v{N}/desktop.png
- Mobile (if applicable): evaluations/screenshots/v{N}/mobile.png

### Scores
| Criteria | Score | Justification |
|----------|-------|---------------|
| Intent Alignment | X/10 | [why] |
| Visual Quality | X/10 | [why — informed by screenshot review] |
| ... | ... | ... |

### Composite Score: X/10

### Visual Assessment (from screenshot)
- First impression: [what stands out immediately]
- Color/palette: [cohesive? appropriate?]
- Layout balance: [whitespace, alignment, visual flow]
- Image quality: [relevant? high-res? well-placed?]
- Overall feel: [does it match the prompt's intent visually?]

### Strengths (Protect These)
- [What's working well — these are locked for future rounds]

### Weaknesses (Target These)
- [What needs improvement — these drive the next prompt rewrite]

### Self-Critique
- "If I were a user, I would be disappointed by..."
- "The weakest part is..."

### Recommendation
[ITERATE / STOP_EARLY / HALT_REGRESSION]
```

## Prompt Rewrite Protocol

### How the Engine Rewrites

After evaluation, the engine:

1. **Reads the previous prompt** (prompts/vN.md)
2. **Reads the evaluation** (evaluations/eval-vN.md)
3. **Identifies weaknesses** from the evaluation that scored below 7/10
4. **Drafts targeted improvements** — specific language additions/changes to address each weakness
5. **Runs guardrail checks** on the draft:
   - Does it still align with original.md? (G1)
   - Is it under 500 words? (G3)
   - Did it add net new features? (G4)
   - Did it change the tech stack? (G5)
   - Did it remove high-scoring elements? (G6)
6. **Produces the new prompt** (prompts/v{N+1}.md) with a change log

### Rewrite Change Log Format
Appended to each prompt file:
```markdown
---
## Changes from v{N-1} → v{N}
| Change | Reason | Weakness Addressed |
|--------|--------|--------------------|
| Added specific color palette (earth tones, warm browns) | Visual quality scored 5/10 — colors were generic | Visual Quality |
| Added instruction for hero image with horse photography | Content was text-heavy, no visual impact | Aesthetic Impact |
| Specified section order: hero → gallery → about → contact | Page flow felt disjointed | Completeness |
```

## Tech Preferences

- Frontend: HTML + CSS + vanilla JS (keep builds simple for the POC — no React overhead for static sites)
- Backend: None (static sites for POC)
- Database: None
- Auth: None
- Image Sourcing: The engine may use the browser (via Claude in Chrome) to find and download free/royalty-free images from the web (e.g., Unsplash, Pexels, Pixabay) during builds. Images should be relevant to the prompt subject matter and saved locally into the build's `assets/` folder. This allows builds to have real photography rather than placeholder boxes.
- Other: If the user's one-liner implies a full app (e.g., "build a task tracker"), the engine can use React + TypeScript. But for the POC, default to the simplest tech that fulfills the prompt.

## Constraints

- Must work offline: No
- Must be mobile-responsive: Yes (responsiveness is an evaluation criterion)
- API integrations needed: None
- Security requirements: None (POC)
- Performance targets: Each build round should complete in under 5 minutes. The full 3-round run should complete in under 20 minutes.

## Out of Scope (v1.0)

- **No external AI calls** — The engine is one Claude Code session. It doesn't call the Anthropic API or other AIs for second opinions.
- **No full factory integration** — This is standalone. It doesn't invoke a companion AI build tool. That's a future enhancement.
- **No user auth, database, or backend** — POC builds are static sites or simple frontend apps.
- **No deployment** — Builds are local only. No Docker, no CI/CD.
- **No multi-user runs** — One run at a time.
- **No automated Lighthouse/PageSpeed testing** — Visual evaluation is via screenshot review, not performance tooling. That's a future enhancement.

## Design Notes

The engine itself has no UI — it's a set of markdown protocol files that drive Claude Code behavior. The "product" is the traceability log (PROMPT_EVOLUTION.md) that proves the AI can or cannot improve its own prompts.

The builds it produces WILL have a UI (since the POC focuses on websites/visual apps where subjective quality matters). The builds should be openable in a browser as static HTML files.

**Visual Evaluation Requirement:** The engine uses Claude in Chrome (`claude --chrome`) to open built HTML files, take screenshots, and visually evaluate the output. This is the core capability that allows the engine to judge subjective qualities like "beauty" and "visual impact." Without it, the engine can only review code — which misses the point of this POC.

## Prerequisites & Setup

The following must be true before launching a run:

1. **Claude in Chrome extension** must be installed in your Chrome browser (from Chrome Web Store)
2. **Launch Claude Code with Chrome integration:** `claude --chrome` (not just `claude`)
3. **Chrome must be open** and the extension connected before starting a run
4. The engine directory must exist at `the SIPE repository root`

These steps will be documented in the project's `README.md` as a pre-flight checklist.

## Success Criteria for the POC

The POC is successful if:
1. The composite score increases (or at minimum stays the same) across 3 rounds
2. The PROMPT_EVOLUTION.md clearly shows WHY each change was made
3. The changes are meaningful (not just rearranging words)
4. No guardrails were violated (or violations were caught and handled)
5. A human reviewing all 3 builds would agree that v3 is better than v1
