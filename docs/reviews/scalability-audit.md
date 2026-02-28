## Scalability Audit — Protocol Engine

- Reviewer: Scalability Reviewer Agent
- Date: 2026-02-27
- Verdict: NEEDS WORK
- Score: 6/10

---

### Edge Cases Analyzed

| # | Scenario | Handling | Severity | Recommendation |
|---|----------|----------|----------|----------------|
| 1 | Vague prompt ("make something cool") | Partial — keyword extraction logs a LOW KEYWORD COUNT WARNING if < 3 keywords, but the run proceeds anyway | MEDIUM | Add a minimum-viability check: if keyword extraction yields 0–1 meaningful keywords, pause and ask the user to clarify before proceeding |
| 2 | Complex app ("build a real-time chat app") | Partial — CLAUDE.md tech stack decision table routes "real-time" to React+TypeScript, but does not detect that real-time chat requires a backend (WebSocket/server) which HTML+CSS+JS cannot fulfill | HIGH | Add a feasibility gate at intake: if the one-liner implies server-side functionality (real-time, database, auth, API), log a BUILD_SCOPE_WARNING and default to a frontend-only simulation instead of attempting an unfulfillable build |
| 3 | Long runs (5 rounds, context window) | Partial — PROMPT_EVOLUTION.md running scores table explicitly addresses this, and SELF_IMPROVE.md says "always read this table rather than re-reading full eval files." But 5 rounds with full HTML/CSS builds + eval reports could fill context before finalization | MEDIUM | Add a CONTEXT_PRESSURE_WARNING when approaching round 4–5: instruct the engine to read only the running scores table + most recent eval + most recent prompt, not all artifacts |
| 4 | Conflicting requirements ("minimalist website with lots of detail") | Not handled — the expand step does not detect or flag internally contradictory requirements | LOW | Add a contradiction check during § Expand: if the one-liner contains antonyms or opposing descriptors (minimalist/detailed, dark/bright, simple/complex), log a REQUIREMENT_CONFLICT_WARNING and ask the engine to make an explicit choice, documenting it in original.md |
| 5 | Non-visual prompts ("build a CLI tool") | Partially handled — tech stack table mentions "app with complex state → React+TypeScript" but CLI tools are JavaScript-only (no UI). The evaluation criteria (Visual Quality, Responsiveness) become meaningless for a CLI | HIGH | Add a prompt-type classifier at intake. If the one-liner clearly implies a non-visual artifact (CLI, script, API), either redirect the user to the AI Factory (which handles full apps), or adapt the evaluation rubric to remove visual criteria. SIPE is explicitly a visual POC — a CLI prompt should be rejected at intake with a clear error message |
| 6 | Empty or single-word prompts ("website" or "") | Not handled — no minimum length or content check exists | MEDIUM | Add intake validation: if the one-liner is empty, whitespace-only, or fewer than 3 words, reject immediately with: "One-liner is too short to produce a meaningful run. Please provide at least 3 words describing what to build." |
| 7 | Non-English prompts (French, Chinese, etc.) | Not handled — keyword extraction assumes English. Slugification of a Chinese string would produce all hyphens (all chars replaced), yielding an invalid run name | MEDIUM | Add a language detection step at intake: if the one-liner is not in English, either (a) translate it and log the translation as a note in original.md, or (b) log a LANGUAGE_WARNING and proceed with best-effort extraction. Also: handle the all-hyphens slug case by falling back to a timestamp-based run name (e.g., `run-20260227-001`) |
| 8 | Multi-subject prompts ("website about horses and cars and food") | Not handled well — keyword extraction would correctly extract "horses," "cars," "food" as subjects, but the expand step has no guidance on how to unify three unrelated subjects into a coherent single-page build | LOW | Add a multi-subject detection note: if 3 or more distinct subject nouns are extracted, log a MULTI_SUBJECT_WARNING and instruct the engine to pick the FIRST subject as primary, treating others as secondary if space allows. This prevents incoherent builds. |
| 9 | Score all-10s (v1 perfect) | Partially handled — S1 would log a diminishing returns warning if v2 improvement is < 0.5, and since v1 is already 10/10, v2 cannot improve. G7 would not trigger (no regression). The engine would complete 3 rounds with scores of 10/10/10 and output PLATEAUED. But: Protected Elements would include everything, making G6 extremely restrictive and the rewrite step near-impossible to execute meaningfully | MEDIUM | Add an early-exit condition: if v1 composite score ≥ 9.5, log STOP_EARLY immediately with reasoning "First-round score exceptional — further iteration unlikely to produce verifiable improvement." This saves 2+ rounds of wasted effort. |
| 10 | Score all-1s (v1 catastrophically bad, ≤ 2 on some criteria) | Handled — Score Masking Rule 1 caps composite at 5.0, INTENT_FAILURE flag triggers if Intent Alignment < 5. However: if every criterion scores 1–2/10, the engine will still attempt rewrites. After round 2, if scores remain catastrophic (< 2/10 on same criteria), the engine does NOT have a mechanism to detect "this build approach is fundamentally broken" — only G7 regression detection is in play, which requires a DROP, not sustained low scores | MEDIUM | Add a "sustained failure" detection: if composite score is ≤ 4.0 for two consecutive rounds, log a BUILD_QUALITY_CONCERN and suggest the user revise the one-liner before continuing. Don't halt (that's G7's job), but surface the diagnosis. |

---

### Critical Issues

**CRITICAL #1 — No feasibility gate for server-side prompts (Scenario #2)**

One-liners like "build a real-time chat app," "create a user login system," "build a REST API" cannot be fulfilled by HTML+CSS+JS builds. The engine would expand these into a v1.md that demands WebSocket connections or server endpoints, then the build step would produce a broken or faked implementation, then Visual Quality and Completeness would score low for reasons unrelated to the prompt — corrupting the evaluation signal. The engine would then spend 2 more rounds trying to improve an unfulfillable prompt.

This is a real risk because LAUNCH.md's "also works for simple functional apps" section mentions functional prompts like "build a pomodoro timer" — inviting users to try functional prompts. Without a feasibility gate, a subset of these will silently fail.

**Fix:** In CLAUDE.md Tech Stack Decision Guide or SELF_IMPROVE.md § Intake, add a feasibility check:
```
If the one-liner contains any of: "real-time," "login," "auth," "database," "API," "server,"
"backend," "sync," "multi-user," "register," "account":
  Log: BUILD_SCOPE_WARNING — One-liner implies server-side functionality.
  SIPE builds static HTML/CSS/JS only. Interpret this as a frontend simulation:
  - "real-time chat" → static chat UI mockup with hardcoded messages
  - "login system" → static login form design only, no actual auth
  Document the interpretation in original.md under "Build Scope Clarification."
```

**CRITICAL #2 — CLI/non-visual prompts cause meaningless evaluation (Scenario #5)**

A user who pastes "build a markdown editor CLI" will receive a Visual Quality score, a Responsiveness score, and a screenshot evaluation — none of which are meaningful for a CLI tool. Worse, the engine would attempt to build a CLI as HTML (since that's the only output format), producing a visually-rendered fake of what should be a terminal tool. The evaluation scores would be internally consistent (judging the fake HTML UI) but would not answer whether the CLI prompt improved.

SIPE's own spec says: "SIPE is optimized for visual/aesthetic prompts where subjective quality matters." The engine should enforce this constraint at intake rather than silently producing meaningless results.

**Fix:** Add a prompt type gate in CLAUDE.md:
```
If the one-liner clearly implies a non-visual artifact:
  - Keywords: "CLI," "command line," "terminal," "script," "API," "backend," "library," "function"
  Log: SIPE is designed for visual website/app prompts. This one-liner appears to describe a
  non-visual artifact. Run anyway with HTML simulation? Or cancel and use a different tool?
  Wait for user confirmation before proceeding.
```

---

### Warnings

**WARNING #1 — No intake validation for empty/trivial one-liners (Scenario #6)**

A one-liner of "website" gives the engine almost no signal. The keyword extraction yields one word ("website"), triggering a LOW KEYWORD COUNT WARNING, but the engine proceeds. The resulting builds would be extremely generic and the evaluation would not be meaningful. Two additional rounds of improving "generic website" produce no learning value.

**Fix:** Minimum one-liner length check at intake: ≥ 3 words and ≥ 2 extractable keywords. If not met, halt with a user-facing message.

**WARNING #2 — Non-English prompt handling (Scenario #7)**

The all-hyphens slug case is a real failure mode for CJK prompts. Even for Latin-character non-English prompts (French, Spanish), keyword extraction rules ("exclude articles, prepositions, filler words") assume English grammar. A French one-liner like "faire un beau site web avec des chevaux" would fail to extract meaningful keywords because the extraction rules exclude "faire" (make), "un" (a), "avec" (with), and "des" (some).

**Fix:** Add a charset check on the slug result. If the result is all hyphens or fewer than 5 characters after truncation, fall back to a timestamp-based run name.

**WARNING #3 — Score all-10s wastes runs (Scenario #9)**

A perfectly satisfying first build (perhaps a prompt that happens to be very well-specified) would trigger two more rounds with no room for improvement. Protected Elements would list essentially everything, making rewrites near-impossible. S1 would eventually STOP_EARLY after round 3, but two extra build rounds were wasted.

**Fix:** Add a STOP_EARLY trigger in § Round Decision: if composite score for round N ≥ 9.5, stop immediately with "Score exceptional — no meaningful improvement target available."

**WARNING #4 — Context window pressure at 5 rounds (Scenario #3)**

A max-rounds=5 run with real builds (HTML with embedded images = large files), full eval reports (~1000 words each), and 5 prompt versions could exceed context by round 4. The running scores table in PROMPT_EVOLUTION.md is a good mitigation, but it's only a mitigation — there is no explicit instruction to stop reading earlier rounds' full artifacts once the table exists.

**Fix:** Add explicit instruction in SELF_IMPROVE.md § Rewrite → Step 1: "If max rounds ≥ 4 and this is round 3+, do NOT re-read eval-v{N-2}.md or earlier. Rely on the PROMPT_EVOLUTION.md running scores table for all historical scores."

**WARNING #5 — Multi-subject prompts produce incoherent builds (Scenario #8)**

Three subjects in a single prompt have no resolution strategy. The expand step produces a build that tries to feature horses, cars, and food equally — resulting in a thematically incoherent page that would score low on Intent Alignment and Content Relevance for reasons not fixable by prompt refinement alone.

**Fix:** Add a subject-count check during § Expand: if > 2 distinct subject nouns are extracted, log a MULTI_SUBJECT_WARNING and instruct the engine to prioritize the first subject as primary.

---

### Recommendations

**High Priority:**
1. Add feasibility gate for server-side requirements at intake (CLAUDE.md)
2. Add prompt type gate for non-visual artifacts at intake (CLAUDE.md)
3. Add minimum one-liner validation (3+ words, 2+ extractable keywords) (SELF_IMPROVE.md § Intake)

**Medium Priority:**
4. Add STOP_EARLY for first-round scores ≥ 9.5 (SELF_IMPROVE.md § Round Decision, new Check 0)
5. Add sustained failure detection for composite ≤ 4.0 for two consecutive rounds
6. Add slug fallback for non-English/zero-character slugs (CLAUDE.md Step 2, SELF_IMPROVE.md § Intake)
7. Add context pressure warning for rounds 4–5 with explicit read-scope restriction

**Low Priority:**
8. Add requirement conflict detection for antonymous descriptors in one-liner (§ Expand)
9. Add multi-subject warning and primary-subject selection (§ Expand keyword extraction)

---

### Score Justification: 6/10

The engine handles the core happy path very well — standard visual website prompts with 3 rounds are well-defined and thoroughly guardrailed. The scoring rubric, guardrail chain, and traceability are strong design choices that would work for 70–80% of expected inputs.

The score is limited by two gaps:

1. **No input validation** — empty, trivial, non-English, and non-visual prompts all pass intake and produce meaningless runs. For a POC engine that will be run by users who don't know its limitations, silent failures are a real risk.

2. **No scope feasibility check** — server-side and CLI prompts will silently produce fake HTML simulations with no warning to the user that the prompt is outside SIPE's domain. This will produce misleading "improvement" scores and frustrate users who try these inputs.

These two gaps account for a 4-point reduction from a theoretical 10/10 (which would require 0 critical issues, 0 high warnings). Addressing both critical issues and the top 2 warnings would bring the score to 8/10.
