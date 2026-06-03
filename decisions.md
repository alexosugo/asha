# Decisions

> Append-only decision log. Every non-trivial decision gets a dated entry: context → decision → consequences. Reversals get a *new* entry superseding the old one (never edit history). Format: ADR-lite.

| ID | Date | Decision | Status |
|---|---|---|---|
| D-001 | 2026-06-02 | Build the CHW safety-net copilot (vs. other challenge ideas) | accepted |
| D-002 | 2026-06-02 | Project name: **asha** | accepted |
| D-003 | 2026-06-02 | Inference write-back: GuidanceResponse + DetectedIssue + Provenance | accepted |
| D-004 | 2026-06-02 | Synthetic data only; no PHI; no production-system access | accepted |
| D-005 | 2026-06-02 | Single care domain: sick-child / iCCM | accepted |
| D-006 | 2026-06-02 | Safety net, not oracle | accepted |
| D-007 | 2026-06-02 | CDS Hooks as the integration contract | accepted |
| D-008 | 2026-06-02 | Citation-gated rationale | accepted |
| D-009 | 2026-06-02 | Model tier is config; MedGemma-class offline tier | accepted |
| D-010 | 2026-06-02 | Docs-first; docs are pre-drafts of the submission | accepted |
| D-011 | 2026-06-02 | Service language: Python (lean) | proposed |
| D-012 | — | License (Apache-2.0 vs MIT) | open |
| D-013 | — | Solo vs. Medic/CHT-community-backed entry | open |
| D-014 | — | Repo visibility (public vs private until submission) | open |

---

## D-001 — Build the CHW safety-net copilot (2026-06-02)

**Context**: Deep research on the HL7 AI Challenge 2026 produced three ranked project ideas (safety-net copilot, NL query agent, OpenHIM-edge referral agent). Full analysis: MegaMind `wiki/queries/hl7-ai-challenge-project-ideas.md`.
**Decision**: Build idea #1 — the standards-based CHW safety net. The NL query agent survives as a post-challenge module; the referral agent's terminology-grounding idea is mined for D-003's coding layer.
**Consequences**: Everything is scoped to the June 30 deadline; differentiation rests on the equity tier + standards-native design + the eval.

## D-002 — Project name: asha (2026-06-02)

**Context**: Needed a repo/product name. Candidates: chw-safety-net, safety-net-copilot, codename.
**Decision**: **asha** — East African name (from Arabic ʿĀʾisha, "alive/living") and a deliberate nod to India's ASHA community health workers, the world's largest CHW cadre.
**Consequences**: Free narrative resonance in submission materials; check for name collisions before any public launch (D-014).

## D-003 — Write-back triple: GuidanceResponse + DetectedIssue + Provenance (2026-06-02)

**Context**: First draft used `RiskAssessment` for per-domain review verdicts. Review flagged this as off-idiom: RiskAssessment's defined FHIR scope is *prognosis* (likelihood of clinical outcomes), not review verdicts — and the judging panel includes FHIR specialists.
**Decision**: The review itself is a **`GuidanceResponse`** (Clinical Reasoning module — purpose-built for structured CDS output), referencing one **`DetectedIssue`** per flag, with **`Provenance`** carrying model id/version, prompt hash, and guideline corpus version. `RiskAssessment` is reserved for genuine prognosis estimates only.
**Consequences**: Idiomatic standards story for the judges; aligns with HL7's *AI Transparency on FHIR* direction. Verify exact element bindings against the R4 spec at implementation time.

## D-004 — Synthetic data only (2026-06-02)

**Context**: Kombo works at Medic (eCHIS/CHT). Real data access exists organizationally, but the Medic AI-automation playbook default-denies eCHIS production data, and a public challenge demo carrying PHI is a liability, not an asset.
**Decision**: All development, evals, and demos run on Synthea-generated + hand-authored synthetic encounters. eCHIS is a *reference deployment target* using public architecture information only.
**Consequences**: No consent/IRB drag inside the 4-week window; the submission says "architected for eCHIS-scale, demoed on synthetic data" — framed as a strength (deployment realism without data risk).

## D-005 — Single care domain: sick-child / iCCM (2026-06-02)

**Context**: 4-week window. Candidate domains from eCHIS care guides: sick-child (iCCM/IMNCI), pregnancy danger signs, family planning, surveillance.
**Decision**: Sick-child / iCCM only. Pregnancy danger signs is the named next domain, post-challenge.
**Consequences**: One domain with a real eval beats three without. ROADMAP's out-of-scope list is binding until submission.

## D-006 — Safety net, not oracle (2026-06-02)

**Context**: The Penda Health RCT's effective design ran the LLM as a background reviewer (green/yellow/red after documentation), never as an in-loop decision-maker — earning 100% clinician approval. Decades of CDS literature: decision support works when automatic and embedded.
**Decision**: Asha reviews completed encounters and flags concerns with protocol citations. It never diagnoses, prescribes, or blocks workflow.
**Consequences**: Clinical-safety posture is structural, not a prompt instruction; any feature drifting toward "Asha decides" gets reshaped into a flag.

## D-007 — CDS Hooks as the integration contract (2026-06-02)

**Context**: Penda's result is locked inside a bespoke EHR integration (O(n) per system). The challenge rewards demonstrating that standards make AI transferable. No public coverage of the 2025 winners describes CDS Hooks usage; judge Josh Mandel co-authored SMART/CDS ecosystem work.
**Decision**: Integration is a CDS Hooks service — discovery endpoint + custom `chw-encounter-complete` hook with FHIR prefetch; advice returns as standard CDS Cards.
**Consequences**: O(1) integration claim ("any CDS-Hooks client calls Asha unmodified") becomes the anti-Penda differentiator; demo must include the discovery endpoint to make the claim legible.

## D-008 — Citation-gated rationale (2026-06-02)

**Context**: The central published reservation about LLM CDS is confabulation with confidence. A clinical flag with a hallucinated rationale is worse than no flag.
**Decision**: Every flag's rationale must cite a guideline corpus chunk; an output validator drops uncited claims before they reach a card or write-back.
**Consequences**: RAG correctness > retrieval sophistication; corpus chunking must preserve stable, citable section IDs.

## D-009 — Model tier is config; MedGemma-class offline tier (2026-06-02)

**Context**: National CHW systems are offline-first (eCHIS: 47 county deployments, sync-based connectivity). A hosted-only design would be a lab fiction at the reference deployment target.
**Decision**: All LLM calls go through a thin provider interface. Default: hosted frontier model. Offline tier: MedGemma 4B-class local model, swapped by config. Week-3 stretch: publish the eval delta between tiers.
**Consequences**: Deployment-realism story holds; provider lock-in avoided; the interface is a hard boundary (no provider-specific code in the review pipeline).

## D-010 — Docs-first; docs are pre-drafts of the submission (2026-06-02)

**Context**: Every claim written in founding docs gets recycled into the week-4 whitepaper and video. Two overclaims were already caught and softened on review (2025-winners CDS Hooks claim → absence-of-coverage; FHIRPath-QA stat → motivation-only, verify-before-use).
**Decision**: Founding docs precede code. Claims discipline is a standing constraint (CLAUDE.md §6): never state a claim stronger than its evidence; carry caveats forward when copying between docs.
**Consequences**: Week-4 writing cost drops; submission claims are pre-hardened against expert-judge scrutiny.

## D-011 — Service language: Python (2026-06-02) — *proposed*

**Context**: `[open]` in ARCHITECTURE §3.2. Python's eval-tooling ecosystem vs TypeScript familiarity from other Vega projects.
**Decision (proposed)**: Python + FastAPI, managed with `uv`. Confirm at Week-1 spike start.
**Consequences if accepted**: pytest-based eval harness; ruff gates; matches global tooling preferences.

## D-012 — License — *open*

Apache-2.0 vs MIT. Blocks first code commit (ROADMAP Week 0). Apache-2.0 leans safer for a health-adjacent reference implementation (explicit patent grant).

## D-013 — Solo vs Medic/CHT-community-backed entry — *open*

"Collaboration" is an explicit judging axis. Requires conversations at Medic (and determines what the submission may claim about CHT alignment). Target: resolve in Week 0.

## D-014 — Repo visibility — *open*

Public repo strengthens an "Open Solution Award" story and lets the submission link working code; private-until-submission reduces scooping risk (low, given the niche). Target: resolve by end of Week 1.

## D-015 — Submission requirements recovered from the live portal form (2026-06-02)

**Context**: ROADMAP Week 0 "portal recon". The public challenge page publishes no artifact specs. The HubSpot share-link token was decoded to the form GUID (`f503f87c-d543-44ec-8d3a-b7174d0c6c7e`, portal `2167096`) and the full form definition fetched from HubSpot's render API — primary structured data, not paraphrase.
**Decision**: `docs/SUBMISSION.md` is the source of truth for submission artifacts. Headline facts: (1) three mandatory artifacts — structured form, **≤10-page PDF with a mandated 3-section outline that is explicitly "the basis for evaluation"**, **≤10-min technical (non-marketing) video**; finalists later do a deck + live demo. (2) An **Intention-to-Submit email** to AI-challenge@hl7.org is requested "by the posted dates" — dates not public → send early; it is also the channel to obtain the unpublished evaluation factors. (3) HL7 membership **not** required (form's own words; overrides a contrary paraphrase of the rules page). (4) Rules: HL7 claims no IP; no PII/PHI; named judging factors are originality, impact, HL7-standards use.
**Consequences**: The PDF outline becomes the de facto rubric — ROADMAP weeks should produce its evidence ("measurable benefits" → eval harness; "challenges HL7 could improve" → AI-Transparency-on-FHIR angle). **Correction recorded**: "collaboration is an explicit judging axis" (HANDOFF, D-013) is unverified — collaboration is not among the named factors; D-013's stakes drop until the published factors arrive. The form has a dedicated Source Code Repository field, strengthening the public-repo case in D-014.

## D-016 — License: Apache-2.0 (2026-06-02) — resolves D-012

**Context**: D-012 open; blocked first code commit. HL7 rules claim no IP over submissions, so both candidates were legally compatible.
**Decision**: Apache-2.0. Explicit patent grant suits a health-adjacent reference implementation; matches the FHIR ecosystem convention (HAPI FHIR is Apache-2.0).
**Consequences**: `LICENSE` added at repo root; first code commit unblocked. D-014 (repo visibility) remains open per its original target — decide by end of Week 1.

## D-011 — RESOLVED: Python + FastAPI confirmed (2026-06-02)

Confirmed at Week-1 spike start per the proposal's own condition. Python 3.12+, FastAPI, `uv`-managed; pytest eval harness; ruff gates.

## D-017 — Synthea seed deferred to Week 2 (2026-06-02)

**Context**: ROADMAP Week 1 names "HAPI FHIR JPA + Synthea seed". The spike's milestone (POST encounter → hardcoded card) needs only the hand-authored CHW scenario bundles; Synthea cannot model CHW visits anyway (ARCHITECTURE §3.1) — it supplies background population realism, which Week 1 doesn't exercise. Flagged by the plan review gate as a silent ROADMAP deviation; recording it makes it deliberate.
**Decision**: Week 1 seeds the Questionnaire + 5 hand-authored bundles only. Synthea population layers in Week 2 alongside the scenario-library growth.
**Consequences**: ROADMAP Week 1 box annotated; Week 2 inherits the Synthea task explicitly.
