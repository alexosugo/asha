# SUBMISSION.md — HL7 AI Challenge 2026 actual requirements

> **Provenance**: Recovered 2026-06-02 by decoding the submission portal's HubSpot form definition
> (portal `2167096`, form GUID `f503f87c-d543-44ec-8d3a-b7174d0c6c7e`, fetched via
> `forms.hsforms.com/embed/v4/render-definition/`) plus the public rules page
> (https://info.hl7.org/ai-terms). Form-definition facts are primary structured data; rules-page
> facts came through a summarizing fetch and are marked *(needs verification)* where they are the
> only source. Re-verify against the live form before final submission — forms change.

## Hard requirements (three mandatory parts)

From the form's own intro text: *"Submissions include two mandatory parts: a form submission and
a video. Finalists will be invited to submit a presentation deck and make a live
presentation/demo."* The form itself additionally makes a PDF upload **required**, so in practice
there are three mandatory artifacts:

### 1. The form (structured fields)

| Field | Required | Notes |
|---|---|---|
| Project Title | ✅ | "Concise and descriptive title of your AI solution" |
| Team Name | ✅ | |
| Team Participants | ✅ | "Can be individuals or organizations" |
| Primary contact (name, email, phone, city, country) | ✅ | |
| HL7 Membership Status | ✅ | Member / Non-Member — **"Membership not required"** (form's own words) |
| Solution Summary | ✅ | "what the solution does, who it benefits, and the problem it solves" — **suggested 100–250 words** |
| Core Features and Functionalities | ✅ | **suggested 100–250 words** |
| Target Audience(s) | ✅ | free text |
| AI Capability Type | ✅ | Predictive / Generative / **Agentic** / Combination |
| AI Solution Impact Areas | ✅ | multi-select: Clinical Quality Improvement · Clinical Delivery Efficiency · Job Aids · Patient/Caregiver Experience · Financial Integrity · Population Health · Other. *"HL7 AI Challenge Team may modify your submission descriptors based upon their review of the evidence provided."* |
| Implementation Readiness | ✅ | Prototype / Pilot / Ready for Deployment / In Production |
| URL of video | ✅ | "Video should be accessible. Password protection is optional." |
| Password for video access | ❌ | |
| Supporting Documents | ❌ | "technical documentation, case studies, publications, or white papers" — treated as confidential |
| Source Code Repository | ❌ | "(GitHub, GitLab, etc.)" — a dedicated field exists, supporting the public-repo story |

All submissions must be in English. Form pages can be navigated freely before filling.

### 2. The PDF — **≤ 10 pages, and it is the evaluation basis**

Form text: *"Please upload a pdf covering the information outlined on this page. (Please note
that the discussion items on this page will serve as the basis for evaluation of your
submission). The pdf must be 10 pages or less. Pages in excess of 10 pages may not be
evaluated."*

The mandated outline (verbatim discussion items):

**Innovation & Impact**
- "Describe unique features and benefits that make your solution innovative."
- "Discuss the current and planned deployment of your solution in 'real world' settings, including scope, scale, and current status."
- "Explain the realized or anticipated impact on health or healthcare (measurable benefits for patients, clinicians, or the healthcare ecosystem)."

**Technical Solution**
- "Provide a technical overview of your solution. (e.g., approach, infrastructure, technical stack, architecture, etc. Include details that would be needed to assess cost-benefit and scalability of your solution.)"
- "Discuss which HL7 Standards are used and how, focusing on the value/benefits realized. Also include any other standards that might have been leveraged."
- "Describe the AI technologies/approaches used. (e.g., NLP, Machine Learning, Deep Learning, Predictive Analytics, Generative AI, etc.)"
- "Describe in detail any key learnings gleaned from your work."
- "Indicate challenges/obstacles you faced that could be improved by HL7."

**Contextual Factors**
- "Discuss any legal/policy implications that either affected your work, or changes to policies that were required as a result of your work."
- "What adjustments to your solution were made to address ethics/ethical use?"
- "Please describe any accommodations that were made to address security/privacy concerns."

### 3. The video — **≤ 10 minutes, technical not marketing**

*"Please provide a short video, not to exceed 10 minutes, demonstrating the solution in use and
highlighting key functional and technical components. Marketing demonstration videos are not
acceptable. Videos should focus on the key factors identified on the prior page."* (i.e., the PDF
outline above.)

## Pre-deadline action: Intention to Submit (time-sensitive, dates not public)

From the rules page: *"We request notification of Intention to Submit, via an email to
AI-challenge@hl7.org containing the following details by the posted dates"* — primary contact,
team name, team participants, organization, country of residence, brief description of the
submission topic. And: *"Submission dates will be made public via the HL7 website and are subject
to change."*

**The intent-email date is not published.** Sending it early resolves three unknowns at once:
registers intent, surfaces any pre-June-30 dates, and is the channel to request the **published
evaluation factors** (referenced in the rules but not public).

## Rules highlights *(rules page via summarizing fetch — verify before relying)*

- **IP**: "HL7 shall make no claim to the intellectual property of the AI solution, code, algorithm, or other technology components." HL7 retains a non-exclusive royalty-free license to use submission materials for promotion/education/demonstration. Participants keep all IP. → Both Apache-2.0 and MIT are compatible.
- **Data**: No PII/PHI may be submitted; HL7 provides synthetic datasets for contest use. (Asha is synthetic-only by design — aligned.)
- **Judging**: "originality, impact, use of HL7 standards, and fitness of the submission against the published evaluation factors." Panel decisions final. No cash prizes. Winners recognized at the HL7 40th Annual Plenary & WGM in September.
- **Eligibility exclusions**: HL7 board/staff/contract staff involved with challenge administration.

## Corrections to prior assumptions

1. **"Video + written description" assumption → confirmed and sharpened.** The "written description" is a hard-capped 10-page PDF with a *mandated* three-section outline. That outline is the de facto evaluation rubric and should drive what we build evidence for (notably: "measurable benefits" → the eval harness; "challenges that could be improved by HL7" → the AI-Transparency-on-FHIR angle).
2. **"Collaboration is an explicit judging axis" (HANDOFF/ROADMAP) → unverified.** The primary rules text names originality, impact, and HL7-standards use; the "published evaluation factors" are not public. Collaboration is not among the *named* factors. Do not carry the claim forward into submission materials until the published factors are obtained (via the intent email).
3. **HL7 membership is not required** — the form says so explicitly. (A summarizing fetch of the rules page suggested otherwise; the form is primary.)
4. **Finalists do a live presentation/demo** — plan for a deck + live demo as a post-submission contingency.
5. **A Source Code Repository field exists on the form** — direct evidence that a public repo is a first-class submission asset.

## Deadline

**Submissions due June 30, 2026** (confirmed on both the landing page and the form). Today's
runway: 4 weeks from 2026-06-02.
