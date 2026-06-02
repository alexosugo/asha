# CLAUDE.md — Asha

## What this project is

A standards-based AI safety net for community health worker (CHW) encounters, built as an entry for the **HL7 AI Challenge 2026 (submission deadline: June 30, 2026 — hard)**. CHW encounters arrive as FHIR R4 Bundles; a CDS Hooks service triggers an LLM agent that reviews the encounter against WHO iCCM/IMNCI protocols and returns green/yellow/red CDS Cards; every AI inference is written back as FHIR `GuidanceResponse` + `DetectedIssue` + `Provenance`.

Read `docs/PROBLEM.md` and `docs/ARCHITECTURE.md` before writing any code. They are the single source of truth for the design. Do not re-derive what they already cover. `docs/ROADMAP.md` is the week-by-week plan; `decisions.md` is the running decision log — **append a dated entry for every non-trivial decision made while building**.

---

## MegaMind knowledge base

MegaMind is a persistent personal knowledge base covering AI engineering, Vega Centauri products, and Medic. The research behind this project lives there — challenge mechanics, 2025 winners, health-AI landscape, FHIR×LLM open-source survey.

When a task touches these topics, consult MegaMind before answering or implementing:

1. Read the index at `/Users/kombo/Minds & Machines/MegaMind/index.md` to find relevant pages.
2. Read those pages (under `/Users/kombo/Minds & Machines/MegaMind/wiki/`).
3. Build on what's already recorded — cite the wiki pages you used and don't re-derive what they already cover.

Key pages for this project:
- `wiki/queries/hl7-ai-challenge-project-ideas.md` — the founding research report (challenge details, landscape, ranked ideas)
- `wiki/sources/echis-architecture.md` — the reference deployment target's architecture
- `wiki/medic/synthesis/ai-automation-playbook.md` — PHI/consent rollout criteria that shaped the synthetic-data-only rule

---

## Repository orientation (planned — update as built)

```
docs/            — PROBLEM, ARCHITECTURE, ROADMAP (source of truth)
service/         — CDS Hooks service: discovery + asha-encounter-review hook
  context/       —   FHIR context assembler (selective retrieval, never chart-dump)
  guidelines/    —   WHO iCCM/IMNCI corpus, chunked with stable citations + RAG
  review/        —   agent: per-domain structured verdicts → CDS Cards
  writeback/     —   GuidanceResponse + DetectedIssue + Provenance composition
fhir/            — SDC Questionnaires, example Bundles, HAPI FHIR Docker setup
scenarios/       — synthetic encounter templates + generated variants
evals/           — error-injection pipeline, metrics, structured-vs-prose ablation
demo/            — minimal CHW-flow UI + supervisor flag view
decisions.md     — running decision log (append-only)
HANDOFF.md       — session-to-session context handoff
```

---

## Non-negotiable constraints

### Data & privacy

1. **Synthetic data only. No PHI, ever.** All encounters are Synthea-generated or hand-authored. Never connect to, copy from, or test against any production CHT/eCHIS instance or real patient data. eCHIS is a *reference deployment target* (public architecture information only).
2. **No secrets in code.** Provider keys via environment variables only. Never read `.env` files directly.

### Clinical safety posture

3. **Safety net, not oracle.** Asha never diagnoses, never prescribes, never blocks a workflow. It reviews completed encounters and flags concerns. Any feature that drifts toward "Asha tells the CHW what to do" is out of scope — reshape it as a flag + protocol citation.
4. **Citation-gated rationale.** Every flag's rationale must cite a guideline chunk. The output validator drops uncited claims. An LLM assertion without a corpus citation never reaches a card or a FHIR write-back.

### Standards discipline

5. **Every external interface is an HL7 standard.** Encounter in: FHIR R4 + SDC QuestionnaireResponse. Trigger: CDS Hooks (with prefetch). Advice out: CDS Cards. Record: `GuidanceResponse` (the review) + `DetectedIssue` (per flag) + `Provenance` (model id/version, prompt hash, corpus version). `RiskAssessment` only for genuine prognosis estimates — its FHIR scope is prognosis, not review verdicts. If a shortcut bypasses a standard interface "just for the demo," don't — the standards path *is* the product.
6. **Claims discipline.** This repo's docs feed the challenge submission. Never state a claim stronger than its evidence: vendor numbers are "vendor-reported," absence of coverage is not absence of use, and external stats are motivation-only until verified against the primary source. Carry caveats forward when copying text between docs.

### Engineering

7. **Eval-first.** The eval harness is a first-class component. From Week 2 onward, prompt or agent changes land with eval deltas. The structured-FHIR vs. flattened-prose ablation is the submission's headline number — protect its integrity (same agent, same scenarios, only the input representation varies).
8. **Scope guard.** One care domain (sick-child / iCCM) done with a real eval beats three without. The out-of-scope list in `docs/ROADMAP.md` is binding until the challenge submission ships. When tempted, append the idea to ROADMAP's post-challenge section instead.
9. **Model tier is config, not code.** All LLM calls go through a thin provider interface; hosted frontier model and on-device MedGemma-class are swapped by configuration. Never hardcode a provider into the review pipeline.

---

## Execution

- **Python, managed with `uv`. Always `uv run` for scripts, tests, linting.**
- Line length under 200 characters.
- Docstrings on every function, class, and method, with pytest-testable usage examples.
- Start with the simplest working implementation; iterate from real needs. No premature abstraction.

## Quality gates

Run before committing:

```bash
uv run pytest
uv run ruff check .
uv run ruff format --check .
```

## Testing

- pytest; mark integration tests `@pytest.mark.integration`.
- Golden scenarios live in `scenarios/`; eval runs are the regression suite for prompt changes.
- Never run tests against any production health system endpoint. There is no such endpoint configured in this repo by design.

---

## Environment variables (planned)

```
ANTHROPIC_API_KEY        — hosted model tier
OPENAI_API_KEY           — alternative hosted tier (optional)
ASHA_MODEL_TIER          — hosted | local (default: hosted)
ASHA_FHIR_BASE_URL       — HAPI FHIR base (default: http://localhost:8080/fhir)
```

## Running locally (planned)

```bash
docker compose up -d          # HAPI FHIR + seed
uv run python -m service.app  # CDS Hooks service
uv run pytest evals/ -m eval  # eval harness
```

---

## What not to build (binding until submission ships)

- Live integration with any production CHT/eCHIS instance
- Care domains beyond sick-child/iCCM
- NL query agent for supervisors
- Full terminology-service integration (curated ValueSet only)
- Multilingual cards
- Any UI beyond demo legibility

---

## Issue tracking

- Use `bd` (beads) for ALL task tracking — not markdown TODOs. Always use `--json` for programmatic use.

## metaswarm

This project uses metaswarm for multi-agent orchestration with Claude Code.

### Workflow

- **Most tasks**: `/start-task` — primes context, guides scoping, picks the right level of process
- **Complex features** (multi-file, spec-driven): describe the task with a Definition of Done, then: `Use the full metaswarm orchestration workflow.`

### Workflow enforcement (MANDATORY)

- **After brainstorming** → run the Design Review Gate before planning or implementation
- **After any plan is created** → run the Plan Review Gate (3 adversarial reviewers) before presenting
- **Execution method choice** → ALWAYS ask whether to use metaswarm orchestrated execution (thorough) or lighter execution skills (faster). Never auto-select.
- **Complex tasks (3+ files)** → `/start-task`, not EnterPlanMode
- **Subagents** → NEVER `--no-verify`, ALWAYS TDD, NEVER self-certify, STAY within file scope
- **Context recovery** → approved plans persist to `.beads/`; after compaction run `bd prime --work-type recovery`
