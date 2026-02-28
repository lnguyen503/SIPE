# SIPE Launch Prompts

SIPE (Self-Improving Prompt Engine) takes a one-liner idea, builds it as a website, scores the result, rewrites the prompt to fix weaknesses, and repeats — autonomously. The deliverable is `PROMPT_EVOLUTION.md`: a full traceability log showing whether AI-driven prompt refinement actually improves outputs.

## Prerequisites

Before pasting any prompt below:
1. Install the **Claude in Chrome** extension from the Chrome Web Store
2. Open Chrome and connect the extension
3. Launch Claude Code with: `claude --chrome` (not just `claude`)
4. Navigate to `D:\ai-self-improving-prompts`

> Without `--chrome`, visual evaluation is disabled and scores will be code-inferred only.

---

## One-Liners That Work Well

SIPE is optimized for visual/aesthetic prompts where subjective quality matters:

- `make a beauty website representing horses`
- `build a dark minimalist portfolio for a photographer`
- `create a landing page for a luxury candle brand`
- `design a travel blog homepage for Southeast Asia`
- `make a wellness app homepage with calming earth tones`

It also works for simple functional apps:
- `build a pomodoro timer with a clean modern UI`
- `create a recipe card app for Italian cuisine`

---

## Prompt 1 — Standard Run (3 Rounds)

```
Read CLAUDE.md first, then follow its Protocol Loading Order to read GUARDRAILS.md, EVALUATION.md, and SELF_IMPROVE.md. You are the Self-Improving Prompt Engine (SIPE).

Run SIPE on this one-liner:
> {paste your one-liner here}

Execute 3 rounds of build-evaluate-rewrite. Follow CLAUDE.md as the master protocol.
Use Chrome (--chrome) for visual evaluation. Log everything to PROMPT_EVOLUTION.md.
```

**Outputs:** `runs/{run-name}/PROMPT_EVOLUTION.md` — the full traceability log.

---

## Prompt 2 — Custom Rounds (1–5)

```
Read CLAUDE.md first, then follow its Protocol Loading Order to read GUARDRAILS.md, EVALUATION.md, and SELF_IMPROVE.md. You are the Self-Improving Prompt Engine (SIPE).

Run SIPE on this one-liner:
> {paste your one-liner here}

Max rounds: {N}

Execute up to {N} rounds of build-evaluate-rewrite. Follow CLAUDE.md as the master protocol.
Use Chrome (--chrome) for visual evaluation. Log everything to PROMPT_EVOLUTION.md.
```

**When to use custom rounds:**
- `Max rounds: 1` — Just build once and evaluate (no rewriting). Good for benchmarking.
- `Max rounds: 2` — Single improvement cycle. Fast.
- `Max rounds: 5` — Maximum depth. Use when the one-liner is complex or the initial build scores low.

---

## Where to Find Your Outputs

After a run completes:

| Artifact | Location |
|----------|----------|
| Full traceability log | `runs/{run-name}/PROMPT_EVOLUTION.md` |
| Each prompt version | `runs/{run-name}/prompts/v1.md`, `v2.md`, `v3.md` |
| Each built app | `runs/{run-name}/builds/v1/index.html` (open in browser) |
| Evaluation reports | `runs/{run-name}/evaluations/eval-v1.md` etc. |
| Screenshots | `runs/{run-name}/evaluations/screenshots/v1/desktop.png` |

The run name is slugified from your one-liner (max 30 chars). Example: "make a beauty website representing horses" → `runs/make-a-beauty-website-repres/`.
