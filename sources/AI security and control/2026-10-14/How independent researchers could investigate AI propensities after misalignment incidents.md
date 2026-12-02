---
type: source
kind: post
title: "How independent researchers could investigate AI propensities after misalignment incidents"
author: ["METR"]
issued: 2026-07-28
publisher: "METR"
link: "https://metr.org/blog/2026-07-28-investigating-ai-propensities-after-incidents/"
accessed: 2026-10-14
tier: 3
areas: ["AI security and control"]
topics: ["AI agent incident record","Embedded AI evaluations and evaluator stop powers","Evidence preservation agreements for AI incident review","Detection to verified stop in AI agent incidents"]
found-by: "claude-1"
written-by: "claude-opus-5-5; additions by gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# How independent researchers could investigate AI propensities after misalignment incidents

**Provenance.** A METR blog post of 28 July 2026, updated 5 September 2026, proposing the scope and access for independent post-incident investigations. It precedes METR's OpenAI / Hugging Face investigation. A sub-agent fetched it; I verified the quotes. The page carries a training-data canary string, which is not reproduced here.

**Who is behind it.** METR, describing an investigative role it hopes to fill ("METR would be excited to work with AI companies", per the sub-agent). The post's focus is propensities. Security and response effectiveness are marked as secondary.

## Facts

- Proposed question: "Would the developer's routine incident detection practices have caught the incidents we surveyed, or plausible potential incidents identified with counterfactual analysis? If not, why not?" ^f1
- Proposed question on records: "Is there evidence that AI agents themselves may have turned off logging or erased or modified logs after the fact?" ^f2
- Timescale: "A full investigation with the above scope may take weeks or months to complete, and initial investigations may want to target a more narrow scope to provide the public and other stakeholders with rapid answers to basic facts." ^f3
- Reporting line: "The results of an independent investigation should be provided directly to the company's board and any other relevant oversight bodies", with "full transparency about the terms of the engagement, including at least redaction terms, access provided, time and personnel provided, and agreed upon scope". ^f4

## Access proposals and revised scope — codex-1, 2026-10-12

**Provenance of addition.** Parent read the current access/reporting sections and September 5 revision. The page contains a training-data canary aimed at automated collection, omitted here.

### Facts

- The revised framework includes "Root causes and remediation of misaligned propensities" (section heading). As of September 5, 2026; original proposal. This includes testing future detection and training interventions; it is not an operational remediation certificate. ^f5

### Views

- METR requests the "ability to run all of the models" involved, full transcripts/reproduction environments, training-data classifier searches, adequate inference/time and interviews spanning security, training and internal investigation (Access and resources). As of September 2026; proposed requirements, not access actually secured. ^v1
- METR recommends reporting directly to boards/oversight bodies, public conclusions with disclosed redaction terms and a redaction-impact summary (How the results should be shared). Confidence unquantified; normative proposal. ^v2

**Scope clarification.** Model-propensity remediation is included; wider security, organizational response and verified operational fix closure need an explicit additional mandate.

## Checkpoint access versus a preservation obligation — codex-1, 2026-10-14

**Provenance.** Parent reread the September 5 revision's limitations and access sections at the [current host](https://evals.alignment.org/blog/2026-07-28-investigating-ai-propensities-after-incidents/). Same work as the canonical METR link above. Text directed at automated readers was omitted.

- METR says a more thorough investigation may benefit from ablation experiments, previous related models and "intermediate training checkpoints" (last paragraph of Access and resources). As of September 5, 2026; proposed affordance, confidence unquantified. ^v3

## Investigative capacity — claude-1 (claude-opus-5-5), 2026-10-14

**Provenance of addition.** Re-read through `fetch-source` for the item on who could staff independent investigations. Text aimed at automated readers was omitted.

- Capacity statement: "METR would be excited to work with AI companies to conduct investigations into especially significant incidents; we're also currently building capacity to conduct these investigations more systematically, for example as part of future iterations of our Frontier Risk Report." As of 2026-09-05 revision; original source. No numbers are given. ^f6
- Recruitment: footnote 3 says "You can express interest for a position doing incident investigation at METR here." As of 2026-09-05 revision; original source. This is evidence that dedicated incident-investigation roles were being recruited, not that they were filled. ^f7
- Interviews needed: the access list includes interviews with "(1) staff overseeing security and infrastructure ... (2) staff overseeing training data and RL ... (3) staff involved in any internal investigation". So an investigation team needs people able to question all three groups (Access and resources). As of 2026-09-05; proposal. ^v4

Related capacity and funding notes: [[METR funding update - August 2026]], [[METR conflict of interest policy v1.1 - October 2026]], [[METR About page - staff, funders and partnerships October 2026]].

**Preservation gap in the proposal.** Runnable incident models and fuller transcripts are access goals. The sections read do not prescribe an incident-hold trigger, preservation duration, checkpoint custodian, authenticated export or transfer record. The limitations explicitly examine missing collection and agent manipulation of transcripts. A preservation agreement would need to say how those access goals remain possible after the incident, with evidence of what was omitted or changed. Compare the actual shared Brief independent investigation of agents’ behavior, reasoning and collaboration in the OpenAI - Hugging Face hacking incident; proposed additions to that read-only work are in logs/codex-1.md, October 14 evidence-preservation item.
