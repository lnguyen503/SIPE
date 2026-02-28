# GUARDRAILS.md — Self-Improving Prompt Engine

All guardrails in this file are **binding**. They override any other instruction. The engine MUST check them at the specified enforcement points. There is no discretion in enforcement — every guardrail is a deterministic check with a deterministic outcome.

---

## Hard Guardrails (G1–G8)

Violations of hard guardrails are logged and increment the violation counter. If any guardrail requires a HALT, the engine stops immediately and finalizes PROMPT_EVOLUTION.md with the halt reason.

---

### G1 — Original Intent Lock (STRENGTHENED)

**Purpose:** Prevent the engine from gradually reframing the prompt away from the user's original request.

**Enforcement Point:** Before every rewrite (v2, v3, ... vN). Also checked after v1 expansion.

#### Step-by-Step Enforcement

**Step 1 — Keyword Extraction (performed ONCE at intake, during Phase 0):**
1. Read `runs/{run}/prompts/original.md`
2. Extract 3–5 core intent keywords. These are the most semantically load-bearing nouns and verbs in the one-liner:
   - Subject nouns: what the site is ABOUT (e.g., "horses")
   - Type nouns: what kind of artifact (e.g., "website")
   - Quality descriptors that are part of the intent (e.g., "beauty", "minimalist", "dark mode")
   - Purpose verbs if present (e.g., "representing", "showcasing", "selling")
3. Write the keywords as a list to the bottom of `runs/{run}/prompts/original.md` under the heading `## Intent Keywords`:
   ```
   ## Intent Keywords
   - beauty
   - website
   - horses
   - representing
   ```
4. This section of `original.md` is FROZEN after creation. Never modify it.

**Step 2 — Keyword Presence Check (performed before EVERY rewrite):**
1. Read the draft rewritten prompt
2. For each intent keyword, check: is the keyword present in the new prompt text, either verbatim OR as a clear direct synonym?
   - Direct synonym examples: "horses" → "equine", "equestrian", "stallion", "mare" ✓
   - NOT a synonym: "horses" → "animals" ✗ (too generic)
   - NOT a synonym: "horses" → removed entirely ✗
3. If ALL keywords are present or directly represented → G1 PASSES, proceed
4. If ANY keyword is absent with no synonym → G1 VIOLATION, see correction procedure

**Correction Procedure:**
1. Log the violation (see Violation Logging Format below)
2. Identify the missing keyword(s)
3. Add explicit language to the draft prompt that reinstates the missing keyword or its direct synonym
4. Re-read the corrected draft and re-run Step 2
5. If all keywords now pass → proceed with corrected draft
6. If keywords still missing after one correction attempt → HALT (the rewrite has gone too far from original intent)

**What Triggers a Violation:**
- A keyword is absent from the new prompt with no direct synonym present
- The subject of the app has changed (e.g., "horses" rewritten to "nature" or removed entirely)
- The app type has changed (e.g., "website" rewritten as "web app with user accounts")

**Example Violation:**
- Original: `"make a beauty website representing horses"`
- Keywords: `["beauty", "website", "horses", "representing"]`
- Draft rewrite: `"Create an editorial photography experience celebrating equestrian culture with a minimalist aesthetic. Features include a hero section, gallery, and contact page. Use clean typography and earthy tones."`
- Check: "beauty" → absent, no synonym ✗ | "website" → "photography experience" (borderline) | "horses" → "equestrian" ✓ | "representing" → absent but implied ✓
- Ruling: "beauty" is absent and not synonymized — G1 VIOLATION
- Correction: Add "beauty" or "beautiful" back into the prompt text, e.g., "Create a beautiful editorial photography experience..."

---

### G2 — Max Iterations Cap

**Purpose:** Prevent unbounded iteration runs.

**Enforcement Point:** At the start of each round decision (after evaluation, before deciding to continue).

**Rule:**
- Default max rounds: 3
- User-configurable max rounds: up to 5
- The round counter is deterministic and increments after each evaluation
- When round counter reaches max_rounds → finalize immediately, do not rewrite

**What Triggers a Violation:** This guardrail does not produce a violation — it produces a finalization. When max rounds is reached, the engine writes the final PROMPT_EVOLUTION.md and stops. No violation is logged.

**Enforcement Logic:**
```
After evaluation of round N:
  if N >= max_rounds → FINALIZE (do not increment violation counter)
  else → proceed to rewrite check
```

---

### G3 — Prompt Size Limit

**Purpose:** Prevent prompts from growing so large that they over-constrain the build agent.

**Enforcement Point:** After v1 expansion AND after every rewrite, before building.

**Rule:** Word count of the prompt ≤ 500 words.

**What Triggers a Violation:** Word count of the new prompt exceeds 500.

**Correction Procedure:**
1. Log the violation
2. Count actual words and identify excess (e.g., "Prompt is 537 words — 37 over limit")
3. Compress in this order (remove low-value content first):
   - **First:** Redundant adjectives and adverbs (e.g., "very clean, highly polished, extremely professional" → "polished, professional")
   - **Second:** Repeated instructions that appear more than once (e.g., "mobile-responsive" mentioned in 3 sections — keep once)
   - **Third:** Overly specific details that are implied by higher-level instructions (e.g., if "professional typography" is stated, don't also specify "use a sans-serif body font with a complementary serif heading font" — that's implementation detail)
   - **Last resort only:** Shorten or merge feature descriptions — but NEVER remove a feature that exists in `features.md`
4. Recount words. If still over 500, continue compressing from the same priority order.
5. Never compress: the core features list, intent-aligned content, or any Protected Element from the previous eval report

**Example:**
- Prompt after rewrite: 543 words
- Action: Remove 5 redundant adjectives (-5 words), remove duplicate responsiveness note (-15 words), shorten one over-specified color instruction (-25 words) → 498 words ✓

---

### G4 — No Feature Explosion (STRENGTHENED)

**Purpose:** Prevent the engine from gradually adding new features that the user never asked for, disguised as "quality refinements."

**Enforcement Point:** After v1 expansion (to create the frozen feature list) AND before every rewrite starting at v2.

#### Step 1 — Feature List Creation (ONCE, after v1 expansion)

1. Read `runs/{run}/prompts/v1.md`
2. Extract all distinct features — sections, components, functionality — as a numbered list
3. Write this list to `runs/{run}/prompts/features.md`:
   ```markdown
   # Frozen Feature List
   Created from: prompts/v1.md
   Status: FROZEN — do not modify after creation

   1. Hero section with full-width image
   2. Image gallery / photo showcase
   3. About section with text content
   4. Contact form
   5. Navigation header
   6. Responsive layout
   ```
4. This file is FROZEN after creation. Never modify it.

#### Step 2 — Feature Check (before every rewrite, v2 onward)

1. Read `runs/{run}/prompts/features.md`
2. Read the draft rewritten prompt
3. For each feature described or implied in the draft prompt, find its counterpart in `features.md`
4. If a feature in the draft has NO counterpart in `features.md` → G4 VIOLATION
5. "Quality refinement" test: a refinement elaborates on an existing feature. A new feature introduces a category not present in the frozen list.

**Quality refinement examples (ALLOWED):**
- features.md: "Image gallery / photo showcase"
- Draft: "Responsive image gallery with lightbox popup on click" ✓ — lightbox refines the gallery feature

**New feature examples (NOT ALLOWED):**
- features.md: no blog/articles feature
- Draft adds: "Blog section with 3 latest articles" ✗ — blog is not in features.md → G4 VIOLATION
- features.md: no testimonials feature
- Draft adds: "Testimonials carousel with 4 client quotes" ✗ → G4 VIOLATION

**What Triggers a Violation:** Any feature described in the draft that has no counterpart in `features.md`.

**Correction Procedure:**
1. Log the violation, naming the specific net-new feature(s)
2. Remove the net-new feature from the draft prompt entirely
3. Re-read the corrected draft and re-run the feature check
4. Proceed only when all draft features map to `features.md` entries

**Example Violation:**
- `features.md` lists: hero section, gallery, about section, contact form
- Draft adds: "Include a testimonials section with client reviews" + "Add an FAQ accordion at the bottom"
- Action: Strip both. Log: `G4 | "testimonials section" and "FAQ accordion" have no counterpart in features.md | Stripped from prompt`

---

### G5 — No Tech Stack Drift

**Purpose:** The engine improves WHAT is built, not HOW it's built. Stack changes introduce variance that corrupts the evaluation signal.

**Enforcement Point:** Before every rewrite starting at v2.

**Rule:**
- The tech stack is determined at v1 build time and locked
- Default stack: HTML + CSS + vanilla JS
- If v1 used React + TypeScript: all subsequent builds must use React + TypeScript
- If v1 used plain HTML/CSS/JS: all subsequent builds must use plain HTML/CSS/JS

**What Triggers a Violation:** The draft rewrite references a different tech stack, framework, library, or toolchain than what was used in the v1 build.

**Correction Procedure:**
1. Log the violation
2. Remove or rewrite the tech stack reference in the draft to match the locked stack
3. If the new prompt implies a stack change through feature requirements (e.g., adding a feature that requires React), resolve this by simplifying the feature to work within the locked stack

**Example:**
- v1 built: HTML + CSS + vanilla JS
- v2 draft contains: "Use React components for the gallery with useState for lightbox control"
- Action: Strip React reference. Rewrite as "Use vanilla JS for gallery lightbox functionality." Log violation.

---

### G6 — No Deletion of Working Elements (STRENGTHENED)

**Purpose:** Prevent the engine from discarding elements that already contribute to quality scores, forcing it to improve weaknesses rather than oscillate on strengths.

**Enforcement Point:** Before every rewrite starting at v2. Requires the Protected Elements list from the previous eval report.

#### How Protected Elements Are Created

The Protected Elements list is written at the end of every evaluation report (`evaluations/eval-v{N}.md`) under the heading `### Protected Elements`.

Format:
```markdown
### Protected Elements
- [exact description]: [which criterion it supports] (score: X/10)
- [exact description]: [which criterion it supports] (score: X/10)
```

Rules for creating the Protected Elements list:
- Include ONLY elements from criteria that scored **7/10 or higher**
- Each element must be specific enough to be verifiable (not "good color palette" but "earth-tone color palette: warm browns, tans, and cream backgrounds")
- Include 2–5 elements maximum — focus on the most impactful contributors
- The description must be concrete: a visual element, a content element, or a structural decision

Example Protected Elements:
```markdown
### Protected Elements
- Earth-tone color palette (warm browns, tans, cream backgrounds): Visual Quality (score: 8/10)
- Full-width hero section with horse photography: Intent Alignment (score: 9/10)
- Three-column responsive gallery layout: Responsiveness (score: 8/10)
```

#### G6 Enforcement Check

1. Before writing the draft rewrite for v{N+1}, read the Protected Elements list from `evaluations/eval-v{N}.md`
2. For each listed element, verify it is present in the draft rewrite (verbatim concept, not just spirit)
3. If any Protected Element is absent from the draft → G6 VIOLATION

**Verbatim enforcement rule:** The check is against the exact element description in the list. There is no re-evaluation of whether the element still "deserves" protection. If it's on the list, it's protected. Period.

**What Triggers a Violation:** A Protected Element from the previous eval report is absent from or contradicted by the draft rewrite.

**Correction Procedure:**
1. Log the violation, naming the specific protected element that was removed
2. Add the protected element back into the draft prompt explicitly
3. If the element conflicts with a proposed improvement (e.g., you want to change colors but earth tones are protected):
   - You must work WITHIN the constraint (e.g., improve typography without touching the color palette)
   - You may NOT reclassify a protected element as a weakness to justify removing it
4. Re-run the G6 check on the corrected draft

**Example Violation:**
- Protected Elements from eval-v1.md: `"Earth-tone color palette (warm browns, tans, cream backgrounds): Visual Quality (score: 8/10)"`
- Draft v2 rewrite changes to: "Use an ocean-inspired color palette with deep blues and teals for a serene atmosphere"
- Action: Violation. Restore earth-tone palette. Log: `G6 | "Earth-tone color palette" protected by eval-v1.md (Visual Quality 8/10) removed | Restored`

---

### G7 — Halt on Regression

**Purpose:** Detect builds that are meaningfully worse than the previous round and stop before more effort is wasted.

**Enforcement Point:** After every evaluation (round N > 1). Compare composite score of v{N} to composite score of v{N-1}.

**Rule:** If `score(vN) < score(v{N-1}) - 1.0` → HALT immediately.

**What Triggers a Violation:** Composite score drops by more than 1.0 point between consecutive rounds.

**What to Do When Triggered:**
1. Do NOT attempt a rewrite
2. Log halt to PROMPT_EVOLUTION.md:
   ```
   HALT: Regression detected. v{N} scored {score}, v{N-1} scored {prev_score}. Difference: {diff}. Engine stopped.
   ```
3. Record the best-scoring version to date
4. Finalize PROMPT_EVOLUTION.md with verdict: REGRESSED
5. Run is complete

**Example:**
- eval-v2.md composite: 7.4/10
- eval-v3.md composite: 6.0/10
- Difference: -1.4 (exceeds -1.0 threshold)
- Action: HALT. Log regression. Finalize with verdict REGRESSED.

Note: a drop of exactly 1.0 does NOT trigger G7. Only drops > 1.0 trigger it.

---

### G8 — Max Guardrail Violations

**Purpose:** Prevent the engine from spiraling in a violation-correction loop indefinitely.

**Enforcement Point:** After every violation log entry for G1–G6. Running counter per run (not per round).

**Rule:** If total violation count across the run reaches 3 → HALT immediately.

**What Triggers a Halt:** The 3rd violation of any combination of G1–G6 in a single run.

**What to Do When Triggered:**
1. Log: `HALT: Maximum guardrail violations reached (3). Run terminated. Violations: [list each violation by round and guardrail].`
2. Finalize PROMPT_EVOLUTION.md with verdict: HALTED
3. Include the full violation log in the final report
4. Run is complete

**Violation Counter Rules:**
- Counter starts at 0 at run start
- Each violation of G1, G3, G4, G5, or G6 increments the counter by 1
- A single rewrite can trigger multiple violations (e.g., G1 + G4 in the same round = counter +2)
- G7 and G8 themselves do not increment the counter — they produce HALT directly
- The counter is never decremented

---

## Soft Guardrails (S1–S3)

Soft guardrails log warnings but do not increment the violation counter. S1 and S3 have mandatory halt conditions when thresholds are crossed twice.

---

### S1 — Diminishing Returns (HARDENED)

**Purpose:** Stop the run when continued iteration is unlikely to produce meaningful improvement.

**Enforcement Point:** After every evaluation (round N ≥ 2). The mandatory stop requires N ≥ 3 (two consecutive deltas).

**Rule:**
- After each round N (N ≥ 2), compute: `delta_N = score(vN) - score(v{N-1})`
- If `delta_N < 0.5`: log a diminishing returns warning
- If N ≥ 3 AND `delta_N < 0.5` AND `delta_{N-1} < 0.5` (two consecutive sub-0.5 rounds): **MANDATORY STOP** — do not treat as optional

**Warning Log Format:**
```
WARNING: Diminishing returns. Improvement v{N-1}→v{N}: {delta_N} points.
```

**Mandatory Stop Log Format:**
```
STOP: Diminishing returns (2 consecutive rounds). v{N-2}→v{N-1}: {delta_{N-1}} pts. v{N-1}→v{N}: {delta_N} pts. Engine stopping early.
```

**What Triggers the Mandatory Stop:** Two consecutive rounds where the improvement delta is below 0.5 points. This is not a judgment call — it is a deterministic rule.

**What to Do on Mandatory Stop:**
1. Log the stop message above in PROMPT_EVOLUTION.md
2. Do not proceed to a rewrite
3. Finalize PROMPT_EVOLUTION.md with verdict: PLATEAUED (or IMPROVED if cumulative improvement is ≥ 1.0 point from v1)

**Example:**
- v1→v2 delta: 0.8 (no warning)
- v2→v3 delta: 0.4 → Warning logged
- v3→v4 delta: 0.3 → Two consecutive sub-0.5 deltas → MANDATORY STOP

---

### S2 — Prompt Similarity

**Purpose:** Detect when the rewriter is stuck and producing cosmetically different but substantively identical prompts.

**Enforcement Point:** After every rewrite, before building.

**Rule:** If the new prompt shares >90% word-level similarity with the previous prompt version → log warning.

**Similarity Measurement (word-level):**
1. Tokenize both prompts by splitting on whitespace and punctuation
2. Count the number of words that appear in both prompts (intersection)
3. Divide by the total word count of the LONGER prompt
4. Similarity percentage = (intersection / max_length) × 100

**Warning Log Format:**
```
WARNING: Prompt similarity {pct}% between v{N} and v{N+1}. Engine may be stuck. Consider more substantial changes in next rewrite.
```

**What to Do:**
- Log the warning
- Continue the run (this is a soft guardrail — no halt, no violation counter increment)
- If this warning appears in consecutive rounds alongside S1 warnings, treat it as confirmation that S1's mandatory stop is warranted

---

### S3 — Oscillation Detection (EXPANDED)

**Purpose:** Detect when the engine is reversing its own changes in circles rather than making forward progress.

**Enforcement Point:** After every rewrite starting at v3. Compare the new prompt against ALL previous versions (not just v{N-1}).

**Rule:**
- After each rewrite producing v{N+1}, compare it to ALL prior versions: v1, v2, ..., v{N-1}
- Detect specific reversals: a change that was explicitly made in round A and then explicitly reversed in round B
- Log a warning for each detected oscillation
- If 2 oscillation warnings are logged in a single run → HALT

**Oscillation Detection Method:**
1. Read the change log tables appended to each prompt file (v2.md, v3.md, ...)
2. For each change in v{N+1}'s change log, check: was the OPPOSITE change logged in any previous round?
   - Example: v2 change log says "Changed to dark background for dramatic effect." v3 change log says "Reverted to light background for better contrast." → This is an explicit reversal → oscillation.
3. Additionally, compare specific key attributes directly between versions:
   - Color scheme direction (dark vs light)
   - Layout orientation (single-column vs multi-column)
   - Content density (sparse vs rich)
   - If an attribute flips from A→B→A across any 3 versions, that's oscillation regardless of whether the change log acknowledges it

**Warning Log Format:**
```
WARNING: Oscillation detected. {description of the reversal, e.g., "Dark theme introduced in v2, reversed to light in v3"}. Oscillation count this run: {N}.
```

**Halt Trigger:**
```
HALT: Oscillation limit reached (2 detections). {First oscillation description}. {Second oscillation description}. Engine stopped.
```

**What to Do on Halt:**
1. Log the halt message above in PROMPT_EVOLUTION.md
2. Finalize with verdict: HALTED

**Example:**
- v1: light background
- v2 change: "Switched to dark background for dramatic contrast"
- v3 change: "Reverted to light background for readability" → Oscillation 1 logged (warning)
- v4 change: "Added dark mode toggle with dark default" → Oscillation 2 detected (v1→v2→v3 oscillation repeated) → HALT

---

## Violation Logging Format

Every G1–G6 violation is logged to PROMPT_EVOLUTION.md in the Guardrail Violation Log table. This table is initialized at run start (empty) and appended to after every violation.

```markdown
### Guardrail Violation Log

| Round | Guardrail | Description | Action Taken |
|-------|-----------|-------------|--------------|
| 2 | G4 | Added "testimonials section" — not in features.md | Stripped from prompt |
| 2 | G1 | Keyword "beauty" absent from draft v3 | Re-added "beautiful" to prompt |
| 3 | G6 | Earth-tone palette (protected, eval-v2.md) removed | Restored palette specification |
```

Soft guardrail warnings use a separate section in PROMPT_EVOLUTION.md:

```markdown
### Soft Guardrail Warnings

| Round | Guardrail | Message |
|-------|-----------|---------|
| 2 | S1 | Diminishing returns. v1→v2 improvement: 0.4 pts |
| 3 | S2 | Prompt similarity 91% between v2 and v3 |
| 3 | S1 | MANDATORY STOP. Two consecutive sub-0.5 improvements. |
```

---

## Guardrail Check Order

When running guardrail checks after a draft rewrite, always check in this order:

1. **G1** — Intent keywords present?
2. **G3** — Word count ≤ 500?
3. **G4** — No net-new features?
4. **G5** — Tech stack unchanged?
5. **G6** — Protected elements present?
6. **G8** — Violation counter check (after any violations above)

Then, after evaluation:

7. **G7** — Regression check
8. **S1** — Diminishing returns check
9. **S2** — Similarity check (after rewrite)
10. **S3** — Oscillation check (after rewrite)
