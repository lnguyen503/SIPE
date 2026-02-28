# Scope — Self-Improving Prompt Engine (SIPE)

## MVP Features (v1.0)

1. **One-Liner Intake** — Accept a single sentence, expand to structured prompt, freeze original
2. **Autonomous Build Cycle** — Build static sites from prompt versions using lite-mode
3. **Self-Evaluation (3 methods)** — Code review + visual screenshot review + self-critique
4. **Prompt Rewriter** — Targeted prompt improvements with change log and guardrail checks
5. **Traceability Log** — PROMPT_EVOLUTION.md with full audit trail
6. **Guardrail Enforcement** — 8 hard limits + 3 soft limits with violation handling
7. **Early Stop** — Plateau detection and diminishing returns logic
8. **Prompt-Specific Criteria** — Dynamic evaluation rubric derived from one-liner

## Deliverables

| File | Purpose |
|------|---------|
| CLAUDE.md | Master rules for the engine — orchestration protocol |
| SELF_IMPROVE.md | Self-evaluation loop, prompt rewrite protocol, round management |
| GUARDRAILS.md | All guardrail rules (G1-G8, S1-S3), violation handling, halt conditions |
| EVALUATION.md | Scoring rubric, fixed + dynamic criteria, report template, visual review protocol |
| LAUNCH.md | Launch prompts for users (standard run, custom config) |
| README.md | Setup instructions (including claude --chrome), usage guide, examples |
| templates/PROMPT_EVOLUTION_TEMPLATE.md | Template for the traceability log |
| runs/ | Directory for run outputs (empty at delivery) |
| .claude/factory-rules.md | Inherited factory rules |

## Out of Scope (v1.0)

- **No external AI calls** — Single Claude Code session, no API calls to other AIs
- **No full factory integration** — Standalone, does not invoke D:\ai-factory
- **No backend/database/auth** — Builds are static sites or simple frontend apps
- **No deployment** — Builds are local only, no Docker or CI/CD
- **No multi-user runs** — One run at a time
- **No automated Lighthouse/PageSpeed testing** — Visual evaluation via screenshots, not perf tooling
- **No image generation** — Engine may source free images from the web via Chrome, not generate them

## Future Enhancements (Post-MVP)

- Factory integration (SIPE as a pre-processor for the AI Factory)
- Multi-page site support with navigation evaluation
- Automated Lighthouse scoring as an additional evaluation method
- Configurable evaluation weights per run
- Comparison mode (run same one-liner with different max rounds)
- Export best prompt as a reusable spec file
