# SELF_IMPROVE.md — Cycle Protocol

This file defines the detailed how-to for each phase of the build-evaluate-rewrite cycle. CLAUDE.md calls into this file at each phase. Read this file in full at session start (per CLAUDE.md § Protocol Loading Order).

---

## § Intake

**Purpose:** Freeze the user's intent before any expansion occurs.

### Slugification Rules

To derive a run name from a one-liner:
1. Convert the entire string to lowercase.
2. Replace every character that is NOT a letter or digit with a hyphen.
3. Collapse consecutive hyphens into a single hyphen.
4. Strip any leading or trailing hyphens.
5. If the result exceeds 30 characters, truncate at the last hyphen before the 30th character.

Examples:
- `"make a beauty website representing horses"` → `make-a-beauty-website-repres`
- `"A Dark-Mode Task Tracker!"` → `a-dark-mode-task-tracker`
- `"build me something with real-time updates"` → `build-me-something-with-real`

### Collision Handling

After deriving the run name:
1. Check if `runs/{run-name}/` exists.
2. If it does, try `runs/{run-name}-2/`. If that exists, try `runs/{run-name}-3/`, and so on.
3. Use the first name that does not already exist.
4. Log the chosen run name in your status output: `Run name: {run-name}`

### original.md Format

Write `runs/{run-name}/prompts/original.md` using this exact format. Do NOT deviate from the structure:

```markdown
# Original One-Liner (FROZEN — NEVER MODIFY)

## User Intent
{exact one-liner, copied verbatim from the user's launch prompt}

## Intent Keywords
Keywords extracted from the one-liner. These are used for G1 enforcement in every rewrite.
Every rewrite must contain all of these keywords (or direct synonyms) to pass G1.

- {keyword 1}
- {keyword 2}
- {keyword 3}
- {keyword 4 (if applicable)}
- {keyword 5 (if applicable)}

Extraction rules:
- Focus on nouns (subject matter) and adjectives (quality descriptors) first
- Include verbs only if they define the core purpose (e.g., "track," "represent")
- Exclude articles, prepositions, and filler words (a, an, the, of, for, make, build)
- 3 keywords minimum; 5 maximum
- If the one-liner is too vague to extract 3 meaningful keywords, log a warning:
  "LOW KEYWORD COUNT WARNING: One-liner may be too ambiguous for reliable G1 enforcement."

## Run Metadata
- Run name: {run-name}
- Max rounds: {N}
- Date initialized: {YYYY-MM-DD}
- Tech stack: {HTML+CSS+JS | React+TypeScript} (determined at intake, locked for run)
```

---

## § Expand (Round 1 Only)

**Purpose:** Transform the frozen one-liner into a structured, buildable prompt (v1.md).

### Step 1: Read original.md

Read `runs/{run-name}/prompts/original.md`. Note the intent keywords — they must be honored throughout expansion.

### Step 2: Expand into Structured Prompt

Write `runs/{run-name}/prompts/v1.md` using this structure:

```markdown
# Prompt v1

## Goal / Purpose
{1–2 sentences: what is being built and for what purpose. Must directly reflect the one-liner.}

## Visual Style Requirements
{Specify: color palette (named colors or descriptors), typography style (serif/sans/display),
spacing density (airy/compact), overall mood (warm/cool/dramatic/minimal), visual register
(luxury/playful/editorial/technical). Be specific — vague style requirements produce generic builds.}

## Content Requirements
{Specify: what text content appears (headings, body copy, captions), tone (formal/casual/poetic),
subject matter for any text (must be on-topic, no lorem ipsum), image subject matter if applicable.}

## Technical Requirements
- Responsive layout: works at both 1440px desktop and 375px mobile widths
- Semantic HTML: use appropriate elements (header, nav, main, section, article, footer)
- Accessibility basics: images have alt text, interactive elements are keyboard-accessible
- No broken links or placeholder elements
- {any other technical requirements implied by the one-liner}

## Section Structure
{List each page section in order:}
1. {Section 1} — {brief description of content and purpose}
2. {Section 2} — {brief description}
3. {Section 3} — {brief description}
{...add as many as the prompt warrants, typically 4–6 for a website}

## Image Sourcing
If this prompt requires images (most visual builds will):
- Source royalty-free images from Unsplash, Pexels, or Pixabay using Chrome
- Subject matter: {describe what images to find, e.g., "professional horse photography, golden hour lighting"}
- Save all images to `builds/v1/assets/`
- Use descriptive filenames (e.g., `hero-horse-galloping.jpg`, not `image1.jpg`)
- If Chrome is unavailable, use CSS gradient placeholders instead — do not leave broken `<img>` tags

## Evaluation Criteria
{Derive 1–3 prompt-specific criteria from the one-liner keywords. These supplement the fixed criteria
defined in EVALUATION.md. Each criterion needs: name, weight, description.}

Prompt-specific criteria derived from this one-liner:
- **{Criterion Name}** (weight: {X}%) — {what this criterion measures and why it matters for this prompt}
- **{Criterion Name 2}** (weight: {X}%) — {description}

Note: Each prompt-specific criterion has a 10% base weight. With up to 3 criteria, the maximum
total prompt-specific weight is 30%. Fixed criteria weights in EVALUATION.md will be rescaled
proportionally (×0.90, ×0.80, or ×0.70) to accommodate prompt-specific criteria.
```

### Step 3: Write features.md

After writing v1.md, extract every feature described in the expanded prompt as a bulleted list. A "feature" is any concrete, buildable element (a section, a functionality, an image, an interaction). Write to `runs/{run-name}/prompts/features.md`:

```markdown
# Frozen Feature List (FROZEN — NEVER MODIFY)

Enumerated from v1 at expand time. G4 uses this list to detect feature explosion in rewrites.
Any feature in a later prompt version with no counterpart in this list is a G4 violation.

## Features
- {feature 1}
- {feature 2}
- {feature 3}
- {feature N...}

## Feature Count: {N}
## Date Frozen: {YYYY-MM-DD}
```

**This file is written exactly once and NEVER modified.**

### Step 4: Post-Expand Guardrail Checks

Before proceeding to Build, run these checks:

**G3 check:** Count the words in v1.md. If > 500 words:
1. Identify boilerplate text (repeated instructions, over-explained sections).
2. Compress boilerplate first — reduce explanatory text, not substance.
3. Do NOT remove content requirements, section descriptions, or criteria.
4. Re-count. If still > 500, compress Visual Style and Technical Requirements sections.
5. Log: `G3 applied: v1 compressed from {N} to {M} words.`

**G4 baseline check:** Count the features in features.md. Log: `G4 baseline: {N} features frozen.`

---

## § Build

**Purpose:** Implement the current prompt version as a complete, working static site.

### Step 1: Read the Current Prompt

Read `runs/{run-name}/prompts/v{N}.md` fully before writing any code.

### Step 2: Create the Build Directory

Create `runs/{run-name}/builds/v{N}/`. Create `runs/{run-name}/builds/v{N}/assets/` if the prompt calls for images.

### Step 3: Source Images (If Required)

If the prompt specifies image sourcing:
1. Use Chrome to navigate to Unsplash.com, Pexels.com, or Pixabay.com.
2. Search for images matching the subject matter specified in the prompt.
3. Select high-quality images (prefer landscape orientation for hero images, square for galleries).
4. Download and save to `runs/{run-name}/builds/v{N}/assets/` with descriptive filenames.
5. Note which images were sourced so they can be referenced correctly in HTML.

If Chrome is unavailable:
- Log: `IMAGE SOURCING SKIPPED: Chrome unavailable. Using CSS gradient placeholders.`
- Use CSS gradients or solid color backgrounds as placeholders — never leave broken `<img src="">` tags.

### Step 4: Write the Code

Write all code files directly. Minimum required files:
- `index.html` — complete HTML document, semantic structure
- `styles.css` — all styling, responsive breakpoints included
- `script.js` — only if interactivity is needed; omit if not

**Code quality standards:**
- HTML: valid, semantic, well-structured. Use appropriate elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`). All images have `alt` attributes. No inline styles except where absolutely necessary.
- CSS: organized by section (variables → reset → base → layout → components → responsive). Define colors and fonts as CSS custom properties (variables). Include at minimum one media query for mobile (≤ 768px).
- JS (if needed): vanilla only unless v1 locked to React. No console errors. No undefined variables. Event listeners cleaned up if applicable.
- No placeholder text (lorem ipsum, "TBD," "Coming soon" in final sections).
- No broken links. Internal links (`href="#section"`) must match actual element IDs.

### Step 5: Verify Build Completeness

Before marking the build done, verify:
- [ ] `index.html` opens in a browser without server (no CORS issues with local assets)
- [ ] All CSS/JS files are referenced correctly with relative paths
- [ ] All images are present in `assets/` and referenced correctly
- [ ] No `<img>` tags with broken or placeholder src values
- [ ] No JavaScript console errors (check by reading the code for obvious errors)
- [ ] Page has content in all major sections (not empty or placeholder)

**Tech stack is locked after v1 builds.** Round 2+ builds must use the same tech stack chosen in v1.

---

## § Evaluate

**Purpose:** Score the current build and produce a structured evaluation report.

Follow the full evaluation pipeline defined in `EVALUATION.md`. This section defines the steps; EVALUATION.md defines the criteria, weights, and scoring rubric.

### Step 1: Code Review

Read all files in `runs/{run-name}/builds/v{N}/`:
- Read `index.html` in full
- Read `styles.css` in full
- Read `script.js` in full (if present)

Analyze against the Code Review checklist in EVALUATION.md. Note specific findings for each criterion.

### Step 2: Visual Review

Open `runs/{run-name}/builds/v{N}/index.html` in Chrome using the `--chrome` integration.

**If Chrome is available:**
1. Take a desktop screenshot at 1440px viewport width. Save to `runs/{run-name}/evaluations/screenshots/v{N}/desktop.png`.
2. If Responsiveness is a scored criterion (it always is): take a mobile screenshot at 375px viewport width. Save to `runs/{run-name}/evaluations/screenshots/v{N}/mobile.png`.
3. Analyze the screenshots visually against the Visual Review checklist in EVALUATION.md.
4. Score Visual Quality and any aesthetic prompt-specific criteria based PRIMARILY on the screenshot, not the CSS code.

**If Chrome is unavailable:**
1. Log immediately: `DEGRADED EVALUATION: Chrome unavailable for round {N}. Visual scores are CODE-INFERRED (unverified).`
2. Score Visual Quality and aesthetic criteria based on code analysis only.
3. Append `(code-inferred)` to every visual score in the eval report, e.g., `7/10 (code-inferred)`.
4. The final run verdict MUST be qualified — see § Finalize for the UNVERIFIABLE verdict handling.

### Step 3: Self-Critique

After both reviews, answer these three questions honestly. Do not rationalize — actively look for failures:

1. "If I were a user seeing this for the first time, what would disappoint me?" — Focus on user-facing issues: missing content, awkward layout, off-brand feel. Not implementation details.
2. "What is the single weakest part of this build?" — Name one specific element, not a category.
3. "Does this actually feel like what the one-liner asked for?" — Compare the visual output to the original one-liner, not the expanded v{N} prompt. Would a user who gave you the one-liner recognize their intent in this output?

### Step 4: Score Each Criterion

Score every criterion (fixed + prompt-specific) from 1 to 10. For every criterion:
- State the score as a single integer (1–10).
- Write a 1–3 sentence justification explaining specifically what in the build drove the score.
- Do NOT write justifications that say "this is good" or "this is well-done" — name the specific elements.

**Score inflation check:** If any criterion's score is more than 1.5 points higher than the same criterion's score in the previous round, write a mandatory justification paragraph:
```
SCORE INCREASE > 1.5 POINTS JUSTIFICATION:
{Criterion} increased from {prev}/10 to {current}/10 (+{delta}).
Specific changes that caused this increase:
- {What changed in the build or prompt that directly improved this criterion}
- {Evidence from the code or screenshot that confirms the improvement}
```

**Score masking rule:** After scoring all criteria, check: does any single criterion score ≤ 2/10?
- If YES: cap the composite score at 5.0 regardless of the weighted average.
- Log: `SCORE MASKING APPLIED: {Criterion} scored {N}/10 (≤ 2/10 threshold). Composite capped at 5.0.`

### Step 5: Compute Composite Score

Composite = Σ (criterion_score × criterion_weight) / Σ (criterion_weights)

Apply the score masking rule if triggered. Report as a single decimal, e.g., `7.4/10`.

### Step 6: Produce Protected Elements List

In the evaluation report, create a formal "Protected Elements" section. List every SPECIFIC element (not categories) that contributed to a criterion scoring 7/10 or higher. Be precise:

```markdown
## Protected Elements

These elements scored 7/10+ in their contributing criterion. G6 enforces this list verbatim
in the next rewrite — if any element in this list is absent from v{N+1}'s prompt, that is
an automatic G6 violation with no subjective re-evaluation.

| Element | Contributing Criterion | Score |
|---------|----------------------|-------|
| {e.g., "Dark navy (#0a0e1a) background with warm amber (#f4a261) accent color palette"} | Visual Quality | {score}/10 |
| {e.g., "Hero section with full-bleed horse photography"} | Content Relevance | {score}/10 |
| {e.g., "CSS grid gallery layout with 3-column desktop, 1-column mobile"} | Responsiveness | {score}/10 |

Format this as a bullet list in the eval report (not a table) for G6 enforcement compatibility:
```
- Dark navy (#0a0e1a) background with warm amber (#f4a261) accent color palette: Visual Quality ({score}/10)
- Hero section with full-bleed horse photography: Content Relevance ({score}/10)
```
```

Be specific enough that the G6 check can make a binary determination: is this element present or absent in the next prompt? Vague entries (e.g., "good color scheme") are not valid Protected Elements.

### Step 7: Write Evaluation Report

Write `runs/{run-name}/evaluations/eval-v{N}.md` using the format defined in EVALUATION.md. The report must include all sections: Prompt Used, Screenshots, Scores table, Composite Score, Visual Assessment, Strengths, Weaknesses, Protected Elements, Self-Critique, Recommendation.

### Step 8: Update PROMPT_EVOLUTION.md

Update the running scores table in `PROMPT_EVOLUTION.md` for round {N}. Replace the `—` placeholders with actual scores. Update the composite column.

---

## § Round Decision

**Purpose:** Determine what happens after evaluation — continue, stop, or halt.

Read the current composite score from `eval-v{N}.md`. Read the previous composite score from `eval-v{N-1}.md` (if N > 1). Read the current violation counter from PROMPT_EVOLUTION.md.

Execute these checks IN ORDER. Stop at the first one that triggers:

### Check 1: G7 — Regression Detection

**Condition:** N > 1 AND (composite[N-1] - composite[N]) > 1.0

**Action:** `HALT_REGRESSION`
- Log in PROMPT_EVOLUTION.md:
  ```
  HALT: G7 REGRESSION DETECTED
  Round {N} composite: {score}/10
  Round {N-1} composite: {prev_score}/10
  Drop: {delta} points (threshold: 1.0)
  The score dropped more than 1 point. Run halted to preserve previous version as best output.
  Best version: v{N-1}
  ```
- Return result: HALT_REGRESSION

### Check 2: G8 — Max Violations

**Condition:** violation counter ≥ 3

**Action:** `HALT_VIOLATIONS`
- Log in PROMPT_EVOLUTION.md:
  ```
  HALT: G8 MAX VIOLATIONS REACHED
  Total violations in this run: {N} (threshold: 3)
  Run halted. Guardrail enforcement was triggered too many times to produce reliable output.
  ```
- Return result: HALT_VIOLATIONS

### Check 3: G2 — Max Rounds

**Condition:** current round == max_rounds

**Action:** `FINALIZE`
- No special logging needed here — § Finalize handles the final write.
- Return result: FINALIZE

### Check 4: S1 — Diminishing Returns (MANDATORY)

**Condition:** N ≥ 3 AND improvement[N-1→N] < 0.5 AND improvement[N-2→N-1] < 0.5

Where improvement[A→B] = composite[B] - composite[A]

**Action:** `STOP_EARLY` — This is MANDATORY, not optional. If two consecutive improvements are both < 0.5 points, the engine MUST stop.
- Log in PROMPT_EVOLUTION.md:
  ```
  STOP EARLY: S1 DIMINISHING RETURNS
  Round {N-1} improvement: +{delta1} points
  Round {N} improvement: +{delta2} points
  Two consecutive improvements below 0.5-point threshold. Further iteration is unlikely to
  produce meaningful improvement. Stopping early at round {N}.
  Best version: v{N}
  ```
- Return result: STOP_EARLY

### Check 5: S3 — Oscillation Detection

**Condition (expanded window):** Compare the current prompt v{N} against ALL previous prompts v1 through v{N-1}.

How to detect oscillation:
1. Identify changes in v{N}'s prompt relative to v{N-1}: what was added or modified?
2. For each change in v{N}, check: does any version before v{N-1} contain the opposite choice?
   - Example: v1 has dark background → v2 switches to light → v3 switches back to dark = oscillation
   - Example: v1 specifies serif font → v2 switches to sans-serif → v3 switches back to serif = oscillation
3. Each detected oscillation = one oscillation warning.

If oscillation warning count in this run reaches 2:
- Log in PROMPT_EVOLUTION.md:
  ```
  HALT: S3 OSCILLATION LIMIT REACHED
  Oscillation count: 2
  The prompt is cycling between choices rather than converging. Continuing would waste rounds.
  Run halted.
  Best version: v{N-1} (last stable version before detected oscillation)
  ```
- Return result: HALT_OSCILLATION

If oscillation warning count is 1 (first occurrence):
- Log the warning in PROMPT_EVOLUTION.md (but do NOT halt)
- Continue to Check 6

### Check 6: S2 — Prompt Similarity Warning

**Condition:** The rewritten prompt v{N} is more than 90% identical to v{N-1}.

How to measure: count the word-level changes (additions, deletions, modifications). If fewer than 10% of words changed, log a warning.

- Log in PROMPT_EVOLUTION.md:
  ```
  WARNING: S2 PROMPT SIMILARITY
  v{N} is highly similar to v{N-1} (< 10% of words changed).
  The engine may be stuck. Review weaknesses more aggressively in the next rewrite.
  ```
- Do NOT halt. Continue to ITERATE.

### Default: ITERATE

If none of the above checks triggered a halt or stop:
- Return result: ITERATE
- Proceed to § Rewrite.

---

## § Rewrite

**Purpose:** Produce an improved prompt v{N+1} by targeting evaluation weaknesses while preserving strengths.

### Step 1: Read Inputs

Read:
- `runs/{run-name}/prompts/original.md` — intent keywords for G1 check
- `runs/{run-name}/prompts/features.md` — frozen feature list for G4 check
- `runs/{run-name}/prompts/v{N}.md` — current prompt (the base for rewriting)
- `runs/{run-name}/evaluations/eval-v{N}.md` — scores, weaknesses, Protected Elements list

**IMPORTANT:** Do NOT re-read eval-v{N-1}.md or earlier eval files during the rewrite step. Rely on the running scores table in PROMPT_EVOLUTION.md if you need historical scores. This prevents anchoring bias from influencing the rewrite.

### Step 2: Identify Rewrite Targets

From eval-v{N}.md, list every criterion scoring below 7/10. These are the rewrite targets. Also read the Weaknesses section and Self-Critique answers.

For each rewrite target, identify WHAT in the prompt produced the weakness:
- Was it vague language? ("nice colors" → specify the exact palette)
- Was it missing specification? ("include images" → specify subject, composition, placement)
- Was it contradictory requirements? (flag as a conflict rather than guessing)

### Step 3: Draft Targeted Improvements

For each rewrite target, draft specific language to add to or modify in the prompt. The improvement must:
- Directly address the named weakness from the evaluation
- Be concrete and specific enough that a different implementation of the same prompt would produce different results
- Not exceed what is necessary to fix the weakness

You may also refine HIGH-SCORING elements (7/10+) with more specificity — but you may NOT remove them (G6).

### Step 4: Guardrail Checks Before Finalizing

Run ALL of these checks on the draft rewrite. Do NOT skip any:

**G1 — Intent Lock:**
1. Read the intent keywords from `runs/{run-name}/prompts/original.md`.
2. Check: does every keyword (or a direct synonym) appear in the draft rewrite?
3. If any keyword is missing:
   - Add it back into the appropriate section of the rewrite.
   - Log: `G1 APPLIED: keyword "{keyword}" was missing from draft. Restored in {section}.`
   - Increment violation counter.
   - Check G8 (if counter ≥ 3, return HALT_VIOLATIONS).

**G3 — Prompt Size:**
1. Count the words in the draft rewrite.
2. If > 500 words:
   - Compress boilerplate text first (repeated instructions, over-explained requirements).
   - Do NOT remove Visual Style, Content, or Section Structure specifications.
   - Log: `G3 APPLIED: draft compressed from {N} to {M} words.`
   - If still > 500 after compression: log violation, increment counter, check G8.

**G4 — No Feature Explosion:**
1. Read the frozen feature list from `runs/{run-name}/prompts/features.md`.
2. Enumerate the features present in the draft rewrite.
3. For each feature in the draft that has NO counterpart in the frozen list:
   - Determine: is this feature clearly implied by the original one-liner, or is it new scope?
   - If new scope: strip the feature from the draft.
   - Log: `G4 APPLIED: feature "{feature}" removed (not in frozen feature list).`
   - Increment violation counter.
   - Check G8.

**G5 — No Tech Stack Drift:**
1. Read the tech stack locked at v1 from `runs/{run-name}/prompts/original.md`.
2. Check: does the draft rewrite specify or imply a different tech stack?
3. If drift detected:
   - Remove the conflicting tech reference.
   - Log: `G5 APPLIED: tech stack drift to {tech} removed. Stack locked as {original stack}.`
   - Increment violation counter.
   - Check G8.

**G6 — Protect High Scores:**
1. Read the Protected Elements table from `runs/{run-name}/evaluations/eval-v{N}.md`.
2. For each element in the Protected Elements table:
   - Check: is this element present (or represented) in the draft rewrite?
   - If ABSENT from the draft:
     - Add it back into the appropriate section of the rewrite.
     - Log: `G6 APPLIED: protected element "{element}" was absent from draft. Restored in {section}.`
     - Increment violation counter.
     - Check G8.

**After all guardrail checks pass (or violations are remediated):** Proceed to write the final prompt.

### Step 5: Write v{N+1}.md

Write `runs/{run-name}/prompts/v{N+1}.md` with the full improved prompt followed by a change log table.

The change log is APPENDED to the end of the file after the full prompt text:

```markdown
---

## Changes from v{N} → v{N+1}

| Change | Reason | Weakness Addressed |
|--------|--------|--------------------|
| {Specific language added or modified} | {Why this weakness existed in the prompt} | {Criterion name from eval} |
| {e.g., "Specified warm amber (#f4a261) and deep navy (#0a0e1a) as the exact color palette"} | {e.g., "Visual Quality 5/10 — CSS used generic variables without distinctive colors"} | {e.g., "Visual Quality"} |
```

Every change must have:
- **Change:** What specific text was added, removed, or modified in the prompt. Concrete, not vague.
- **Reason:** What caused the weakness. Reference the evaluation finding.
- **Weakness Addressed:** The exact criterion name from the eval report.

---

## § Finalize

**Purpose:** Write the final verdict and complete PROMPT_EVOLUTION.md.

### Step 1: Determine Halt Reason

Check why the run ended:
- **Max rounds reached** → Verdict candidates: IMPROVED, PLATEAUED
- **STOP_EARLY** → Verdict candidates: IMPROVED, PLATEAUED
- **HALT_REGRESSION** → Verdict: REGRESSED (or HALTED if best was still below baseline)
- **HALT_VIOLATIONS** → Verdict: HALTED
- **HALT_OSCILLATION** → Verdict: HALTED
- **Chrome failure affected rounds** → Verdict: UNVERIFIABLE (regardless of other signals)

### Step 2: Determine UNVERIFIABLE Flag

Check: were any rounds evaluated without Chrome screenshots?
- If YES for any round: the final verdict MUST include the UNVERIFIABLE qualifier.
- Note which rounds were Chrome-degraded.

### Step 3: Determine Verdict

| Condition | Verdict |
|-----------|---------|
| Final composite ≥ v1 composite + 1.0 | IMPROVED |
| Final composite is within ±0.5 of v1 composite | PLATEAUED |
| Final composite < v1 composite - 0.5 | REGRESSED |
| Run halted by G7/G8/S3 | HALTED |
| Any round missing Chrome screenshots | UNVERIFIABLE |

Note: UNVERIFIABLE can combine with other verdicts, e.g., "IMPROVED (UNVERIFIABLE)".

### Step 4: Write Final Verdict to PROMPT_EVOLUTION.md

Append to `runs/{run-name}/PROMPT_EVOLUTION.md`:

```markdown
---

## Final Verdict

### Score Trajectory

| Round | {Criterion 1} | {Criterion 2} | ... | Composite |
|-------|--------------|--------------|-----|-----------|
| v1    | {score}      | {score}      | ... | {score}   |
| v2    | {score}      | {score}      | ... | {score}   |
| v3    | {score}      | {score}      | ... | {score}   |

### Overall Assessment

{2–3 sentences: did the prompt meaningfully improve across rounds? Was the improvement
driven by genuine changes or marginal score adjustments? Were the rewrites addressing
the right weaknesses?}

### Verdict: {IMPROVED | PLATEAUED | REGRESSED | HALTED | UNVERIFIABLE}

{If UNVERIFIABLE:}
Rounds missing Chrome screenshots: {list round numbers}
Visual scores for these rounds are code-inferred and unverified. The composite trajectory
may not reflect true visual improvement. A human should open and compare
`builds/v{N}/index.html` files directly to verify the final assessment.

### Key Insights

**What worked:**
- {Specific changes that produced measurable score improvements}

**What didn't work:**
- {Rewrites that did not improve scores, or made things worse}

**What a human should take away:**
- {Practical conclusion: was prompt self-improvement meaningful or marginal for this type of one-liner?}
- {Would you recommend running more rounds, or was the plateau reached efficiently?}

### Halt Reason (if applicable)
{Describe why the run ended early, if it did. Reference the specific guardrail or soft limit.}
```

### Step 5: Copy to Output (if output/ directory exists)

Check if `D:\ai-self-improving-prompts\output\` exists. If it does:
- Copy `runs/{run-name}/PROMPT_EVOLUTION.md` to `output/{run-name}-evolution.md`.

If `output/` does not exist, skip this step silently (do not create the directory).

### Step 6: Output Final Run Summary

Print to the user:

```
=== SIPE RUN COMPLETE ===
Run: {run-name}
Rounds completed: {N} of {max_rounds}
Stop reason: {Max rounds | Stop early (S1) | Halt regression (G7) | Halt violations (G8) | Halt oscillation (S3) | Perfect score (≥9.5)}

Score trajectory:
  v1: {composite}/10
  v2: {composite}/10  (+{delta})
  v3: {composite}/10  (+{delta})  [or fewer rounds if stopped early]

Verdict: {IMPROVED | PLATEAUED | REGRESSED | HALTED | UNVERIFIABLE}

Best version: v{N}
Build location: D:\ai-self-improving-prompts\runs\{run-name}\builds\v{N}\index.html
Traceability log: D:\ai-self-improving-prompts\runs\{run-name}\PROMPT_EVOLUTION.md
========================
```
