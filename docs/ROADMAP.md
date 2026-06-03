# Roadmap — HL7 AI Challenge 2026

**Hard deadline: submissions close June 30, 2026.** Winners honored at the HL7 40th
Annual Plenary & WGM, September 2026. Challenge page:
<https://info.hl7.org/ai-challenge>

## Week 0 admin (immediately, in parallel with Week 1)

- [x] **Portal recon** (done 2026-06-02): actual requirements extracted from the live
      submission form — see `docs/SUBMISSION.md`. Headline: form + **≤10-page PDF with a
      mandated 3-section outline (the evaluation basis)** + **≤10-min technical video**;
      finalists do a live demo. PDF outline supersedes the "video + written description"
      assumption.
- [ ] **Intention to Submit email** → AI-challenge@hl7.org (Kombo): contact details, team
      name/participants, organization, country, brief topic description. **Required "by the
      posted dates" — dates not public, so send early.** Also use it to request the
      *published evaluation factors* referenced in the rules.
- [ ] **Team**: confirm whether this enters as a solo project or Medic/CHT-community-
      backed. Talk to Medic colleagues. *(Note: "collaboration is a judging axis" is
      unverified — not among the rules' named factors; see SUBMISSION.md correction #2.)*
- [ ] **Naming/branding check**: confirm comfort using eCHIS architecture as the
      *reference deployment target* (public information only) in submission materials.
- [ ] License decision (Apache-2.0 vs MIT) before first code commit.

## Week 1 — June 2–8 · Spike: standards skeleton end-to-end

Goal: a hardcoded card travels the full standards path.

- [ ] Docker Compose: HAPI FHIR JPA + seed *(Synthea population deliberately deferred to Week 2 — D-017)*
- [ ] Author the **SDC Questionnaire** for the sick-child (iCCM) assessment —
      the data contract everything else hangs off
- [ ] ~5 hand-authored synthetic encounter Bundles (QuestionnaireResponse +
      Observations + Patient)
- [ ] CDS Hooks service: discovery endpoint + `asha-encounter-review` hook
      returning a **hardcoded** card from prefetched FHIR context
- [ ] Milestone demo: POST an encounter → card comes back. No LLM yet.

## Week 2 — June 9–15 · The agent + the write-back

Goal: real reviews, recorded transparently.

- [ ] Guideline corpus: WHO iCCM/IMNCI chunks with stable citations
- [ ] Agent: context assembler → RAG → structured per-domain verdict
      (4 Penda-aligned error domains) → CDS Cards with citations
- [ ] Output validator: uncited rationale is dropped
- [ ] **FHIR write-back**: GuidanceResponse + DetectedIssue + Provenance
      (model id/version, prompt hash, corpus version)
- [ ] Scenario library grown to ~20 templates → ~100+ generated variants
- [ ] Milestone demo: a missed danger-sign scenario produces a red card with an
      iCCM citation, and the flag is queryable from the FHIR server afterward

## Week 3 — June 16–22 · The eval (the differentiator)

Goal: the submission's headline numbers.

- [ ] Error-injection pipeline over the scenario library (labeled errors across
      the 4 domains), ~100–200 encounter test set
- [ ] Metrics: per-domain precision/recall + false-positive rate
- [ ] **The ablation**: structured FHIR input vs flattened-prose input, same
      agent — the "structured data improves AI performance" number
- [ ] Stretch: same eval against MedGemma 4B locally (offline-tier delta)
- [ ] Prompt iteration against the eval until red-flag precision is demo-honest
- [ ] Minimal demo UI: CHW flow + supervisor flag view

## Week 4 — June 23–29 · Submission package

- [ ] Demo video: open with the human story (CHW visit → card → supervisor view),
      then the standards diagram, then the eval numbers
- [ ] Written submission / whitepaper: PROBLEM.md + ARCHITECTURE.md distilled to
      the portal's required format
- [ ] Repo cleanup: README accurate, one-command `docker compose up` reproduction
- [ ] Submit with ≥48h buffer (target: June 28)

## June 30 — **Deadline**

---

## Out of scope for the challenge window (explicitly)

- Live integration with any production CHT/eCHIS instance
- Multi-domain coverage beyond sick-child/iCCM (pregnancy danger signs = next)
- NL query agent for supervisors (post-challenge module)
- Full terminology-service integration (curated ValueSet only for now)
- Swahili/multilingual cards (note in submission as roadmap; UlizaLlama exists)

## Post-challenge direction (regardless of result)

1. Pregnancy danger-sign domain; multilingual cards
2. Conversations with the CHT community about a real integration path
   (CHT is FHIR-interoperable; Asha is exactly the kind of sidecar it could call)
3. The supervisor NL-query module (text→FHIRPath/SQL-on-FHIR over flag history)
4. Write up the eval as a short paper — the structured-vs-unstructured ablation
   at the CHW tier appears to be unpublished territory
