# Architecture

> Design doc — pre-implementation. Every component below is scoped to be buildable
> in the 4-week HL7 AI Challenge window (see [ROADMAP.md](ROADMAP.md)). Decisions
> marked **[open]** are not yet final.

## 1. System overview

```
┌─────────────────────────────────────────────────────────────────┐
│  CHW App (CHT-shaped, simulated for demo)                       │
│  Household visit → assessment form completed                    │
└──────────────────────┬──────────────────────────────────────────┘
                       │ ① Encounter as FHIR R4 Bundle:
                       │    QuestionnaireResponse (SDC), Patient,
                       │    Observations, Conditions, ServiceRequest
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│  FHIR Server (HAPI FHIR JPA, Docker)                            │
│  seeded with Synthea + hand-authored CHW scenarios              │
└──────────────────────┬──────────────────────────────────────────┘
                       │ ② CDS Hooks trigger on encounter
                       │    completion, with FHIR prefetch
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│  Asha Safety-Net Service                                        │
│  ┌──────────────┐  ┌───────────────┐  ┌──────────────────────┐  │
│  │ FHIR context │→ │ Guideline RAG │→ │ Structured review    │  │
│  │ assembler    │  │ (WHO iCCM /   │  │ across 4 error       │  │
│  │ (selective   │  │ IMCI corpus)  │  │ domains → verdict    │  │
│  │ retrieval)   │  │               │  │ per domain           │  │
│  └──────────────┘  └───────────────┘  └──────────────────────┘  │
│  Model tier (config): hosted frontier ⇄ on-device MedGemma 4B   │
└──────────┬──────────────────────────────────┬───────────────────┘
           │ ③ CDS Cards:                     │ ④ FHIR write-back:
           │   🟢 / 🟡 / 🔴 + rationale        │   GuidanceResponse +
           │   + protocol citation            │   DetectedIssue
           ▼                                  ▼   + Provenance
┌────────────────────┐            ┌──────────────────────────────┐
│ CHW sees card      │            │ Auditable inference record:  │
│ before closing     │            │ model id+version, prompt     │
│ the visit          │            │ hash, corpus version, time   │
└────────────────────┘            └──────────────────────────────┘
```

## 2. Standards mapping (the load-bearing claim)

| # | Interface | Standard | Notes |
|---|---|---|---|
| ① | Encounter capture | **FHIR R4** Bundle; **SDC** `Questionnaire`/`QuestionnaireResponse` | The sick-child assessment is authored as an SDC Questionnaire — the data contract everything hangs off |
| ② | Trigger | **CDS Hooks** — custom hook `chw-encounter-complete` (pattern of `encounter-discharge`) with prefetch templates | Discovery endpoint advertises the service; any CDS-Hooks client can call it |
| ③ | Advice | **CDS Cards** (summary, detail, indicator `info`/`warning`/`critical`, source, links) | Indicator maps to green/yellow/red; `source.url` cites the guideline passage |
| ④ | Inference record | **FHIR `GuidanceResponse`** (the review itself — the Clinical Reasoning resource purpose-built for structured CDS output) + **`DetectedIssue`** (one per flagged problem, referenced from the GuidanceResponse) + **`Provenance`** | Provenance.agent carries model name/version; `Provenance.entity` references prompt-template hash + guideline corpus version. `RiskAssessment` reserved for cases where Asha genuinely estimates a clinical risk (its defined FHIR scope is prognosis, not review verdicts). Aligned with HL7's *AI Transparency on FHIR* PSS |
| — | Terminology | CodeableConcepts bound to ICD-10 / SNOMED CT where licensing permits | **[open]** start with ICD-10 + a small curated ValueSet; full terminology-service integration is stretch |

**Deliberately demonstrated pair**: CDS Hooks (no 2025 challenge winner used it) +
Provenance write-back (HL7's newest AI direction). Standards-in, standards-out.

## 3. Components

### 3.1 FHIR server
- **HAPI FHIR JPA starter** via Docker Compose. Boring on purpose.
- Seeded with: Synthea-generated patient population (demographics, histories) +
  hand-authored CHW encounter scenarios layered on top (Synthea doesn't model
  CHW visits; we author ~20 scenario templates and generate variations).

### 3.2 Safety-net agent service
- **[open]** Python (FastAPI) or TypeScript (Fastify/Hono). Leaning Python for
  eval-tooling ecosystem. Single service, three endpoints:
  - `GET /cds-services` — CDS Hooks discovery
  - `POST /cds-services/asha-encounter-review` — the hook
  - `POST /eval/run` — eval harness entry (dev only)
- **Context assembler**: selective retrieval, never chart-dump. Pulls the
  QuestionnaireResponse + referenced Observations/Conditions + minimal patient
  context. (Lesson from LLMonFHIR / FHIR-AgentBench: selective beats exhaustive.)
- **Guideline corpus**: WHO iCCM chart booklet + IMNCI danger-sign protocols,
  chunked with section-stable citations. RAG is intentionally simple (the corpus
  is small); correctness of citation > retrieval sophistication.
- **Review prompt**: structured output — per-domain verdict across the four
  Penda-aligned error domains (history/exam, investigations, identification,
  treatment/action), each with severity, rationale, protocol citation.

### 3.3 Model tier
- Default: hosted frontier model (Claude / GPT-4o class) behind a thin provider
  interface.
- Offline tier: **MedGemma 4B** via local runtime — same interface, swapped by
  config. Week-3 stretch: run the eval against both and publish the delta.

### 3.4 Demo client
- Minimal web UI simulating the CHW flow: pick a scenario → complete the
  assessment → see the card → (supervisor view) see flag history from
  DetectedIssue queries. Legibility of the video > UI sophistication.

## 4. The eval harness (first-class component, not afterthought)

1. **Error-injected test set**: ~100–200 synthetic encounters; ~half perturbed
   with labeled errors (missed danger sign, wrong referral decision,
   protocol-violating treatment, missing follow-up).
2. **Metrics**: per-domain flag precision / recall; false-positive rate reported
   prominently (alert fatigue is the known CDS killer).
3. **The ablation**: identical agent on (a) structured FHIR Bundle vs (b) the same
   encounter flattened to prose. The measured gap is the submission's headline
   number for "structured data improves AI performance."
4. **Regression discipline**: eval runs in CI from week 2 onward; prompt changes
   land with eval deltas.

## 5. Deployment realism (eCHIS-shaped, not eCHIS-connected)

Reference deployment target: Kenya's eCHIS architecture (47 independent per-county
deployments, offline-first device sync, single OpenHIM mediator to the national HIE).
Asha's mapping:

- The safety-net service deploys **per county**, beside the existing county stack.
- In connectivity-degraded counties, review runs **at sync time** rather than
  real time — the flag still lands before supervisor review, preserving most of
  the value; the on-device tier is the longer-term answer.
- Write-backs live in the county FHIR store; national aggregation rides the
  existing analytics pipeline rather than inventing a new one.

**This project does not touch eCHIS production systems or data.** The mapping
exists to prove the architecture was designed against real national-scale
constraints, not a lab fiction.

## 6. Security & privacy posture

- Synthetic data only; no PHI anywhere in the repo, demo, or eval.
- No secrets in code; provider keys via environment.
- The provenance write-back is itself a security feature: every AI output is
  attributable and auditable.

## 7. Known risks

| Risk | Mitigation |
|---|---|
| Alert fatigue / false positives | Report FP rate honestly; tune toward high-precision red flags; yellow is allowed to be noisier |
| LLM confabulation in rationale | Rationale must cite the guideline chunk; uncited claims are dropped by the output validator |
| Scope creep (4 weeks!) | One care domain (sick-child / iCCM) done with a real eval beats three without. NL-query + full terminology service = stretch goals only |
| Demo legibility | Video shows the CHW's experience and the supervisor dashboard, not the plumbing |
