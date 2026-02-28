## Code Cross-Review

- Reviewer: Cross-Review Agent
- Date: 2026-02-27
- Verdict: INCONSISTENCIES FOUND (minor, all addressable)

---

### Cross-Reference Check

**1. CLAUDE.md section references to SELF_IMPROVE.md**

PASS. CLAUDE.md's Main Loop pseudocode references:
- `SELF_IMPROVE.md § Expand` — exists as `## § Expand`
- `SELF_IMPROVE.md § Rewrite` — exists as `## § Rewrite`
- `SELF_IMPROVE.md § Build` — exists as `## § Build`
- `SELF_IMPROVE.md § Evaluate` — exists as `## § Evaluate`
- `SELF_IMPROVE.md § Finalize` — exists as `## § Finalize`
- `SELF_IMPROVE.md § Round Decision` — exists as `## § Round Decision`

All section anchors are correctly named and present.

---

**2. Guardrail numbers G1–G8 and S1–S3 referenced consistently**

MOSTLY PASS — one inconsistency found.

- G1 through G8: defined in GUARDRAILS.md, correctly referenced by name and number in CLAUDE.md, SELF_IMPROVE.md, EVALUATION.md, and ARCHITECTURE.md.
- S1 through S3: defined in GUARDRAILS.md, referenced in SELF_IMPROVE.md § Round Decision and ARCHITECTURE.md.

**INCONSISTENCY #1 — S3 halt path collision:**

In SELF_IMPROVE.md § Round Decision → Check 5 (S3):
```
- Return result: HALT_VIOLATIONS (uses the same halt path as G8)
```
This is technically functional (it routes to the Finalize step), but it creates ambiguity: the user sees "HALT_VIOLATIONS" in PROMPT_EVOLUTION.md but the cause was oscillation (S3), not violations (G8). GUARDRAILS.md's S3 section says:
```
HALT: Oscillation limit reached (2 detections). ...
```
which uses a distinct message — but the return result code is shared with G8. This means the PROMPT_EVOLUTION.md final verdict would say "HALTED" in both cases, losing the S3 vs G8 distinction in the structured output. The Finalize section (§ Finalize → Step 1) does handle S3 separately as a halt reason, but the shared result code is a latent confusion risk.

**Recommendation:** Use a distinct result code `HALT_OSCILLATION` for S3 and add it as a case in CLAUDE.md's Main Loop and SELF_IMPROVE.md § Finalize → Step 1.

---

**3. Evaluation criteria: EVALUATION.md vs SELF_IMPROVE.md**

PASS. SELF_IMPROVE.md § Expand instructs deriving 1–3 prompt-specific criteria and references EVALUATION.md for the fixed criteria. The fixed criteria table in EVALUATION.md matches what SELF_IMPROVE.md describes. Weights are consistent (25/20/15/15/15/10% = 100%).

The rescaling math is correct:
- 1 criterion: ×0.90 (10% prompt-specific + 90% rescaled fixed = 100%) ✓
- 2 criteria: ×0.80 (20% + 80% = 100%) ✓
- 3 criteria: ×0.70 (30% + 70% = 100%) ✓

However, SELF_IMPROVE.md § Expand states "Note: The sum of all prompt-specific criterion weights must not exceed 25%." This is a harder cap than EVALUATION.md's "derive 1–3 additional criteria...each a 10% base weight." At 3 criteria × 10% = 30%, SELF_IMPROVE.md's 25% cap conflicts with EVALUATION.md's 3-criteria allowance.

**INCONSISTENCY #2 — Prompt-specific criteria weight cap:**

EVALUATION.md says up to 3 criteria at 10% each = 30% total. SELF_IMPROVE.md § Expand says "sum must not exceed 25%." These conflict when 3 criteria are derived. EVALUATION.md should be the authority on weights (it's the rubric file), and SELF_IMPROVE.md's 25% cap text should be removed or updated to say "30% max."

---

**4. Protected Elements: definition in EVALUATION.md vs consumption in GUARDRAILS.md/SELF_IMPROVE.md**

PASS with minor formatting divergence.

EVALUATION.md § Evaluate Report Format defines Protected Elements with this format:
```
- [Exact element description]: [Criterion it supports] (score: X/10)
```

GUARDRAILS.md G6 "How Protected Elements Are Created" uses:
```
### Protected Elements
- [exact description]: [which criterion it supports] (score: X/10)
```

These are consistent in structure and content.

SELF_IMPROVE.md § Evaluate → Step 6 uses a table format:
```
| Element | Contributing Criterion | Score |
```

**INCONSISTENCY #3 — Protected Elements format mismatch:**

SELF_IMPROVE.md uses a table format; EVALUATION.md and GUARDRAILS.md use a bullet list format. The G6 enforcement check reads "Protected Elements list from `evaluations/eval-v{N}.md`" — so the eval report format is canonical. SELF_IMPROVE.md's table format would produce an eval file that looks different from what GUARDRAILS.md expects. This should be harmonized to use the bullet list format consistently, since G6 enforcement does a verbatim check.

---

**5. Feature freeze: features.md creation described consistently**

PASS. All three files describe `features.md` creation consistently:
- CLAUDE.md Step 5 describes writing features.md during/after prompt expansion
- SELF_IMPROVE.md § Expand → Step 3 describes writing features.md after v1.md
- GUARDRAILS.md G4 Step 1 describes creating features.md after v1 expansion

All three agree: written once after v1, never modified, used by G4 in all subsequent rewrites.

One minor note: CLAUDE.md says features.md is written "During or after prompt expansion (Step 7)" — but the steps are numbered 1–6, not 1–7. "Step 7" appears to be a numbering error from an earlier draft.

---

**6. Intent keywords: extraction described consistently**

MOSTLY PASS — minor differences in emphasis, not contradictory.

- CLAUDE.md Step 4 (original.md format): "3–5 core nouns and verbs extracted from the one-liner"
- SELF_IMPROVE.md § Expand → Step 1: "intent keywords — they must be honored throughout expansion"
- SELF_IMPROVE.md § Intake (original.md format): "Focus on nouns (subject matter) and adjectives (quality descriptors) first; Include verbs only if they define the core purpose; Exclude articles, prepositions, filler words; 3 keywords minimum; 5 maximum"
- GUARDRAILS.md G1 Step 1: "Subject nouns: what the site is ABOUT; Type nouns: what kind of artifact; Quality descriptors that are part of the intent; Purpose verbs if present"

CLAUDE.md says "nouns and verbs" as the primary types; SELF_IMPROVE.md says "nouns and adjectives first, verbs only if core purpose"; GUARDRAILS.md says "nouns, quality descriptors, purpose verbs." These are harmoniously aligned: all treat nouns and adjectives as primary and verbs as secondary. No contradiction.

---

**7. File paths consistency**

PASS. All file paths are consistent across files:
- `runs/{run-name}/prompts/original.md` — consistent in all files
- `runs/{run-name}/prompts/v{N}.md` — consistent
- `runs/{run-name}/builds/v{N}/` — consistent
- `runs/{run-name}/evaluations/eval-v{N}.md` — consistent
- `runs/{run-name}/evaluations/screenshots/v{N}/` — consistent
- `runs/{run-name}/PROMPT_EVOLUTION.md` — consistent
- `runs/{run-name}/prompts/features.md` — consistent

ARCHITECTURE.md's directory listing matches CLAUDE.md's directory reference. ORIGINAL_SPEC.md's example structure also matches. No path conflicts found.

---

**8. Template matches output: PROMPT_EVOLUTION_TEMPLATE.md vs SELF_IMPROVE.md**

MOSTLY PASS — structural alignment is good; one gap.

SELF_IMPROVE.md § Finalize → Step 4 specifies appending a "Final Verdict" section with Score Trajectory table, Overall Assessment, Verdict, Key Insights, and Halt Reason. The template's Final Verdict section has these same sections.

However, the template's Running Scores Summary table has columns:
```
| Round | Composite | Intent | Visual | Code | Complete | Content | Responsive | {Custom1} | {Custom2} | Delta |
```

While CLAUDE.md's initialization instructions show a slightly different column order and naming:
```
| Round | Intent Alignment | Visual Quality | Code Quality | Completeness | Content Relevance | Responsiveness | {prompt-specific criteria} | Composite |
```

**INCONSISTENCY #4 — Running Scores Table column order:**

CLAUDE.md puts Composite last; the template puts Composite first (after Round). This is a minor cosmetic issue but agents should follow one format. The template format (Composite second, Delta last) is more useful for tracking improvement and should be canonical. CLAUDE.md's initialization example should be updated to match the template.

Also: CLAUDE.md's table initialization example doesn't have a "Delta" column, which the template includes. The template's Delta column is more useful.

---

**9. LAUNCH.md triggers correct behavior**

PASS. Prompt 1 says:
```
Read all .md files in this directory. You are the Self-Improving Prompt Engine (SIPE).
Run SIPE on this one-liner: > {one-liner}
Execute 3 rounds of build-evaluate-rewrite. Follow CLAUDE.md as the master protocol.
```

This correctly triggers CLAUDE.md's Run Initialization (reading all protocol files, parsing the one-liner, defaulting to 3 rounds).

Prompt 2 adds "Max rounds: {N}" which CLAUDE.md Step 1 explicitly handles.

One minor issue: LAUNCH.md shows slugification example `"make a beauty website representing horses"` → `runs/beauty-website-representing-horses/` but CLAUDE.md and SELF_IMPROVE.md both show the slugified form as `make-a-beauty-website-repres` (truncated at 30 chars). The LAUNCH.md example is NOT truncated — it shows the full slug. This is misleading.

**INCONSISTENCY #5 — LAUNCH.md slug example is wrong:**

LAUNCH.md shows `runs/beauty-website-representing-horses/` (42 characters) but slugification rules in both CLAUDE.md and SELF_IMPROVE.md truncate at 30 characters, which would produce `make-a-beauty-website-repres`. LAUNCH.md needs this corrected to match actual behavior.

---

**10. Contradictions**

**CONTRADICTION #1 — S1 (diminishing returns) condition requires N ≥ 3 in SELF_IMPROVE.md but N > 1 in GUARDRAILS.md:**

SELF_IMPROVE.md § Round Decision → Check 4 (S1): "Condition: N ≥ 3 AND improvement[N-1→N] < 0.5 AND improvement[N-2→N-1] < 0.5"

GUARDRAILS.md S1: "After each round N (N > 1), compute: delta_N..." and "If delta_N < 0.5 AND delta_{N-1} < 0.5 (two consecutive sub-0.5 rounds): MANDATORY STOP"

GUARDRAILS.md says the check applies when N > 1, which would mean it could trigger at N = 2 if both N=1→2 and N=0→1 deltas are sub-0.5. But you can't have two consecutive rounds until N ≥ 3 (round 1 has no previous round, round 2 has only one previous). SELF_IMPROVE.md's N ≥ 3 is mathematically correct for "two consecutive sub-0.5 improvements." GUARDRAILS.md's N > 1 is technically accurate (the check is run after every round past round 1) but the mandatory stop can't physically trigger until N ≥ 3. Not a real contradiction in outcome, but the GUARDRAILS.md wording is imprecise and could confuse an implementor.

**Recommendation:** Align both to say "N ≥ 3" for the mandatory stop condition.

**CONTRADICTION #2 — ARCHITECTURE.md Guardrail Responsibility Matrix lists S3 checking "compare to v{N-1}" but SELF_IMPROVE.md and GUARDRAILS.md say compare to ALL previous versions:**

ARCHITECTURE.md: `S3 — Oscillation | Post-rewrite (compare to v{N-1}) | GUARDRAILS.md`

SELF_IMPROVE.md § Round Decision Check 5 (S3): "Compare the current prompt v{N} against ALL previous prompts v1 through v{N-1}."

GUARDRAILS.md S3: "After each rewrite producing v{N+1}, compare it to ALL prior versions: v1, v2, ..., v{N-1}"

ARCHITECTURE.md's matrix is wrong — it says "compare to v{N-1}" only, but the actual rule is "compare to all prior versions." This is a documentation error in ARCHITECTURE.md.

---

### Contradictions Found

| # | Files | Contradiction |
|---|-------|---------------|
| 1 | SELF_IMPROVE.md vs SELF_IMPROVE.md (reuses S3 halt result code) | S3 halt returns `HALT_VIOLATIONS` conflating oscillation with guardrail violations |
| 2 | SELF_IMPROVE.md vs EVALUATION.md | 25% vs 30% cap on prompt-specific criteria weights |
| 3 | SELF_IMPROVE.md vs EVALUATION.md + GUARDRAILS.md | Protected Elements table format vs bullet list format |
| 4 | CLAUDE.md vs PROMPT_EVOLUTION_TEMPLATE.md | Running Scores table column order; CLAUDE.md missing Delta column |
| 5 | LAUNCH.md vs CLAUDE.md + SELF_IMPROVE.md | Slug example not truncated at 30 chars |
| 6 | ARCHITECTURE.md vs SELF_IMPROVE.md + GUARDRAILS.md | S3 oscillation check scope (v{N-1} only vs all prior versions) |

---

### Missing References

- CLAUDE.md references "Step 7" in the features.md description but only 6 steps are numbered.
- ARCHITECTURE.md Phase 4 (round decision) step 21 mentions: "Check S1: improvement < 0.5 points? → log warning, consider STOP_EARLY" — but S1 is MANDATORY STOP when triggered twice (not optional). ARCHITECTURE.md's "consider" language contradicts GUARDRAILS.md's "MANDATORY."
- SELF_IMPROVE.md § Finalize → Step 6 (Final Run Summary) lists `HALT_OSCILLATION` as a stop reason label in the template text but uses `HALT_VIOLATIONS` as the result code. These should match.

---

### Recommendations

1. **Add `HALT_OSCILLATION` result code** for S3 to distinguish from G8 violations in PROMPT_EVOLUTION.md output. Update CLAUDE.md Main Loop, SELF_IMPROVE.md § Finalize Step 1, and SELF_IMPROVE.md § Round Decision Check 5.

2. **Resolve prompt-specific criteria cap**: Choose 25% (SELF_IMPROVE.md) or 30% (EVALUATION.md). Recommend 30% since EVALUATION.md is the rubric authority and 3 criteria × 10% = 30% is mathematically clean. Remove the 25% cap text from SELF_IMPROVE.md.

3. **Harmonize Protected Elements format**: Update SELF_IMPROVE.md § Evaluate Step 6 to use the bullet list format from EVALUATION.md and GUARDRAILS.md.

4. **Harmonize Running Scores table**: Update CLAUDE.md initialization example to match the template (Composite second, Delta last column).

5. **Fix LAUNCH.md slug example**: Update `runs/beauty-website-representing-horses/` to `runs/make-a-beauty-website-repres/`.

6. **Fix ARCHITECTURE.md S3 entry**: Change "compare to v{N-1}" to "compare to ALL prior versions."

7. **Fix ARCHITECTURE.md S1 entry**: Change "consider STOP_EARLY" to "MANDATORY STOP when triggered twice."

8. **Fix CLAUDE.md "Step 7" reference** in features.md description to remove the stale step number.

9. **Align S1 trigger condition**: Both files should say N ≥ 3 for the mandatory stop (currently GUARDRAILS.md says N > 1, which is imprecise).
