# HANDOFF — start here

> Context handoff from the founding session (2026-06-02, run from the MegaMind repo).
> You are picking this project up fresh inside `~/VegaCentauri/Projects/asha`.
> Read this file, then `CLAUDE.md`, then `docs/` — in that order.

## What this project is (30 seconds)

**Asha** is a standards-based AI safety net for community health worker encounters — the open-standards version of the Penda Health result (LLM safety net → 16% fewer diagnostic errors, RCT-grade, Nairobi 2025), targeted at the CHW tier. Entry for the **HL7 AI Challenge 2026**.

**Hard deadline: June 30, 2026. Today's date determines remaining runway — check it first.**

## Where this came from

The project was scoped in a deep-research session in MegaMind (the personal knowledge base). Full provenance:

- **Founding research report**: `/Users/kombo/Minds & Machines/MegaMind/wiki/queries/hl7-ai-challenge-project-ideas.md` — challenge mechanics, 2025 winners analysis, health-AI landscape, FHIR×LLM OSS survey, ranked project ideas. Asha is idea #1.
- **Reference deployment target**: `/Users/kombo/Minds & Machines/MegaMind/wiki/sources/echis-architecture.md` — Kenya's eCHIS (47 counties, ~104K CHWs, 30M people, offline-first, FHIR R4 via OpenHIM). *Reference only — never touch production systems or data.*
- The challenge research found: 2025 winners were enterprise FHIR tooling; no public coverage shows any winner using CDS Hooks; HL7's new AI Office has an active "AI Transparency on FHIR" project with no well-known reference implementation. Asha occupies that intersection.

## Current state (as of handoff)

| Artifact | Status |
|---|---|
| `README.md` | ✅ Done — pitch, standards table, design principles. **One TODO: "Why I'm building this" section is reserved for Kombo's own voice — do not ghost-write it.** |
| `docs/PROBLEM.md` | ✅ Done — evidence base, gap analysis, 4 things Asha must prove |
| `docs/ARCHITECTURE.md` | ✅ Done — full design; decisions marked `[open]` are not final |
| `docs/ROADMAP.md` | ✅ Done — week-by-week plan; Week 0 admin + Week 1 spike are next |
| `CLAUDE.md` | ✅ Done — constraints and conventions (lumi-derived template) |
| `decisions.md` | ✅ Seeded with founding decisions D-001…D-011 |
| `docs/SUBMISSION.md` | ✅ Done (2026-06-02) — actual portal requirements, recovered from the live form (see D-015) |
| Code | ❌ None yet — Week 1 spike not started |
| GitHub remote | ❌ Not created (decision pending: public repo strengthens "Open Solution" story; form has a Source Code Repository field) |
| License | ✅ Apache-2.0 (D-016, 2026-06-02) — `LICENSE` at repo root; first code commit unblocked |
| Intent-to-Submit email | 📝 Draft at `docs/intent-to-submit-draft.md` — Kombo to fill placeholders and send ASAP |

## Immediate next actions (in order)

1. **Week 0 admin** (see `docs/ROADMAP.md`):
   - ~~Portal recon~~ ✅ done — see `docs/SUBMISSION.md`. Three mandatory artifacts: form + ≤10-page PDF (mandated outline = evaluation basis) + ≤10-min technical video. Finalists do a live demo.
   - **Intention-to-Submit email** → AI-challenge@hl7.org (Kombo, ASAP): required "by the posted dates," which are not public. Also the channel to request the unpublished evaluation factors.
   - Team/collaboration decision — solo vs. Medic/CHT-community-backed. Kombo to talk to Medic colleagues. *(Caution: "collaboration is a judging axis" is unverified — not among the rules' named factors. See SUBMISSION.md correction #2.)*
   - License decision → record in `decisions.md`.
2. **Week 1 spike** (the standards skeleton, end-to-end with a hardcoded card):
   - Docker Compose: HAPI FHIR JPA + Synthea seed
   - Author the SDC Questionnaire for the sick-child (iCCM) assessment — **this is the data contract everything else hangs off; do it first**
   - ~5 hand-authored synthetic encounter Bundles
   - CDS Hooks discovery endpoint + `asha-encounter-review` hook returning a hardcoded card
   - Milestone: POST encounter → card returns. No LLM yet.

## Key constraints to hold (full list in CLAUDE.md)

- **Synthetic data only — no PHI, no production-system access, ever.**
- **Safety net, not oracle** — flags with protocol citations, never diagnoses/prescriptions.
- **Write-back triple is `GuidanceResponse` + `DetectedIssue` + `Provenance`** (not RiskAssessment — that was corrected on review; see decisions.md D-003).
- **Scope guard**: sick-child/iCCM only. ROADMAP's out-of-scope list is binding.
- **Claims discipline**: docs feed the submission; never overstate evidence. The FHIRPath-QA 27→79% stat in PROBLEM.md is motivation-only and must be verified against the paper before any submission use.

## Open questions (decide as they become blocking)

- Service language: Python (leaning, per eval ecosystem) vs TypeScript — `[open]` in ARCHITECTURE §3.2
- Terminology binding: start with ICD-10 + curated ValueSet; full terminology service is stretch
- MedGemma 4B offline-tier eval: Week-3 stretch goal, not core
- Repo visibility: public (Open Solution story) vs private until submission

## How to work in this repo

- `/start-task <description>` for any non-trivial task (metaswarm is wired; see CLAUDE.md)
- Append every non-trivial decision to `decisions.md` (dated, with context + consequences)
- Consult MegaMind (index at `/Users/kombo/Minds & Machines/MegaMind/index.md`) before re-deriving anything about agents, evals, context engineering, or this challenge
- Update *this file* at the end of any session that materially changes project state — it is the handoff chain
