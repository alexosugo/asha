# Week 1 spike: standards skeleton end-to-end

<!-- branch: week1-spike -->
<!-- epic: asha-26x -->
status: ready-to-execute
<!-- gate: PASS (scope r1, completeness r2, feasibility r3) 2026-06-02 -->
<!-- gate-iterations: 3 -->

## Goal

A hardcoded CDS Card travels the full standards path: synthetic encounter Bundle → HAPI FHIR →
CDS Hooks request with prefetch → `asha-encounter-review` → valid CDS Card. **No LLM.**
Source of truth: `docs/ARCHITECTURE.md` §1–3, `docs/ROADMAP.md` Week 1.

## Binding constraints (CLAUDE.md)

- Synthetic data only; no PHI; no production-system access.
- Every external interface is an HL7 standard — no demo shortcuts around FHIR/CDS Hooks.
- Scope: sick-child/iCCM only. Python + FastAPI (D-011 resolved), uv-managed.
- Docstrings with doctest examples on every function/class/method; line length ≤200.
- Quality gates per work unit — ALL of WU1–WU5 (DoD "quality gates pass" means exactly these three):
  `uv run pytest` (addopts wires in `--cov=service --cov=fhir --cov-fail-under=80` and deselects
  `integration` by default — the standard command IS the gate), `uv run ruff check .`,
  `uv run ruff format --check .`.
- Test scaffolding (already in pyproject.toml): `pythonpath = ["."]`, `testpaths = ["tests", "service", "fhir"]`,
  `[tool.coverage.run] source = ["service", "fhir"]` — every Python helper, including `fhir/seed.py`,
  is inside the doctest + coverage surface.

## The trigger contract — `chw-encounter-complete` (custom hook)

Custom hook per CDS Hooks 1.1 (custom hooks are spec-permitted; named after the
`encounter-discharge` pattern, ARCHITECTURE §2). Defined here and documented in
`docs/data-contract.md` (WU1 file scope):

**context** (all required, all strings):
| Field | Type | Description |
|---|---|---|
| `patientId` | id | The Patient whose encounter completed |
| `encounterId` | id | The completed Encounter |
| `questionnaireResponseId` | id | The sick-child iCCM QuestionnaireResponse |

**prefetch template** (advertised in discovery, literal keys):
```json
{
  "questionnaireResponse": "QuestionnaireResponse/{{context.questionnaireResponseId}}",
  "patient": "Patient/{{context.patientId}}"
}
```

**Error behavior (decided, not optional):** malformed request body (fails Pydantic validation) → `422`
(FastAPI default, kept); structurally valid request but required prefetch entries absent → `412 Precondition
Failed` (the spec-sanctioned response when required prefetch is unavailable and the service does not
fall back to querying `fhirServer`; this spike does not implement the fallback — recorded in data-contract.md).

## Work units (beads: asha-375, asha-utg, asha-65d, asha-w2c, asha-ktb)

### WU1 — SDC Questionnaire: sick-child iCCM assessment (asha-375) — FIRST, it is the data contract
- [ ] `fhir/questionnaires/sick-child-iccm.json` — FHIR R4 SDC Questionnaire.
      Sections per WHO iCCM chart booklet structure: general danger signs (unable to drink/feed,
      vomits everything, convulsions, lethargic/unconscious), cough/fast breathing (resp rate by
      age band), diarrhoea (duration, blood in stool, dehydration signs), fever (duration, malaria
      test result), malnutrition (MUAC, oedema). Stable `linkId`s (kebab-case, documented).
- [ ] `docs/data-contract.md` — linkId table + answer value types, PLUS the trigger contract
      (hook context fields, literal prefetch template, 422/412 error behavior — see section above).
- [ ] `tests/test_questionnaire.py` — structural assertions: resourceType, status, required
      linkIds present and unique, item types valid.
- [ ] `service/__init__.py` + `fhir/__init__.py` (empty) — establishes the coverage measurement
      surface so the per-WU coverage gate is well-defined from the first work unit (empty modules
      have no statements → no spurious 0%-coverage failure on JSON-only units).
- DoD: file parses as valid R4 Questionnaire; linkIds stable/unique/documented; tests green.
- Out of scope: SNOMED bindings beyond a small curated set; SDC advanced rendering extensions.

### WU2 — Docker Compose: HAPI FHIR JPA + seed (asha-utg)
- [ ] `fhir/docker-compose.yml` — `hapiproject/hapi` pinned to a specific version tag (NOT `:latest` —
      reproducibility for Week 4's one-command demo), R4 default, port 8080, named volume.
- [ ] `fhir/seed.py` — idempotent seeder (httpx): PUT Questionnaire + scenario Bundles by id.
      Doctests MUST be network-free (use `httpx.MockTransport`) — they execute in the unit gate.
- [ ] `tests/test_seed.py` — unit tests with mocked httpx transport (patch the transport/adapter,
      never global httpx functions): idempotent PUT logic, error surfacing on non-2xx.
- [ ] `fhir/README.md` — run instructions.
- DoD: `docker compose up -d` → `GET /fhir/metadata` returns CapabilityStatement; seed runs twice
      without error; seed.py inside coverage surface with tests green; quality gates pass.
- Out of scope: Synthea population (deliberately deferred to Week 2 — ROADMAP annotated + decisions.md
      entry; the spike's standards path needs only WU3's hand-authored CHW bundles, which Synthea
      cannot model anyway per ARCHITECTURE §3.1); OpenHIM; auth.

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
- [ ] `tests/test_cds_service.py` — discovery shape (service id, hook name, literal prefetch template),
      hook happy path (card built from prefetch context), missing-prefetch → 412, malformed body → 422.
- DoD: discovery + card match CDS Hooks 1.1 shapes; trigger contract implemented exactly as defined
      in "The trigger contract" section; all four test cases green; quality gates pass.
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
- Doctest-everywhere rule vs JSON-heavy work units — doctests apply to all Python helpers (testpaths
  now includes `fhir/`, so `seed.py` doctests execute); JSON artifacts are covered by structural tests.
