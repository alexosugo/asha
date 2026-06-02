# Week 1 spike: standards skeleton end-to-end

<!-- branch: week1-spike -->
<!-- epic: asha-26x -->
status: in-review

## Goal

A hardcoded CDS Card travels the full standards path: synthetic encounter Bundle → HAPI FHIR →
CDS Hooks request with prefetch → `asha-encounter-review` → valid CDS Card. **No LLM.**
Source of truth: `docs/ARCHITECTURE.md` §1–3, `docs/ROADMAP.md` Week 1.

## Binding constraints (CLAUDE.md)

- Synthetic data only; no PHI; no production-system access.
- Every external interface is an HL7 standard — no demo shortcuts around FHIR/CDS Hooks.
- Scope: sick-child/iCCM only. Python + FastAPI (D-011 resolved), uv-managed.
- Docstrings with doctest examples on every function/class/method; line length ≤200.
- Quality gates per work unit: `uv run pytest` (coverage ≥80%), `uv run ruff check .`, `uv run ruff format --check .`.

## Work units (beads: asha-375, asha-utg, asha-65d, asha-w2c, asha-ktb)

### WU1 — SDC Questionnaire: sick-child iCCM assessment (asha-375) — FIRST, it is the data contract
- [ ] `fhir/questionnaires/sick-child-iccm.json` — FHIR R4 SDC Questionnaire.
      Sections per WHO iCCM chart booklet structure: general danger signs (unable to drink/feed,
      vomits everything, convulsions, lethargic/unconscious), cough/fast breathing (resp rate by
      age band), diarrhoea (duration, blood in stool, dehydration signs), fever (duration, malaria
      test result), malnutrition (MUAC, oedema). Stable `linkId`s (kebab-case, documented).
- [ ] `docs/data-contract.md` — linkId table + answer value types (the contract doc).
- [ ] `tests/test_questionnaire.py` — structural assertions: resourceType, status, required
      linkIds present and unique, item types valid.
- DoD: file parses as valid R4 Questionnaire; linkIds stable/unique/documented; tests green.
- Out of scope: SNOMED bindings beyond a small curated set; SDC advanced rendering extensions.

### WU2 — Docker Compose: HAPI FHIR JPA + seed (asha-utg)
- [ ] `fhir/docker-compose.yml` — `hapiproject/hapi:latest` (R4 default), port 8080, named volume.
- [ ] `fhir/seed.py` — idempotent seeder (httpx): PUT Questionnaire + scenario Bundles by id.
- [ ] `fhir/README.md` — run instructions.
- DoD: `docker compose up -d` → `GET /fhir/metadata` returns CapabilityStatement; seed runs twice without error.
- Out of scope: Synthea population (Week 2 can layer it); OpenHIM; auth.

### WU3 — 5 synthetic encounter Bundles (asha-65d) — depends on WU1
- [ ] `scenarios/bundles/` — 5 hand-authored transaction Bundles, each: Patient (synthetic,
      Kenyan-plausible names from a fixed fictional list) + Encounter + QuestionnaireResponse
      (answers keyed to WU1 linkIds) + derived Observations (resp rate, MUAC, temp).
      Mix: 2 clean, 1 missed danger sign (convulsion reported but classified "no danger"),
      1 fast-breathing pneumonia case, 1 diarrhoea+dehydration case.
- [ ] `tests/test_bundles.py` — QR linkIds ⊆ Questionnaire linkIds; references resolve within bundle.
- DoD: all 5 POST to HAPI cleanly (verified in WU5); link-integrity tests green.

### WU4 — CDS Hooks service: discovery + hook, hardcoded card (asha-w2c)
- [ ] `service/app.py` — FastAPI app factory.
- [ ] `service/cds.py` — `GET /cds-services` (discovery: service id `asha-encounter-review`,
      hook `chw-encounter-complete` per ARCHITECTURE §2, prefetch template for
      QuestionnaireResponse + Patient) and `POST /cds-services/asha-encounter-review`
      (validate request, read prefetch, return one hardcoded `warning` card whose summary
      references the patient/encounter from context — proving context flows).
- [ ] `service/models.py` — Pydantic models for CDS Hooks request/card (the boundary validation).
- [ ] `tests/test_cds_service.py` — discovery shape, hook happy path, missing-prefetch 400/graceful path.
- DoD: discovery + card match CDS Hooks 1.1 shapes; tests green; coverage ≥80%.
- Out of scope: LLM, RAG, write-back, eval (Weeks 2–3).

### WU5 — Milestone: POST encounter → card (asha-ktb) — depends on all
- [ ] `tests/integration/test_end_to_end.py` (`@pytest.mark.integration`) — boots against live
      docker HAPI: seed → fetch QR → build hook request with prefetch → POST to service → assert card.
- [ ] Update `HANDOFF.md`, tick ROADMAP Week 1 boxes, append decisions.md entries made en route.
- DoD: end-to-end test green against the live stack; demo command documented in README.

## Execution order

WU1 → (WU2 ∥ WU4) → WU3 → WU5. Branch: `week1-spike` off master. One commit per work unit
(4-phase loop: IMPLEMENT → VALIDATE → ADVERSARIAL REVIEW → COMMIT).

## Human checkpoints

1. After WU1 — the Questionnaire is the contract; review linkId design before anything builds on it.
2. After WU5 — milestone demo before merging the spike.

## Risks

- HAPI image pull/start time on first run → mitigate: start docker early (WU2 right after WU1 authoring begins).
- CDS Hooks custom hook naming (`chw-encounter-complete`) — nonstandard hook name is allowed by spec for custom hooks; documented in data-contract.
- Doctest-everywhere rule vs JSON-heavy work units — doctests apply to Python helpers; JSON artifacts are covered by structural tests.
