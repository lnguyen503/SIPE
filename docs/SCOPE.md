# Scope — Self-Improving Prompt Engine (SIPE)

## MVP Features (v1.0)

1. **One-Liner Intake** — Accept a single sentence, freeze it, expand into structured prompt v1
2. **Autonomous Build Cycle** — Build working static sites/apps from each prompt version in isolated subfolders
3. **Dual Self-Evaluation** — Code review + visual review via Chrome screenshots
4. **Self-Critique** — Structured reflection on weaknesses after each evaluation
5. **Prompt Rewriter** — Targeted prompt improvements based on evaluation scores, with change log
6. **Traceability Log (PROMPT_EVOLUTION.md)** — Complete audit trail of the entire run
7. **Guardrail Enforcement** — 8 hard limits (halt on violation) + 3 soft limits (log warning)
8. **Early Stop** — Diminishing returns detection stops the run when improvement plateaus
9. **Prompt-Specific Criteria** — Engine derives additional evaluation criteria from the user's one-liner

## Out of Scope (v1.0)

- **No external AI calls** — Single Claude Code session, no API calls to other AIs
- **No factory integration** — Standalone engine, standalone, does not invoke external AI build tools
- **No backend/database/auth** — POC builds are static sites or simple frontend apps
- **No deployment** — Builds are local only, no Docker or CI/CD
- **No multi-user runs** — One run at a time
- **No Lighthouse/PageSpeed** — Visual evaluation via screenshots, not performance tooling
- **No complex app builds** — Default to HTML+CSS+JS; React only if user's prompt implies a full app

## Deliverables

All deliverables are markdown protocol files and templates:

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Master rules that Claude Code reads on launch — orchestrates the entire engine |
| `SELF_IMPROVE.md` | Self-evaluation and prompt rewrite protocol (the core loop) |
| `GUARDRAILS.md` | All guardrail rules, enforcement logic, and violation handling |
| `EVALUATION.md` | Scoring rubric, evaluation criteria (fixed + derived), report format |
| `LAUNCH.md` | Launch prompts for users to copy-paste into Claude Code |
| `README.md` | Setup instructions, prerequisites, usage guide |
| `templates/PROMPT_EVOLUTION_TEMPLATE.md` | Template for the traceability log |

## Success Criteria

1. Composite score increases (or holds) across 3 rounds
2. PROMPT_EVOLUTION.md clearly shows WHY each change was made
3. Changes are meaningful (not just rearranging words)
4. No guardrails violated (or violations caught and handled)
5. A human reviewing all 3 builds would agree v3 > v1
