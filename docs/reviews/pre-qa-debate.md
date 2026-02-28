## Pre-QA Debate

- Reviewer: Pre-QA Debate Agent
- Date: 2026-02-27

---

### Risk Registry

| # | File | Risk | Severity | Likelihood | Recommendation |
|---|------|------|----------|------------|----------------|
| 1 | CLAUDE.md | Protocol loading order is declared but not enforced — Claude may skip files if context is already loaded | HIGH | MEDIUM | QA should verify all 4 files are read before any initialization step runs |
| 2 | CLAUDE.md | Step 5 (features.md) is described in Run Initialization but the Main Loop says "write features.md after round=1 expand" — ordering ambiguity | HIGH | HIGH | Clarify: features.md is written once, immediately after § Expand in round 1. It must not be deferred |
| 3 | CLAUDE.md | Main Loop line: `Execute SELF_IMPROVE.md § Evaluate (write eval file, update PROMPT_EVOLUTION.md running table)` — this is the SAME as the line before it which says `Execute EVALUATION.md § Evaluate`. Are these the same step or two different steps? | HIGH | HIGH | This appears to be a duplicate instruction causing ambiguity about which file governs evaluation |
| 4 | CLAUDE.md | The `Tech Stack Decision Guide` says "locked after v1 per G5" but original.md's format (per SELF_IMPROVE.md) includes `Tech stack: {value}` in Run Metadata. Does CLAUDE.md actually write this field? It specifies the format without explicitly saying where the tech stack decision is recorded | MEDIUM | MEDIUM | QA should verify tech stack is written to original.md at intake, not just stored in memory |
| 5 | SELF_IMPROVE.md § Expand | The prompt expansion structure says "Be specific — vague style requirements produce generic builds" but gives no minimum specificity requirement. Claude may write "use warm tones" and consider it adequate | MEDIUM | HIGH | No specific enforcement mechanism exists to catch under-specified v1 prompts |
| 6 | SELF_IMPROVE.md § Build | "Source images using Chrome" — this requires Chrome to be available during BUILD, not just during EVALUATE. But the Chrome failure protocol is only documented in § Evaluate. The Build section says to use CSS placeholders if Chrome fails but has no logging requirement | MEDIUM | MEDIUM | Missing: log statement required when image sourcing is skipped at build time |
| 7 | SELF_IMPROVE.md § Evaluate | Step 2 says "Open index.html in Chrome using the `--chrome` integration" — this instruction is vague. What specific tool call or action does this represent? If the agent doesn't know HOW to take a screenshot, it may skip visual review silently | CRITICAL | HIGH | The visual review protocol does not specify the concrete tool/action for taking screenshots |
| 8 | SELF_IMPROVE.md § Round Decision | Check 5 (S3 Oscillation) says: "Return result: HALT_VIOLATIONS (uses the same halt path as G8)" — this is misleading. S3 is a soft guardrail and should NOT increment the G8 violation counter, but re-using the HALT_VIOLATIONS code path suggests it might | MEDIUM | MEDIUM | S3 halt should be documented as HALT_OSCILLATION, not HALT_VIOLATIONS, to avoid ambiguity |
| 9 | SELF_IMPROVE.md § Rewrite | Step 1 says "Do NOT re-read eval-v{N-1}.md or earlier eval files during the rewrite step." But the § Round Decision step already ran earlier in the same round, during which eval-v{N-1}.md was explicitly read for G7. This creates an impossible sequence — the agent has already read previous evals by the time rewrite begins | MEDIUM | HIGH | The anti-anchoring rule conflicts with the Round Decision's mandatory read of prior eval |
| 10 | GUARDRAILS.md | G1 enforcement requires keyword synonyms (e.g., "horses" → "equine") but provides no list or method for determining valid synonyms. Claude will make subjective synonym judgments — high potential for either over-strictness or over-leniency | HIGH | HIGH | Synonym resolution is entirely left to discretion; QA should test edge cases |
| 11 | GUARDRAILS.md | G3 compression order says "compress boilerplate first" but defines boilerplate as "redundant adjectives, repeated instructions, overly specific details." These definitions are subjective — what Claude considers boilerplate, a human may consider essential specificity | MEDIUM | MEDIUM | G3 may strip important constraints while claiming to only remove boilerplate |
| 12 | GUARDRAILS.md | G4 "quality refinement vs new feature" distinction is still partially subjective. The examples given (lightbox as refinement, blog as new feature) are clear, but edge cases like adding a CSS animation to an existing section, or adding a sticky header to existing navigation, have no ruling | MEDIUM | HIGH | G4 will produce inconsistent violations on borderline cases |
| 13 | GUARDRAILS.md | G6 enforcement says "if element is absent from draft → automatic violation — no subjective re-evaluation." But G6 only fires if the Protected Elements list from the previous eval is read correctly. If eval-v{N}.md is not read before drafting the rewrite (e.g., context pressure), G6 never fires | HIGH | MEDIUM | G6 enforcement depends on eval file being re-read at rewrite time |
| 14 | GUARDRAILS.md | G8 threshold is 3 violations per run. With G1+G3+G4+G6 all potentially triggering on a single aggressive rewrite, a run can hit G8 in round 2 with 3 simultaneous violations. The threshold may be too low for complex prompts | MEDIUM | MEDIUM | A single round of guardrail corrections could exhaust the violation budget |
| 15 | GUARDRAILS.md | S3 oscillation detection relies on "reading change log tables appended to each prompt file." But v1.md has NO change log (it's the first version). The S3 detection method breaks for the v1→v2→v3 comparison because v1 has no change log to parse | MEDIUM | HIGH | S3 cannot correctly analyze oscillation involving v1 since v1 has no change log |
| 16 | EVALUATION.md | Weight rescaling formula: "With 1 prompt-specific criterion (10%): multiply all fixed weights by 0.90" — but 6 fixed criteria × 0.90 = 90%, and 1 PS criterion = 10%, total = 100%. This is correct. However, SELF_IMPROVE.md § Expand says PS criteria may have weight "up to 25%" from the one-liner but EVALUATION.md caps each at 10% base weight. There's a conflict: the prompt says "sum of all prompt-specific criterion weights must not exceed 25%" but the formula only supports 10% per criterion × up to 3 criteria = 30%. The cap is not enforced | MEDIUM | MEDIUM | The 25% cap described in SELF_IMPROVE.md conflicts with the math in EVALUATION.md |
| 17 | EVALUATION.md | Blind Scoring Protocol says "score first, look up previous scores second" — but in practice, Claude has already seen eval-v{N-1}.md during the Round Decision step. The instruction to "not look at previous scores" is impossible to enforce since the scores are already in context | HIGH | HIGH | Blind scoring is structurally unenforceable given the evaluation sequence |
| 18 | EVALUATION.md | Score Inflation Prevention: "Revert to previous score + 0.5 maximum" — this is a self-correction. The engine decides whether its own justification is sufficient. There is no external check that the justification paragraph is actually specific, not generic | MEDIUM | HIGH | The engine can write a plausible-sounding justification and award itself the full score increase |
| 19 | LAUNCH.md | Prompt 1 says "Read all .md files in this directory" — but CLAUDE.md specifies a specific loading ORDER (GUARDRAILS first). "Read all .md files" with no order specified may cause Claude to read them in filesystem order, which could result in SELF_IMPROVE.md being read before GUARDRAILS.md | HIGH | HIGH | Launch prompt conflicts with protocol loading order requirements |
| 20 | Template | PROMPT_EVOLUTION_TEMPLATE.md has a Running Scores Summary table with fixed columns but no {Custom1}/{Custom2} prompt-specific criteria. CLAUDE.md Step 6 says to initialize the table with prompt-specific criteria, but the template doesn't show how to add them | LOW | LOW | Template is slightly inconsistent with Step 6 initialization instructions |

---

### Most Fragile Instructions

**1. CLAUDE.md § Main Loop — Duplicate Evaluate Step (Risk #3)**

The Main Loop contains what appears to be two consecutive evaluate instructions:
```
Execute EVALUATION.md § Evaluate → produces runs/{run-name}/evaluations/eval-v{round}.md
Execute SELF_IMPROVE.md § Evaluate (write eval file, update PROMPT_EVOLUTION.md running table)
```

These may be intended as one step (evaluate per EVALUATION.md, then the SELF_IMPROVE.md evaluate section handles the file-writing and table-update). OR they may be two separate calls. If Claude interprets them as two separate evaluations, it will run the evaluation twice, potentially producing two conflicting eval files or overwriting the first with different scores. This ambiguity is the most likely single source of run-breaking behavior.

**2. SELF_IMPROVE.md § Evaluate — Visual Review Method Unspecified (Risk #7)**

The instruction "Open index.html in Chrome using the `--chrome` integration" describes a desired outcome but not a specific action. In Claude Code, taking a screenshot requires a specific tool call. If the agent does not know which tool to call, or if the tool is named differently than expected, the visual review is silently skipped — and the agent may still write "AVAILABLE" in the screenshots section because it "knows" it should have taken a screenshot.

This is CRITICAL because visual evaluation is the only differentiator between a meaningful quality score and a pure code-review score. If visual review fails silently, the entire evaluation signal is degraded without any alert.

**3. GUARDRAILS.md G1 — Synonym Subjectivity (Risk #10)**

The G1 check allows keyword synonyms but provides no algorithmic boundary for what constitutes a valid synonym. "Horses" → "equine" is given as an example, but what about "horses" → "animals"? What about "horses" → "wildlife photography"? The protocol says "wildlife photography" is NOT a synonym, but the agent must make this judgment without additional context. In a v3 rewrite that has drifted far from the original, the agent will rationalize each synonym decision in favor of passing G1 — because failing G1 means incrementing the violation counter toward G8.

**4. LAUNCH.md — Unordered File Read (Risk #19)**

The launch prompt says "Read all .md files in this directory." CLAUDE.md explicitly requires a specific loading order with GUARDRAILS.md first. These two instructions conflict. An agent following the launch prompt literally may read files in any order, meaning SELF_IMPROVE.md could be partially processed before GUARDRAILS.md establishes its override authority. The window for this is small but real.

---

### Shortcuts Taken

**1. Visual review "how-to" omitted**

The protocols describe visual review as a required step but never specify the concrete mechanism. There is no instruction like "call the screenshot tool with these parameters." The protocols assume the agent knows how to take screenshots via `--chrome`. If the tool invocation syntax changed, or if the agent has never used it before, it will fail or hallucinate the step.

**2. G4 feature comparison is "enumerate and compare" without enumeration format**

G4 says to "enumerate features in the draft prompt" and compare to the frozen list. But there's no canonical definition of what constitutes a "feature" in a prose prompt. The frozen `features.md` is a bulleted list, but the draft prompt is prose. Claude must perform a semantic mapping between prose and bullets with no formal procedure for how to handle ambiguous cases.

**3. S2 similarity measurement formula is underspecified**

GUARDRAILS.md describes word-level similarity as "(intersection / max_length) × 100" — but "intersection" is ambiguous. Does "appears in both prompts" mean exact word match? Stemmed match? Counting occurrences or just presence? A word that appears 10 times in both prompts counts as 1 in the intersection set or 10? The formula doesn't say.

**4. No error handling for missing files**

The § Rewrite step says "Read: original.md, features.md, v{N}.md, eval-v{N}.md." What happens if any of these files don't exist (e.g., a failed build left no eval file)? There is no error recovery protocol. The agent will either hallucinate the missing content or silently skip the read.

**5. No explicit check that builds/v{N}/index.html actually exists before evaluation**

§ Evaluate Step 1 reads the build files. But if the build step failed or produced an incomplete build (e.g., only index.html with no styles.css), the evaluation will proceed against an incomplete artifact. There is no pre-evaluation gate that checks build completeness.

**6. Time budget enforcement is vague**

CLAUDE.md states "Max 5 minutes per build round" and "Max 20 minutes total." But Claude Code has no internal timer. The agent cannot enforce these limits and the instruction is aspirational rather than actionable. In practice the time limits will be silently exceeded or ignored.

---

### Prioritized Test Plan

**Priority 1 — Core Loop Execution**

1. Launch a 1-round run (max rounds: 1) and verify:
   - All 4 protocol files are read before initialization
   - All directories are created before any files are written
   - original.md and features.md are written with correct content
   - PROMPT_EVOLUTION.md is initialized from the template with run metadata filled in
   - v1.md is written with all 6 required sections
   - G3 word count check fires if v1.md exceeds 500 words
   - G4 baseline count is logged after features.md is created
   - A build directory is created at builds/v1/
   - index.html is written with complete content (no skeleton)
   - eval-v1.md is written with all required sections
   - Scores table in PROMPT_EVOLUTION.md is updated after evaluation

**Priority 2 — Guardrail Enforcement**

2. Test G1 violations:
   - Create a rewrite that omits one intent keyword verbatim but uses a borderline synonym
   - Verify the agent makes a deterministic ruling (not a rationalized pass)
   - Verify violation is logged in the Guardrail Violation Log table

3. Test G4 violations:
   - Create a rewrite draft that adds one clearly new feature (e.g., adds "FAQ section" not in features.md)
   - Verify the feature is stripped from the prompt and logged
   - Test a borderline case (e.g., adding CSS animation to existing gallery) and verify classification

4. Test G6 enforcement:
   - Run round 1 so eval-v1.md creates a Protected Elements list
   - Create a round 2 rewrite draft that omits one protected element
   - Verify G6 violation fires and the element is restored

5. Test G8 accumulation:
   - Stage a scenario where 3 violations occur across 2 rounds
   - Verify G8 fires and the run halts at the 3rd violation, not the 4th

**Priority 3 — Evaluation Quality**

6. Visual review availability:
   - Run with Chrome available and verify screenshots are taken and saved to correct paths
   - Simulate Chrome unavailable and verify all visual scores are marked CODE-INFERRED
   - Verify the final verdict is marked UNVERIFIABLE when any round lacked Chrome

7. Score masking:
   - Construct a build where one criterion should score ≤ 2/10 (e.g., build is completely off-topic → Intent Alignment = 1)
   - Verify composite is capped at 5.0, not the raw weighted average

8. Score inflation prevention:
   - Verify that when a score increases > 1.5 points between rounds, a justification paragraph is written
   - Verify the justification paragraph names SPECIFIC changes, not generic statements

**Priority 4 — Round Decision Logic**

9. Test S1 mandatory stop:
   - Stage a scenario where v2→v3 and v3→v4 improvements are both < 0.5 points
   - Verify S1 fires as a MANDATORY stop, not a warning

10. Test G7 regression halt:
    - Stage a scenario where round N composite drops > 1.0 from round N-1
    - Verify halt fires immediately, no rewrite attempted

11. Test S3 oscillation detection:
    - Stage v1 dark theme → v2 light theme → v3 dark theme
    - Verify the oscillation is detected at v3 and logged
    - Verify the second oscillation triggers HALT

**Priority 5 — Edge Cases**

12. Ambiguous one-liner ("make something cool"):
    - Verify the LOW KEYWORD COUNT WARNING fires if < 3 keywords can be extracted
    - Verify the run either prompts the user or proceeds with documented ambiguity

13. Run name collision:
    - Create a run, then launch the same one-liner again
    - Verify the second run creates {name}-2, not overwriting the first

14. Incomplete build artifact:
    - Manually create a builds/v1/ with only index.html (no styles.css)
    - Verify evaluation notes the missing file, not silently evaluating incomplete build

---

### Questions for Protocol Developers

**Question 1 (CLAUDE.md § Main Loop):**
Are the two consecutive "Execute § Evaluate" lines intended as one step or two? Specifically, line:
```
Execute EVALUATION.md  § Evaluate  → produces runs/{run-name}/evaluations/eval-v{round}.md
Execute SELF_IMPROVE.md § Evaluate (write eval file, update PROMPT_EVOLUTION.md running table)
```
Are these calling the same protocol from two different cross-references, or are they two sequential sub-steps with different responsibilities? If the same step, one line should be removed. If different, the distinct responsibilities must be specified.

**Question 2 (SELF_IMPROVE.md § Evaluate):**
What is the exact mechanism for taking a screenshot via `--chrome`? Is there a specific tool name the agent should call? The protocol says "Open index.html in Chrome using the `--chrome` integration" but does not specify the tool invocation. Has this been tested against a working `--chrome` session to confirm the exact command sequence?

**Question 3 (GUARDRAILS.md G1):**
The G1 correction procedure says: "If keywords still missing after one correction attempt → HALT." But the correction procedure ALSO says to add the keyword back and re-run the check. If the keyword is still missing after adding it (which would be a very rare failure), what does HALT mean in this context — HALT_VIOLATIONS or an unconditional stop that bypasses G8? The halt type is unspecified.

**Question 4 (GUARDRAILS.md S3):**
S3 says "Return result: HALT_VIOLATIONS (uses the same halt path as G8)." Does this mean S3 increments the violation counter? The GUARDRAILS.md soft guardrails introduction says "Soft guardrails log warnings but do NOT increment the violation counter." S3 contradicts this by using the HALT_VIOLATIONS code path. Is this intentional?

**Question 5 (EVALUATION.md — Blind Scoring Protocol):**
The Blind Scoring Protocol says "score first, look up previous scores second." But by the time evaluation begins, the agent has already read eval-v{N-1}.md during the § Round Decision step from the previous round. The previous round's scores are already in context. Is the Blind Scoring Protocol intended to be a structural constraint (don't re-read eval files before scoring) or a psychological heuristic that is known to be imperfect? If structural, the Round Decision step must not read full eval files — it should rely only on the Running Scores Summary table.

**Question 6 (SELF_IMPROVE.md § Rewrite Step 1):**
The rewrite step says "Do NOT re-read eval-v{N-1}.md or earlier eval files." But it also says "Read: eval-v{N}.md — scores, weaknesses, Protected Elements list." The instruction is to not read N-1 but to read N. However, evaluating bias requires comparing N to N-1, which the Round Decision step already did using the scores table. Is this instruction designed to prevent the agent from re-anchoring to N-1's specific language and scores? If yes, this should be stated explicitly so QA can verify the behavior.

**Question 7 (LAUNCH.md):**
Does the launch prompt "Read all .md files in this directory" reliably trigger the CLAUDE.md loading order? Or is it possible for Claude to read files alphabetically (CLAUDE.md → EVALUATION.md → GUARDRAILS.md → LAUNCH.md → SELF_IMPROVE.md), which would mean EVALUATION.md is read before GUARDRAILS.md? The launch prompt should be explicit: "Read CLAUDE.md first, which will tell you which files to read next and in what order."

**Question 8 (SELF_IMPROVE.md § Build — Image Sourcing):**
Image sourcing requires Chrome during the BUILD step. But the Chrome failure protocol is only documented for the EVALUATE step. If Chrome fails during image sourcing (build step), the fallback is "use CSS gradient placeholders." Does this degrade the Visual Quality score for that round even though the Chrome failure was at build time, not evaluation time? How should the eval report account for builds that have placeholder images due to build-time Chrome failure?

---

### Verdict

The protocol suite is well-structured and the architecture review addressed the most critical design concerns (G1 keyword anchoring, G4 frozen feature list, G6 formal protected elements list, score masking). However, QA should prioritize the following before declaring the protocol functional:

1. **Resolve the Main Loop double-evaluate ambiguity** — this is a run-breaking defect, not a quality concern
2. **Clarify the visual review screenshot mechanism** — silent failure of visual review invalidates the evaluation signal
3. **Test G8 accumulation math** — a single round with G1+G4+G6 violations simultaneously hits the 3-violation limit, which may be unintentionally aggressive
4. **Verify launch prompt triggers correct loading order** — the LAUNCH.md prompt may not enforce CLAUDE.md's required file-read sequence
