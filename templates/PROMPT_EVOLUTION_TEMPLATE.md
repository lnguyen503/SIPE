# Prompt Evolution Log

## Run Metadata
- **Run Name:** {run-name}
- **Original One-Liner:** {frozen one-liner}
- **Date Started:** {date}
- **Max Rounds:** {N}
- **Intent Keywords:** {keyword1, keyword2, keyword3}

---

## Original Intent (FROZEN)
> {exact user one-liner — never modified}

*This one-liner is the north star for all guardrail checks. It is never rewritten, summarized, or extended.*

---

## Running Scores Summary

| Round | Composite | Intent | Visual | Code | Complete | Content | Responsive | {Custom1} | {Custom2} | Delta |
|-------|-----------|--------|--------|------|----------|---------|------------|-----------|-----------|-------|
| v1    |           |        |        |      |          |         |            |           |           | —     |
| v2    |           |        |        |      |          |         |            |           |           |       |
| v3    |           |        |        |      |          |         |            |           |           |       |

*Delta = composite score change from previous round. Positive = improvement.*
*Remove unused custom columns or add more as derived from the one-liner keywords.*

---

## Round 1

### Prompt v1
[Reference: prompts/v1.md]

*Summary of how the one-liner was expanded — key additions, interpretation choices, derived evaluation criteria.*

### Build v1
[Reference: builds/v1/index.html]

*Stack used: HTML + CSS + vanilla JS (or note any deviation)*
*Notable implementation choices:*

### Evaluation v1
[Reference: evaluations/eval-v1.md]

**Composite Score: /10**

| Criterion | Score | Notes |
|-----------|-------|-------|
| Intent Alignment (/10) | | |
| Visual Quality (/10) | | |
| Code Quality (/10) | | |
| Completeness (/10) | | |
| Content Relevance (/10) | | |
| Responsiveness (/10) | | |
| {Custom1} (/10) | | |
| {Custom2} (/10) | | |

**Key Strengths (Protected by G6):**
-
-

**Key Weaknesses (Rewrite Targets):**
-
-

**Screenshots:** evaluations/screenshots/v1/desktop.png *(mobile.png if applicable)*

---

## Round 2

### Prompt v2
[Reference: prompts/v2.md]

### Changes from v1 → v2

| Change | Reason | Weakness Addressed |
|--------|--------|--------------------|
| | | |
| | | |

### Build v2
[Reference: builds/v2/index.html]

### Evaluation v2
[Reference: evaluations/eval-v2.md]

**Composite Score: /10**

| Criterion | Score | Notes |
|-----------|-------|-------|
| Intent Alignment (/10) | | |
| Visual Quality (/10) | | |
| Code Quality (/10) | | |
| Completeness (/10) | | |
| Content Relevance (/10) | | |
| Responsiveness (/10) | | |
| {Custom1} (/10) | | |
| {Custom2} (/10) | | |

**Key Strengths (Protected by G6):**
-
-

**Key Weaknesses (Rewrite Targets):**
-
-

**Screenshots:** evaluations/screenshots/v2/desktop.png *(mobile.png if applicable)*

---

## Round 3

### Prompt v3
[Reference: prompts/v3.md]

### Changes from v2 → v3

| Change | Reason | Weakness Addressed |
|--------|--------|--------------------|
| | | |
| | | |

### Build v3
[Reference: builds/v3/index.html]

### Evaluation v3
[Reference: evaluations/eval-v3.md]

**Composite Score: /10**

| Criterion | Score | Notes |
|-----------|-------|-------|
| Intent Alignment (/10) | | |
| Visual Quality (/10) | | |
| Code Quality (/10) | | |
| Completeness (/10) | | |
| Content Relevance (/10) | | |
| Responsiveness (/10) | | |
| {Custom1} (/10) | | |
| {Custom2} (/10) | | |

**Key Strengths:**
-
-

**Key Weaknesses:**
-
-

**Screenshots:** evaluations/screenshots/v3/desktop.png *(mobile.png if applicable)*

---

## Guardrail Violation Log

| Round | Guardrail | Description | Action Taken |
|-------|-----------|-------------|--------------|
| — | — | No violations | — |

*Add a row each time a hard guardrail (G1–G8) triggers. If G8 halts the run, note it here.*

## Soft Guardrail Warnings

| Round | Guardrail | Description |
|-------|-----------|-------------|
| — | — | No warnings |

*Add a row each time S1 (diminishing returns), S2 (prompt similarity), or S3 (oscillation) triggers.*

---

## Final Verdict

### Score Trajectory
[v1: X.X → v2: X.X → v3: X.X]

### Improvement Assessment
*Was the improvement meaningful? Or just rearranging words? Did the visual output actually get better? Did the changes target real weaknesses?*

### Verdict: {IMPROVED / PLATEAUED / REGRESSED / HALTED / UNVERIFIABLE}

- **IMPROVED** — Composite score increased meaningfully (>0.5 per round) and builds confirm it visually
- **PLATEAUED** — Score stabilized; further iteration would yield diminishing returns (S1 triggered)
- **REGRESSED** — Score decreased >1 point in a round; G7 halted the run
- **HALTED** — G8 triggered (3+ guardrail violations) or S3 oscillation halted the run
- **UNVERIFIABLE** — Chrome was unavailable; visual evaluation was code-inferred only

### Key Insights
- *What worked in the prompt rewrites:*
- *What didn't work:*
- *What a human should take away from this run:*

### Chrome Coverage
*All rounds visually verified via screenshot* — OR — *Rounds {X} evaluated without Chrome (CODE-INFERRED)*
