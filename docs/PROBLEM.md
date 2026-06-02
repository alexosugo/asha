# The Problem

## 1. Community health workers are the front line — with the thinnest safety net

Community health workers (CHWs) are how low- and middle-income countries close the
projected 10-million health-worker shortfall. They are the first — often the only —
point of care for routine assessments, maternal and child health, and danger-sign
triage:

- Kenya's national eCHIS platform supports **~104,000 active CHWs across all 47
  counties, covering ~9.1M households / ~30M people**, running on an offline-first
  architecture with FHIR R4 integration to the national Health Information Exchange.
- The Community Health Toolkit (the open-source platform beneath eCHIS) is used by
  **41,000+ health workers across 15 countries**, with six governments scaling
  toward 350,000 CHWs.
- India's ASHA program — the project's namesake — fields **over a million** CHWs.

CHWs operate with weeks-to-months of training, protocol checklists, and periodic
supervision. Errors at this tier — a missed danger sign, an inappropriate referral
decision, treatment outside protocol — are structurally invisible until supervision
review, if then. The existing decision support is **rule-based forms logic**: useful,
but limited to the conditions its authors anticipated, and silent on everything else.

## 2. We now have causal evidence that an LLM safety net reduces clinical errors

The strongest evidence in all of applied health AI comes not from a US hospital but
from primary care in Nairobi. The **Penda Health + OpenAI "AI Consult" study**
(randomized clinician assignment, 15 clinics, 39,849 visits, Jan–Apr 2025):

- **16.0% relative reduction in diagnostic errors** (95% CI 6.9–24.2%)
- **12.7% relative reduction in treatment errors** (95% CI 6.8–18.3%)
- In red-alert visits: 31.5% (diagnostic) and 18.0% (treatment) relative reductions
- **100% of surveyed clinicians said it improved their quality of care**

Source: [arXiv 2507.16947](https://arxiv.org/html/2507.16947v1) ·
[OpenAI write-up](https://openai.com/index/ai-clinical-copilot-penda-health/)

The design that worked is instructive: the LLM ran **in the background as a safety
net** — green / yellow / red alerts after the clinician documented — never as an
oracle in the loop. Decades of CDS literature agree: decision support works when it
is automatic and embedded in the workflow, not when it is a separate destination.

Caveats we carry honestly: single health system, ~60% missingness in downstream
outcome data, author-published preprint. The effect is real enough to act on and
narrow enough to demand replication — which is part of the point of this project.

## 3. The gap: that result is locked inside a bespoke integration

Penda's AI Consult is wired directly into Penda's proprietary EHR. Reproducing it in
another health system means re-building the integration from scratch — per system,
per country. That is exactly the failure mode interoperability standards exist to
eliminate, and **a standards-based version at the community-health tier is, as far
as public evidence shows, unbuilt**:

- No public coverage of the 2025 HL7 AI Challenge winners describes CDS Hooks or
  SMART on FHIR usage — the documented winning entries were enterprise
  data-conversion and workflow tooling. (Absence of coverage, not proof of
  absence — but the lane is at minimum under-occupied.)
- The Rwanda CHW–LLM study (University of Birmingham / UGHE / PATH, protocol
  published Oct 2025) evaluates GPT-4 on CHW consultations but as record-and-upload
  research, not an embedded, standards-based service.
- The Community Health Toolkit is FHIR-interoperable but has **no clinical LLM
  capability** — its decision support is rule-based forms logic.
- HL7's new AI Office has an active *AI Transparency on FHIR* project defining how
  AI inferences should be represented in FHIR with provenance — guidance with no
  widely-known reference implementation at the community-health tier.

## 4. What Asha intends to prove

**Thesis: a clinically meaningful LLM safety net for CHW encounters can be built
where every interface is an open HL7 standard — and the structured data those
standards provide measurably improves the AI's performance.**

Concretely, Asha must demonstrate:

1. **Transferability.** The safety net attaches to any FHIR-native system via CDS
   Hooks — zero bespoke EHR integration. (The anti-Penda property.)
2. **Transparency.** Every AI inference is written back as FHIR
   `DetectedIssue`/`RiskAssessment` + `Provenance` (model, version, prompt hash,
   guideline corpus version) — a working implementation of HL7's AI-transparency
   direction, making AI-assisted care auditable and supervisable.
3. **The standards dividend, measured.** An eval on error-injected synthetic
   encounters comparing the agent's error-detection accuracy on structured FHIR
   input vs. the same encounters flattened to free text. Published query-synthesis
   research ([FHIRPath-QA](https://arxiv.org/pdf/2602.23479)) reports structure-aware
   approaches lifting accuracy 27%→79% <!-- verify citation + figures against the
   paper before any submission use --> — motivation only; Asha's own measured
   ablation is the number that matters. This is the HL7 AI Challenge's stated 2026 objective —
   *"demonstrate how structured, interoperable data improves AI performance"* —
   with a number attached.
4. **Deployment realism.** An architecture note mapping the service onto a real
   national CHW system's constraints (per-county deployment, offline-first sync,
   on-device model tier for connectivity-degraded settings) — designed against
   Kenya's eCHIS architecture as the reference deployment target.

## 5. What Asha is not

- **Not a diagnostic chatbot.** It never produces a diagnosis or prescription; it
  reviews completed encounters and flags concerns with protocol citations.
- **Not trained or demoed on patient data.** Synthetic encounters only (Synthea +
  hand-authored CHW scenarios). PHI is out of scope by construction.
- **Not a replacement for supervision.** It is an amplifier for the existing
  CHA/supervisor loop — its write-backs make supervision *more* targeted, not
  redundant.
- **Not claiming deployment evidence it doesn't have.** Asha is a
  deployment-ready reference implementation grounded in published causal evidence
  from an adjacent tier of care; live-deployment results are future work and are
  framed as such.

## 6. Who benefits

| Actor | Benefit |
|---|---|
| CHW | A second pair of eyes on every visit — before the visit is closed, not weeks later |
| Supervisor (CHA) | A queryable record of AI flags and overrides; supervision targeted at actual risk |
| Health system / MoH | Error reduction at population scale with full audit trail; no vendor lock-in |
| The HL7 / digital-health community | A reference implementation of CDS Hooks + AI-transparency-on-FHIR at the equity tier the standards were meant to reach |
