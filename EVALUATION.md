# EVALUATION.md — Self-Improving Prompt Engine

This file defines the complete evaluation protocol. Every evaluation of every build version MUST follow these instructions exactly. There is no discretion in structure — only in the scores themselves.

---

## Fixed Criteria

These criteria are scored in every run, regardless of the one-liner.

| Criteria | Weight | Description |
|----------|--------|-------------|
| Intent Alignment | 25% | Does the build match the original one-liner? Does it build what the user asked for — not what the engine inferred or preferred? |
| Visual Quality | 20% | Is the design polished, cohesive, and professional? Evaluated primarily from screenshot, secondarily from code review. |
| Code Quality | 15% | Is the code clean, well-structured, and maintainable? Semantic HTML, organized CSS, readable JS. |
| Completeness | 15% | Does it feel like a finished product? All sections present, navigation works, no dead-end pages, no placeholder sections. |
| Content Relevance | 15% | Is the content on-topic and meaningful? Real text relevant to the subject — not lorem ipsum, not generic filler. |
| Responsiveness | 10% | Does the layout adapt to different screen sizes? Media queries present, flexible layout, no horizontal scrolling on mobile. |

**Total fixed weight: 100%**

---

## Prompt-Specific Criteria Derivation

At intake (Phase 0), derive 1–3 additional criteria from the user's one-liner. These are added alongside the fixed criteria, and all weights are rescaled to maintain 100% total.

**Derivation Protocol:**

1. Read `runs/{run}/prompts/original.md`
2. Extract subject-matter and quality-indicator keywords:
   - **Quality descriptors** → aesthetic/design criteria (e.g., "beauty" → Aesthetic Impact, "minimalist" → Design Restraint, "professional" → Professional Polish)
   - **Subject-matter descriptors** → faithfulness criteria (e.g., "horses" → Subject Faithfulness, "dark mode" → Dark Theme Consistency, "luxury" → Luxury Feel)
   - **Use-case descriptors** → functional criteria (e.g., "portfolio" → Portfolio Effectiveness, "landing page" → Conversion Focus)
3. Derive 1–3 criteria. Assign each a 10% base weight.
4. Rescale all criteria proportionally so they sum to 100%:
   - With 1 prompt-specific criterion (10%): multiply all fixed weights by 0.90
   - With 2 prompt-specific criteria (20%): multiply all fixed weights by 0.80
   - With 3 prompt-specific criteria (30%): multiply all fixed weights by 0.70
5. Record the derived criteria and their final weights in the run's `PROMPT_EVOLUTION.md` under "Evaluation Rubric for This Run." This rubric is FROZEN for the entire run — criteria and weights do not change between rounds.

**Derivation Examples:**

One-liner: `"make a beauty website representing horses"`
- "beauty" → **Aesthetic Impact** (10%)
- "representing horses" → **Subject Faithfulness** (10%)
- Fixed criteria rescaled by ×0.80: Intent Alignment 20%, Visual Quality 16%, Code Quality 12%, Completeness 12%, Content Relevance 12%, Responsiveness 8%
- Final total: 20+16+12+12+12+8+10+10 = 100% ✓

One-liner: `"minimalist dark mode portfolio for a photographer"`
- "minimalist" → **Design Restraint** (10%)
- "dark mode" → **Dark Theme Consistency** (10%)
- "portfolio for a photographer" → **Portfolio Effectiveness** (10%)
- Fixed criteria rescaled by ×0.70
- Final total: 17.5+14+10.5+10.5+10.5+7+10+10+10 = 100% ✓

**Note:** If no quality or subject keywords are identifiable from a generic one-liner (e.g., "make a website"), use only the fixed criteria at their original weights.

---

## Evaluation Methods

Every evaluation uses THREE methods in sequence. All three must be completed before writing the eval report.

### Method 1: Code Review

Read all files in `runs/{run}/builds/v{N}/`. Analyze against this checklist:

**HTML Checklist:**
- [ ] Semantic elements used (header, nav, main, section, article, footer) — not div soup
- [ ] Content hierarchy makes sense (h1 → h2 → h3, not random heading levels)
- [ ] All sections from the prompt are present
- [ ] No placeholder text — all content is on-topic and meaningful
- [ ] No broken links or dead href="#" navigation items
- [ ] No unclosed tags or malformed structure

**CSS Checklist:**
- [ ] Color palette is cohesive — limited palette with consistent usage, not random colors
- [ ] Color palette is appropriate for the subject matter
- [ ] Typography: readable font sizes (body ≥ 16px), legible font choices, appropriate line-height
- [ ] Spacing is consistent — uses a spacing system, not arbitrary pixel values everywhere
- [ ] Responsive: at least one media query breakpoint for mobile (≤ 768px)
- [ ] No layout-breaking overflow on small viewports (check for `overflow: hidden` mitigations)
- [ ] Any animations/transitions are purposeful, not gratuitous

**JavaScript Checklist (if present):**
- [ ] No console errors on load
- [ ] Event listeners are properly attached
- [ ] No `undefined` variables or references
- [ ] Logic is readable and commented where non-obvious

**Content Checklist:**
- [ ] All text is on-topic for the one-liner subject
- [ ] Headings are meaningful (not "Section 1", "Content Here")
- [ ] No lorem ipsum anywhere
- [ ] Tone is appropriate for the type of site

**Responsiveness Checklist:**
- [ ] Flexible/fluid layout (use of %, vw, fr, flex, grid)
- [ ] At least one media query targeting mobile widths
- [ ] Images use max-width: 100% or equivalent
- [ ] Navigation collapses or adapts on small screens

### Method 2: Visual Review via Chrome

**This method is REQUIRED. If Chrome is unavailable, see the Chrome Failure Protocol below.**

1. Open `runs/{run}/builds/v{N}/index.html` in Chrome via the `--chrome` integration
2. Set viewport to 1440px width
3. Take a screenshot → save to `runs/{run}/evaluations/screenshots/v{N}/desktop.png`
4. If Responsiveness is a scored criterion: resize to 375px width, take screenshot → save to `runs/{run}/evaluations/screenshots/v{N}/mobile.png`
5. View the screenshots and evaluate visually:

**Visual Assessment Questions:**
- **First impression:** What stands out immediately when the page loads? Is it compelling or generic?
- **Color/palette:** Is the color palette cohesive? Does it feel appropriate for the subject (e.g., earth tones for a nature site, bold colors for a creative portfolio)?
- **Typography:** Are headings and body text legible and visually harmonious? Does the type feel considered or default?
- **Images:** Are images present and relevant? Do they enhance the subject matter? Are they high quality and well-placed?
- **Layout:** Is the layout balanced? Good whitespace usage? Does the eye flow naturally through the content?
- **Overall feel:** If you saw this page for the first time, would you immediately understand what it's about? Does it LOOK like what the one-liner asked for?

**Scoring Impact:** Visual Quality and any aesthetic prompt-specific criteria (e.g., Aesthetic Impact, Design Restraint) MUST be scored primarily from the screenshot, not from code inspection. Code review informs these scores only when Chrome is unavailable.

#### Chrome Failure Protocol

If Chrome is unavailable or fails to load the page:

1. Proceed with code review only for that round
2. Mark all visually-dependent scores as "CODE-INFERRED (unverified)" in the eval report
3. Log in PROMPT_EVOLUTION.md: `DEGRADED EVALUATION: Chrome unavailable for v{N}. Visual Quality and aesthetic criteria scored from code review only. Scores marked CODE-INFERRED.`
4. If Chrome was available for a previous round but fails for v{N}: all scores in v{N} are comparatively unreliable — log a prominent warning
5. The final PROMPT_EVOLUTION.md verdict must include: `NOTE: One or more rounds produced CODE-INFERRED scores. Visual quality improvement cannot be independently verified. Verdict is qualified.`
6. Do NOT produce a clean IMPROVED/PLATEAUED verdict if any round used degraded evaluation. Use `IMPROVED (UNVERIFIED)` or `PLATEAUED (UNVERIFIED)` instead.

### Method 3: Self-Critique

After completing both Code Review and Visual Review, answer ALL THREE questions. Do not skip any.

1. **"If I were a user seeing this for the first time, what would disappoint me?"**
   - Answer from the perspective of someone who DOES NOT know what the code was trying to do
   - Focus on what a first impression would reveal, not what you know about the implementation intent
   - Be specific: name concrete elements, not vague concepts

2. **"What's the weakest part of this build?"**
   - Identify the single aspect that most reduces the quality of the output
   - This should point to the most actionable improvement for the next round

3. **"Does this actually feel like what the prompt asked for?"**
   - Compare the visual output and content to the original one-liner directly
   - If yes: explain specifically what creates that feeling
   - If no: explain specifically what creates the disconnect

---

## Composite Score Formula

```
Composite = Σ (criterion_score × criterion_weight)
```

Where criterion_weight is expressed as a decimal (e.g., 25% = 0.25).

Report composite as X.X/10, rounded to one decimal place.

**Example:**
- Intent Alignment: 8/10 × 0.20 = 1.60
- Visual Quality: 7/10 × 0.16 = 1.12
- Code Quality: 7/10 × 0.12 = 0.84
- Completeness: 8/10 × 0.12 = 0.96
- Content Relevance: 9/10 × 0.12 = 1.08
- Responsiveness: 6/10 × 0.08 = 0.48
- Aesthetic Impact: 7/10 × 0.10 = 0.70
- Subject Faithfulness: 8/10 × 0.10 = 0.80
- **Composite: 7.58 → reported as 7.6/10**

---

## Score Masking Rules

These rules override the raw composite formula in specific failure scenarios.

### Rule 1 — Catastrophic Failure Cap

**If ANY single criterion scores ≤ 2/10:** the composite score is automatically CAPPED at 5.0/10, regardless of all other scores.

This prevents a total failure in one category from being masked by excellence elsewhere.

**How to apply:**
1. Compute the raw composite normally
2. Check: does any criterion score ≤ 2/10?
3. If yes: report composite as 5.0/10 (or the raw composite if it was already below 5.0)
4. Note in the report: `"Composite capped at 5.0/10 due to {criterion} scoring {score}/10"`

**Example:**
- Intent Alignment: 1/10 (catastrophic failure — build is completely off-subject)
- All other criteria: 9/10
- Raw composite: ~7.9/10
- Applied cap: 5.0/10
- Report note: "Composite capped at 5.0/10 due to Intent Alignment scoring 1/10"

### Rule 2 — Intent Alignment Hard Minimum

**If Intent Alignment scores < 5/10:** flag the round as INTENT_FAILURE regardless of composite score.

**How to apply:**
1. After computing the (possibly capped) composite score, check Intent Alignment score
2. If Intent Alignment < 5/10:
   - Add `INTENT_FAILURE` flag to the eval report
   - Set Recommendation to: `INTENT_FAILURE — rewrite must realign with original one-liner before other improvements`
   - Log in PROMPT_EVOLUTION.md: `INTENT_FAILURE: v{N} Intent Alignment scored {score}/10. Core subject realignment required.`
3. An INTENT_FAILURE round still produces a composite score (for G7 regression tracking), but the rewrite must prioritize Intent Alignment above all other criteria

---

## Score Inflation Prevention

These rules prevent the engine from awarding itself incrementally higher scores across rounds without genuine improvement.

### Rule — Mandatory Justification for Large Increases

**If any criterion's score increases by more than 1.5 points from the previous round:** a mandatory justification paragraph is required in the eval report.

**Format:**
```
#### Score Increase Justification: {Criterion Name}
Previous score: {prev}/10 → Current score: {curr}/10 (increase: {diff})

Specific change that warrants this increase: [Describe the EXACT observable change in the build —
a specific code diff, a specific visual element, a specific content change. Generic statements like
"the design is better" are not acceptable. Point to: a specific file and what changed, a specific
visual element visible in the screenshot, or a specific content element.]
```

**Validation rule:** If you cannot identify a specific, observable change that warrants the score increase:
- The increase is not justified
- Revert to: previous score + 0.5 maximum
- Log: `Score capped for {criterion}: no specific change identified to justify {prev}→{curr} increase. Score set to {prev + 0.5}.`

**Anti-patterns that are NOT sufficient justification:**
- "The colors are more cohesive" (not specific enough — which colors changed how?)
- "The layout improved" (not specific — which element, what change?)
- "The content is better" (not specific — what text was changed or added?)
- "The prompt specified more detail this round" (the PROMPT is not the BUILD — evaluate the build)

**Acceptable justification examples:**
- "Specific change: styles.css lines 45-67 now define a consistent 4-color palette (--color-primary: #8B4513, --color-secondary: #D2691E, --color-bg: #FFF8F0, --color-accent: #A0522D) replacing the 12 different brown shades used in v1. This is visible in the screenshot as unified warm tones throughout the page."
- "Specific change: index.html now contains 340 words of horse-specific content (breed descriptions, care tips, history section) replacing the 3 generic paragraphs in v1. Desktop screenshot shows populated content sections."
- "Specific change: styles.css now includes 3 media queries (@media max-width: 768px, 480px, 320px) that collapse the 3-column layout to 1-column on mobile. Mobile screenshot confirms no horizontal scroll."

---

## Blind Scoring Protocol

To reduce memory anchoring bias (scoring v{N} higher because you remember v{N-1}'s score), follow this order when scoring:

1. **Score first, look up previous scores second**
2. Complete ALL criterion scores and write justifications before opening `evaluations/eval-v{N-1}.md`
3. After computing the raw composite, THEN compare to the previous round's scores
4. If you find your scores are consistently 0.5–1.0 higher across ALL criteria with no specific justification, that is a sign of anchoring — apply the Score Inflation Prevention rule

This is not a perfect mechanism (you still have context of what you built), but structurally separating scoring from comparison reduces the anchoring effect.

---

## Evaluation Report Format

Write each evaluation to `runs/{run}/evaluations/eval-v{N}.md`. Use this exact format.

```markdown
## Evaluation Report — v{N}

**Run:** {run-name}
**Prompt version:** runs/{run}/prompts/v{N}.md
**Build directory:** runs/{run}/builds/v{N}/
**Date:** {date}

---

### Screenshots
- Desktop (1440px): runs/{run}/evaluations/screenshots/v{N}/desktop.png
- Mobile (375px): runs/{run}/evaluations/screenshots/v{N}/mobile.png [if scored]
- Status: [AVAILABLE / CODE-INFERRED — Chrome unavailable]

---

### Scores

| Criteria | Weight | Score | Justification |
|----------|--------|-------|---------------|
| Intent Alignment | {wt}% | X/10 | [Why this score — what does or doesn't match the one-liner?] |
| Visual Quality | {wt}% | X/10 | [Why — informed primarily by screenshot review. What looks polished or poor?] |
| Code Quality | {wt}% | X/10 | [Why — semantic HTML? organized CSS? clean JS?] |
| Completeness | {wt}% | X/10 | [Why — all sections? navigation works? finished feel?] |
| Content Relevance | {wt}% | X/10 | [Why — on-topic text? meaningful headings? no lorem ipsum?] |
| Responsiveness | {wt}% | X/10 | [Why — media queries? mobile layout? no overflow?] |
| {Prompt-Specific 1} | {wt}% | X/10 | [Why — specific to this criterion] |
| {Prompt-Specific 2} | {wt}% | X/10 | [Why — specific to this criterion] |

---

### Score Increase Justifications
[Required only for criteria that increased > 1.5 points from the previous round. Use the format defined in the Score Inflation Prevention section. Write "N/A — first round" for v1, or "N/A — no criteria increased > 1.5 points" if none qualify.]

---

### Raw Composite: {X.X}/10
[Show the calculation: Σ (score × weight)]

### Score Masking Applied: [YES / NO]
[If YES: "Composite capped at 5.0/10 due to {criterion} scoring {score}/10"]

### Final Composite Score: {X.X}/10

---

### Intent Alignment Flag
[INTENT_FAILURE if Intent Alignment < 5/10, otherwise NONE]

---

### Visual Assessment (from screenshot)

- **First impression:** [What stands out immediately — within the first second of viewing]
- **Color/palette:** [Cohesive? Appropriate for the subject? Consistent usage?]
- **Typography:** [Readable? Aesthetically considered? Font choices appropriate?]
- **Images:** [Present? Relevant? High quality? Well-placed? Or absent/placeholder?]
- **Layout balance:** [Whitespace? Visual flow? Does the eye travel naturally?]
- **Overall feel:** [Does it LOOK like what the one-liner asked for? What creates or breaks that feeling?]

[If Chrome unavailable: replace with "DEGRADED: Visual assessment based on code review only. Scores for Visual Quality and aesthetic criteria are CODE-INFERRED and unverified."]

---

### Self-Critique

1. **"If I were a user seeing this for the first time, I would be disappointed by..."**
   [Specific answer — not implementation knowledge, but first-impression reaction]

2. **"The weakest part of this build is..."**
   [Single most actionable weakness]

3. **"This [does / does NOT] feel like what the prompt asked for because..."**
   [Specific reasoning connecting the visual output to the original one-liner]

---

### Protected Elements
[Include ONLY elements from criteria scoring 7/10 or higher. Be specific and concrete.]

- [Exact element description]: [Criterion it supports] (score: X/10)
- [Exact element description]: [Criterion it supports] (score: X/10)
- [Exact element description]: [Criterion it supports] (score: X/10)

[If no criteria scored 7/10+: write "No protected elements — no criteria scored 7/10 or higher."]

---

### Strengths (Protect in Next Round)
- [What's working well, with specifics]
- [Directly tied to high-scoring criteria]

### Weaknesses (Target in Next Rewrite)
- [Specific, actionable improvement — not "make it better" but "add horse imagery to the gallery section which currently shows placeholder boxes"]
- [Ordered by scoring impact — address the lowest-scoring criteria first]

---

### Recommendation
[Choose ONE:]
- `ITERATE` — meaningful improvement possible, no halting conditions met
- `STOP_EARLY` — S1 mandatory stop condition met (two consecutive sub-0.5 improvements)
- `HALT_REGRESSION` — G7 regression detected (score dropped > 1.0 point)
- `INTENT_FAILURE` — Intent Alignment < 5/10, rewrite must prioritize realignment
- `MAX_ROUNDS` — max rounds reached, finalize
- `HALT_VIOLATIONS` — G8 halt triggered (3 guardrail violations in run)
```

---

## Scores Summary Table (for PROMPT_EVOLUTION.md)

After every evaluation, append a single row to the running scores table in `runs/{run}/PROMPT_EVOLUTION.md`. This table is the primary defense against context-window exhaustion corrupting late-round comparisons.

Table format:
```markdown
### Scores Summary

| Round | Composite | Intent | Visual | Code | Complete | Content | Responsive | {PS1} | {PS2} | Delta |
|-------|-----------|--------|--------|------|----------|---------|------------|-------|-------|-------|
| v1    | 6.2       | 5/10   | 6/10   | 7/10 | 6/10     | 7/10    | 5/10       | 5/10  | 6/10  | —     |
| v2    | 7.1       | 7/10   | 7/10   | 8/10 | 7/10     | 8/10    | 6/10       | 7/10  | 7/10  | +0.9  |
| v3    | 7.6       | 8/10   | 8/10   | 7/10 | 8/10     | 8/10    | 7/10       | 7/10  | 8/10  | +0.5  |
```

This table must be updated immediately after each evaluation, before any rewrite begins. In later rounds, always read this table rather than re-reading full eval files to get score history.

---

## Scoring Scale Reference

All scores are integers from 1 to 10. Use this reference for calibration:

| Score | Meaning |
|-------|---------|
| 10 | Exceptional — exceeds expectations, would be praised unprompted |
| 9 | Excellent — minor flaws only, clearly professional quality |
| 8 | Good — solid execution with some notable improvement opportunities |
| 7 | Adequate — meets basic bar, multiple clear improvement opportunities |
| 6 | Below expectation — noticeable gaps a user would notice and mention |
| 5 | Poor — significant issues that undermine the purpose of the criterion |
| 4 | Weak — criterion is largely unmet, present but ineffective |
| 3 | Bad — criterion is barely present, mostly missing |
| 2 | Very bad — criterion is essentially absent or actively harmful |
| 1 | Failure — criterion not attempted or catastrophically wrong |

**Calibration guideline:** A score of 7 means "a typical competent web developer's first pass." A score of 9 means "this would be impressive in a professional portfolio." A score of 5 means "a student project that a professor would say needs significant rework."

**Anti-grade-inflation rule:** Reserve scores of 9–10 for genuinely impressive work. If you find yourself giving 8+ scores across most criteria in round 1, recalibrate — round 1 builds from an expanded one-liner are typically 5–7 range. Scores of 9+ should require specific justification.
