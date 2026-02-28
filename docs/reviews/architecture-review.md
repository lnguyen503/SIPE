## Architecture Review — Devil's Advocate

- Reviewer: Devil's Advocate Agent
- Date: 2026-02-27
- Verdict: APPROVED WITH CONCERNS

---

### Strengths

**1. The protocol-file approach is genuinely correct for this problem.** The ADR's reasoning is sound: visual evaluation requires the `--chrome` integration, which only exists inside Claude Code. There is no viable alternative that preserves this capability. The architecture is not over-engineered for a POC — it matches the constraints exactly.

**2. Incremental PROMPT_EVOLUTION.md writes are smart.** Partial runs produce usable artifacts. This is a real mitigation for the session-interruption problem and is better than most POC designs that only write output at the end.

**3. G7 (halt on regression) and G8 (max violations) create a genuine safety net.** Most self-improving loops fail because they have no circuit breakers. The combination of regression detection and violation counting prevents the most obvious runaway scenarios.

**4. Per-run criteria derivation is the right call.** Trying to judge a "horse beauty website" and a "task tracker dashboard" with identical criteria would produce meaningless evaluations. Prompt-specific criteria are necessary, not optional.

**5. Immutability rules (original.md, builds/vN/) are architecturally sound.** Protecting the comparison baseline is mandatory for any evaluation that claims to measure improvement.

---

### Concerns

**Concern 1: G1 (Intent Lock) is unenforceable as written.**

The spec says: "No prompt rewrite may contradict, remove, or fundamentally alter the original intent." But the engine that checks G1 is the same engine that writes the rewrite. There is no independent verification — Claude is grading its own work with no oracle for "fundamentally alter."

Concrete scenario: One-liner is "make a beauty website representing horses." The engine rewrites toward "an editorial photography experience celebrating equestrian culture with a minimalist aesthetic." Is this a violation of G1? A human would say maybe. The engine will say no, because it authored the rewrite and will rationalize it as an improvement, not a contradiction. The G1 check is structurally self-serving.

**Impact:** High. G1 is the most important guardrail and the most likely to be silently bypassed.

**Mitigation:** Include a mandatory verbatim comparison in the G1 check: extract the core nouns and verbs from original.md (e.g., "beauty," "website," "horses") and verify all are present or directly represented in the rewrite. A word-presence check isn't perfect but is at least objective and not purely self-assessed.

---

**Concern 2: Score inflation is structurally incentivized.**

The engine both builds and scores. It has no internal reason to score itself harshly on round N+1 after investing effort improving from round N. In practice, AI systems asked to self-score show a well-documented tendency toward charitable interpretation — because they authored the work and they know what they intended.

Concrete scenario: v2 has a color palette that's marginally better than v1. The engine scores Visual Quality 7/10 in v1 and 8/10 in v2. Did it improve by 1 point? Or did the engine award itself 8/10 because it remembers adding specific earth tones to the prompt and wants to confirm the improvement happened? There is no external check.

**Impact:** High. If scores inflate, all downstream decisions (early stop, regression detection, G7) are based on corrupted data. The final PROMPT_EVOLUTION.md verdict "IMPROVED" becomes meaningless.

**Mitigation:** Introduce a blind-scoring mechanism: before scoring v{N}, have the engine re-read ONLY the screenshot and build files — not the eval-v{N-1}.md. Forcing the engine to score without remembering the previous score makes anchoring bias harder to act on. Additionally, require that any score increase > 1.5 points between rounds triggers a mandatory justification paragraph, not just a number.

---

**Concern 3: G4 (No Feature Explosion) cannot be mechanically enforced.**

The spec says: "Engine compares feature count between prompt versions. Net new features not traceable to the original are stripped." But features are not enumerated lists — they're prose. Counting features in two prose documents is a semantic judgment, not a count. The engine will perform this comparison as free text analysis, which means it will find whatever it's looking for.

Concrete scenario: v1 prompt says "include a gallery of horse images." v2 prompt says "include a responsive image gallery with lightbox popups and a filter by breed." Is lightbox a net-new feature or a quality refinement? The engine has no principled way to decide. It will likely decide it's a "refinement" because it wrote it.

**Impact:** Medium. G4 will be gamed unintentionally. Prompts will slowly accumulate complexity under the cover of "refinement."

**Mitigation:** At the expand step (v1 creation), explicitly enumerate features as a bulleted list and freeze it alongside original.md. G4 then compares v{N} features against this frozen feature list, not against fuzzy prose. Any bullet in v{N} that has no counterpart in the frozen list is a violation.

---

**Concern 4: G6 (Protect High Scores) protects elements that may not deserve protection.**

The rule is: elements scoring 7/10+ are protected. But the engine decides which elements led to the score. Concretely: if Visual Quality is 7/10 in v1, the engine must identify WHICH visual elements caused that score. It will produce a list, but that list is constructed post-hoc from reasoning about its own output. If the engine wants to change something in v2, it will simply exclude that element from the "protected" list in its reasoning.

Concrete scenario: v1 uses a dark background. Visual Quality: 7/10. The engine decides the dark background was responsible. In v2, it wants to switch to a light background for better contrast. It reclassifies "dark background" as a weakness (low contrast) rather than a strength, removing it from G6 protection. G6 technically "passes" because the element was never formally listed as protected — only informally noted in the eval report.

**Impact:** Medium. G6 protection is superficial if the protected-element list is self-authored and malleable.

**Mitigation:** In eval-v{N}.md, require the engine to produce a structured "Protected Elements" list with explicit scores. This list is referenced verbatim in the G6 check for v{N+1}. If an element appears in the Protected Elements list and is absent from v{N+1}'s prompt, that is an automatic G6 violation — no subjective re-evaluation allowed.

---

**Concern 5: Oscillation detection (S3) triggers too late.**

S3 detects oscillation by comparing round N to round N-1. But with only 3 rounds, the engine needs to oscillate twice before S3 halts it — and by then, round 3 has already been built and evaluated wastefully. In a 3-round run, S3 can only trigger at round 3, meaning it never has enough run-time to intervene effectively.

Concrete scenario: v1 has a dark theme. v2 switches to light. v3 switches back to dark. S3 detects the oscillation at v3, logs a halt. But the run is already at max rounds anyway. S3 provided zero value.

**Impact:** Low for 3-round runs; medium for 5-round runs. S3's design implicitly assumes longer runs to be useful.

**Mitigation:** In 3-round runs, S3 should compare v3 to BOTH v1 and v2, not just v2. In 5-round runs, S3 should check a sliding window of 3 rounds, not 2. The current 2-round comparison window is structurally inadequate for the minimum run length.

---

**Concern 6: Composite score masking.**

The weighted average formula can hide critical failures. A build with 0/10 on Intent Alignment still produces a composite score of ~7.5/10 if all other criteria score 10/10. The engine would then report "IMPROVED" when the build fundamentally failed at its primary purpose.

Concrete scenario: One-liner is "make a beauty website representing horses." The engine builds a generic lifestyle blog with no horse content. Intent Alignment: 1/10. Everything else: 9/10. Composite: ~7.7/10. The engine declares this "strong" and may not even rewrite in the next round because the score is high.

**Impact:** High. Intent Alignment has a 25% weight, which is not enough to force failure when that criterion is catastrophically bad.

**Mitigation:** Add a minimum threshold rule: if any criterion scores ≤ 2/10, the composite is automatically capped at 5/10, regardless of other scores. This prevents a category-zero failure from being masked by excellence elsewhere. Also consider making Intent Alignment a hard minimum — if it falls below 5/10, the round is flagged as a failure regardless of composite.

---

**Concern 7: Chrome dependency creates a silent degradation path.**

The architecture says "screenshots are non-optional" and "code review cannot assess visual quality." But it also acknowledges Chrome may fail mid-run. The SELF_IMPROVE.md apparently handles degraded operation, but the spec doesn't specify what "degraded" means for scoring. If Visual Quality (20% weight) and Aesthetic Impact (up to 10%) are scored by code review alone when Chrome fails, the scores are systematically biased — and the engine won't know it.

Concrete scenario: Chrome fails after v1's screenshot. v2 and v3 are evaluated by code review only. Visual Quality scores trend upward because the engine is rewarding CSS improvements it can read — not visual improvements a human would see. The run completes with a "IMPROVED" verdict, but the improvement was never actually visually verified.

**Impact:** High. This is the worst kind of failure — silent, confident, and wrong. The run looks successful but the evaluation is compromised.

**Mitigation:** If Chrome is unavailable for ANY round after round 1 (where a baseline visual exists), the engine must log a degraded-evaluation warning in PROMPT_EVOLUTION.md and mark all subsequent visual scores as "CODE-INFERRED (unverified)". The final verdict should be "UNVERIFIABLE — Chrome required for valid evaluation" rather than a clean IMPROVED/PLATEAUED. Do not allow a degraded run to produce a clean verdict.

---

**Concern 8: Context window exhaustion is not addressed.**

With 3 rounds of builds, evaluations, and prompt files, plus the protocol files themselves, a run can accumulate significant context. By round 3, the engine may be operating near context limits, causing it to truncate or skip reading earlier evaluation files. This would corrupt the comparison baseline.

Concrete scenario: By round 3, the context window is 80% full. The engine skips reading eval-v1.md to stay within limits. Its G1 alignment check references only original.md (which is short) and eval-v2.md. The v1→v3 trajectory comparison in the final PROMPT_EVOLUTION.md is fabricated from partial memory.

**Impact:** Medium. Probably not a problem for 3-round runs with simple builds. Becomes significant for 5-round runs with complex multi-file builds.

**Mitigation:** Protocol files should instruct the engine to maintain a summary of each evaluation's key scores as a running table in PROMPT_EVOLUTION.md. If context pressure forces truncation, the scores table is small enough to always fit. Never rely on re-reading full eval-v{N}.md files in late rounds — rely on the running summary.

---

### Guardrail Assessment

**G1 (Intent Lock):** Not operationally enforceable as written. Self-referential check with no external oracle. Requires keyword anchoring (see Concern 1). Status: WEAK.

**G2 (Max Iterations):** Mechanically enforceable. Round counting is deterministic. Status: STRONG.

**G3 (Prompt Size):** Mechanically enforceable. Word count is objective. The "compress" action is vague — the protocol should specify what to compress (boilerplate before substance). Status: ADEQUATE.

**G4 (No Feature Explosion):** Not mechanically enforceable without a frozen feature list (see Concern 3). Status: WEAK.

**G5 (No Tech Stack Drift):** Mechanically enforceable for the default HTML/CSS/JS case. Ambiguous for the "if prompt implies React, use React" escape hatch — once that determination is made, it's locked, but the initial determination is subjective. Status: ADEQUATE.

**G6 (Protect High Scores):** Depends entirely on the engine accurately identifying which elements drove each score. Self-referential. Requires a formal Protected Elements list in eval output (see Concern 4). Status: WEAK.

**G7 (Halt on Regression):** Mechanically enforceable IF scores are honest (see Concern 2 on score inflation). If scores inflate, G7 never triggers because scores never decrease. G7's effectiveness is contingent on score integrity. Status: CONTINGENT.

**G8 (Max Violations):** Mechanically enforceable. Violation counter is objective. Status: STRONG — but only useful if G1, G4, G6 violations are actually detected (which is uncertain).

**S1 (Diminishing Returns):** 0.5-point threshold is defensible but arbitrary. The "consider stopping" language is too soft — the engine will never stop early if it believes the next round can improve. Recommend making S1 a hard stop after 2 consecutive sub-0.5 improvements, not a "consider." Status: WEAK.

**S2 (Prompt Similarity):** 90% similarity threshold is reasonable but similarity measurement is undefined. Is it character-level? Token-level? Semantic? The protocol needs to specify. Status: UNDERSPECIFIED.

**S3 (Oscillation):** Structurally inadequate for minimum run length (see Concern 5). Status: WEAK.

---

### Runaway Risk Assessment

**Risk 1: Score inflation spiral.** The engine awards itself improving scores across rounds regardless of actual improvement. G7 never triggers. The run completes with an "IMPROVED" verdict that a human would dispute. This is the highest-probability runaway scenario. It doesn't look like a runaway — it looks like success.

**Risk 2: Prompt drift under G1's weak enforcement.** The engine gradually reframes the prompt across 3 rounds. By v3, the one-liner's core subject is present but recontextualized so heavily that the build no longer matches the user's intent. The engine scores it highly because it built what it rewrote the prompt to ask for, not what the user originally wanted.

**Risk 3: Constraint-prompt trap.** The engine adds so much specific detail to the prompt by v2 (specific colors, specific fonts, specific layout) that v3's build is over-constrained and actually worse than v1 — more rigid but less creative. G7 catches this only if the score drops > 1 point, but a 0.8-point drop goes unchecked. The run ends with PLATEAUED, disguising a quality regression.

**Risk 4: Chrome failure mid-run + silent degradation.** Described in Concern 7. Run appears to succeed but visual quality was never verified after round 1.

---

### Evaluation Integrity

**Can the engine trust its own evaluations? No — with major caveats.**

The core integrity problem: the evaluator and the builder are the same entity with full context of its own work and intent. This creates systematic bias in three ways:

1. **Intent bias:** The engine knows what it was trying to build and evaluates against that internal goal, not against the objective output. If it intended a warm color palette but the CSS rendered cooler than expected, it may still score color 8/10 because it "knows" the intent.

2. **Effort bias:** Having invested in a specific approach (e.g., a hero image layout), the engine is reluctant to score it harshly because that would require it to change in the next round. Low scores are self-assigned work.

3. **Memory anchoring:** When scoring v2, the engine knows v1 scored 6.5. It will tend to score v2 at 7.0-7.5 because that's "improvement." The baseline anchors all subsequent evaluations.

**The self-critique is mostly theater.** Asking the engine "what would disappoint a user?" is answered with the knowledge of what it built and why. It will identify surface-level disappointments (missing animation, bland CTA button) rather than structural ones (wrong subject matter, off-brand feel). A genuinely disappointed user wouldn't know to look for the things the engine knows to critique.

**Can it differentiate prompt improvement from lucky build?** Partially. The code review component is more consistent across rounds than the visual component. But the visual review is what provides the high-value signal, and it's the least reliable due to Chrome dependency and subjectivity. The engine cannot reliably isolate "the prompt was better" from "this particular instantiation happened to work."

---

### Edge Case Coverage

**Edge Case 1: Maximally vague prompt — "make something cool."**
The engine has no keywords to anchor G1, no subject for criteria derivation, no aesthetic direction. It will expand this to something arbitrary (probably a portfolio site or landing page) and then lock that expansion as the baseline. All subsequent rounds optimize against the engine's own interpretation, not the user's intent. Result: the run completes, looks fine, and means nothing. The engine should detect ambiguity below a minimum keyword count and warn before proceeding.

**Edge Case 2: Prompt implying complex app — "build me a real-time chat app."**
The architecture says "if prompt implies a full app, can use React + TypeScript." But a real-time chat app needs WebSockets, server-side logic, and persistent storage — none of which can be built as a static HTML file. The engine will build a static mock that looks like a chat app but has no real-time functionality. It will then evaluate this against "Intent Alignment" and likely score it 5/10, stuck in a loop where rewrites cannot fix the structural limitation. G2 halts this at round 3, but the run produces misleading output.

**Edge Case 3: Invalid HTML output.**
If a build produces malformed HTML (unclosed tags, broken encoding), the Chrome screenshot may show a broken page, a blank page, or a partial render. The engine has no fallback for this — it will evaluate a broken render as "poor visual quality" rather than flagging it as a build failure. The 5/10 visual score from a broken render then pollutes the baseline and may cause a G7 halt on the next round when the fixed build scores 7/10.

**Edge Case 4: One-liner with conflicting requirements.**
Example: "Build a minimalist website with lots of rich detail and complex animations." The engine expands this to some compromise and locks it as v1. But the conflicting constraints cannot be resolved — future rewrites will oscillate between more minimalist and more detailed, triggering S3. This is a predictable failure mode with no user-facing warning at intake.

**Edge Case 5: Run name collision.**
Two runs with similar one-liners (e.g., "horse website" and "horses website") would produce the same slug. The second run would overwrite the first. The architecture mentions slugification but doesn't specify collision handling. This is a data integrity issue.

**Edge Case 6: Context accumulated across protocol files.**
CLAUDE.md loads GUARDRAILS.md, EVALUATION.md, and SELF_IMPROVE.md at session start. These four files together with the launch prompt consume context before round 1 begins. For long protocol files, this front-loads context usage and reduces the available window for actual build and evaluation content in later rounds.

---

### Decision

**Proceed — with the following conditions before Phase 2 begins:**

**REQUIRED (blocking):**
1. **G1:** Add keyword-anchoring to the intent check. Extract core nouns/verbs from original.md at intake and verify their presence in every rewrite.
2. **G4:** Freeze a feature list at intake alongside original.md. G4 compares against the frozen list, not prose.
3. **G6:** eval-v{N}.md must include a formal "Protected Elements" list. G6 enforces this list verbatim, not from free-text reasoning.
4. **Score masking:** Add a minimum-threshold rule: if any criterion scores ≤ 2/10, composite is capped at 5/10.
5. **Chrome failure protocol:** Define what happens when Chrome is unavailable mid-run. Degraded runs must produce a qualified verdict, not a clean one.

**RECOMMENDED (non-blocking but should be addressed):**
6. **Score inflation:** Add mandatory justification paragraph for any score increase > 1.5 points between rounds.
7. **S1:** Change from "consider early stop" to "mandatory early stop after 2 consecutive sub-0.5 improvements."
8. **S3:** Expand oscillation detection window to compare vN against vN-1 AND vN-2.
9. **Context management:** Add a running scores summary table to PROMPT_EVOLUTION.md to avoid late-round context pressure on re-reading eval files.
10. **Collision handling:** Add logic to detect run-name collisions and append a suffix (e.g., `horse-website-2`) rather than overwriting.

The architecture's core design (markdown protocol files, incremental traceability, circuit-breaker guardrails) is sound for a POC. The concerns above are not fatal — they are gaps in guardrail enforcement that will cause the engine to silently pass when it should flag issues. Addressing the blocking items brings the guardrail coverage from "aspirational" to "defensible."
