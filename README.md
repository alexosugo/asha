# Asha — a standards-based AI safety net for community health workers

> **Asha** (from the East African name meaning *"alive / living"*; also a nod to India's [ASHA](https://en.wikipedia.org/wiki/Accredited_Social_Health_Activist) community health workers — the world's largest CHW cadre) is an LLM-powered clinical safety net for community health worker encounters, built entirely on open HL7 standards.

**Status**: Documentation / design phase. Built as an entry for the [HL7 AI Challenge 2026](https://info.hl7.org/ai-challenge) (submissions close June 30, 2026).

---

## The one-paragraph pitch

Community health workers deliver primary care to hundreds of millions of people — Kenya's eCHIS alone supports ~104,000 CHWs serving 30 million people. A 2025 randomized study at Penda Health in Nairobi proved that an LLM "safety net" reviewing clinical encounters reduces diagnostic errors by 16% and treatment errors by 13% — but it was a bespoke integration, locked to one EHR. **Asha is the open-standards version of that result, moved to the community health tier**: CHW encounters arrive as FHIR R4 Bundles, a CDS Hooks service triggers an agent that reviews the encounter against WHO community-health protocols, returns green/yellow/red CDS Cards, and writes every AI inference back to the record as FHIR resources with full provenance — implementing HL7's emerging *AI Transparency on FHIR* direction. Any FHIR-native system can adopt it without custom integration work.

## Why standards are load-bearing here (not decorative)

| Interface | HL7 standard | What it buys |
|---|---|---|
| Encounter capture | FHIR R4 + SDC `QuestionnaireResponse` | Structured input the agent reasons over — and our eval measures the accuracy gap vs. unstructured text |
| Trigger + context | CDS Hooks | O(1) integration: any CDS-Hooks-capable system calls Asha unmodified, vs. O(n) bespoke EHR integrations |
| Advice delivery | CDS Cards | Standard green/yellow/red payload — no invented schema |
| Inference record | FHIR `GuidanceResponse` + `DetectedIssue` + `Provenance` | Auditable AI: model, version, prompt hash, guideline corpus version on every flag; supervision dashboards for free |
| Coding | CodeableConcepts via terminology service | LLM findings grounded to ICD/SNOMED codes |

## Documentation

- [`docs/PROBLEM.md`](docs/PROBLEM.md) — the problem, the evidence, and why now
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — system design and standards mapping
- [`docs/ROADMAP.md`](docs/ROADMAP.md) — 4-week build plan toward the HL7 AI Challenge submission

## Design principles

1. **Safety net, not oracle.** Asha never diagnoses or prescribes. It reviews completed encounters in the background and flags only when something looks wrong — the design that earned 100% clinician approval in the Penda study.
2. **Synthetic data only.** All development and demos run on Synthea-generated and hand-authored synthetic encounters. No PHI, ever. Architected for real deployments; demoed on synthetic data.
3. **Offline-aware by design.** Model tier is configuration: hosted frontier model where bandwidth allows, on-device open model (MedGemma 4B class) where it doesn't. Matches the offline-first reality of national CHW systems.
4. **Evaluated, not vibed.** Ships with an error-injected eval harness measuring flag precision/recall per error domain, including the structured-FHIR vs. raw-text ablation.

## Why I'm building this

<!-- TODO(kombo): 3-6 sentences in your own voice — your vantage point on CHW
     systems, what you've seen at national scale, and why an open, standards-based
     safety net is the version of this that should exist. This is the one section
     that must sound like a person, not a spec. The submission video script will
     open with it. -->

## License

TBD (intended: open source — Apache-2.0 or MIT — to be decided before first code commit).
