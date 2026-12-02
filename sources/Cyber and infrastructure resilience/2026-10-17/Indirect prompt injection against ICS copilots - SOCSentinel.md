---
type: "source"
kind: "paper"
title: "Indirect Prompt Injection Against LLM Copilots in Industrial Control Systems"
author: ["Shahid, Salman","Mallavrapu, Dilip"]
issued: "2026-08-28"
publisher: "Communications in Computer and Information Science"
link: "https://doi.org/10.1007/978-981-92-5039-4_1"
doi: "10.1007/978-981-92-5039-4_1"
tier: 2
bib: "verified"
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Indirect injection against SOCSentinel: abstract-only evidence

**Provenance.** Read publisher abstract, affiliations and publication metadata; subscription chapter not obtained. Exact-title/author searches and bib found no open full-text route. Bib date is 2026-08-28 (first online); volume copyright/citation year is 2027. This note does not imply reading pp.3–21.

**Who is behind it.** University of Alabama at Birmingham authors, declaring no competing interests. They evaluate their own research-built SOC copilot, not a commercial PLC engineering assistant.

## Facts
- Abstract describes SWaT data with a "virtual programmable controller" and research copilot SOCSentinel (Abstract). Original stated setup as of 2026-08-28. ^f1
- It reports attacks "as high as 86.4%" and a defensive mean of 8.1% with about 93% utility retained (Abstract). Original author headline, same date; task counts, tool permissions and table alignment unverified. ^f2

## Views
- Shahid and Mallavrapu argue that adversarial advisories, runbooks and telemetry can redirect a copilot. They propose provenance/action/invariant gates; the abstract calls its residual rate a non-adaptive "floor". ^v1

## Summary
This adjacent study concerns industrial SOC response tooling. Abstract claims include chained retrieval/telemetry injection and simulated process effects. It does not establish PLC-code authoring, a named vendor compromise, or physical hardware impact.

## Key numbers
86.4% maximum attack rate; 8.1% defensive mean; about 93% utility (abstract only).

## Methods and limits
Full chapter and code remain unread; do not compare these headline rates directly with STBack or vendor assistants.

## 2026-10-17 — codex-2 — gpt-6: full-chapter and artifact follow-through

**Provenance.** Rechecked publisher chapter/PDF, the official [DCS-CI conference site](https://dcs-ci.github.io/), author/title searches and OpenAlex's DOI access record. The direct PDF returned Client Challenge HTML. The conference's published bundle limits its free proceedings access to registered participants; it did not supply a public manuscript. OpenAlex supplied neither an OA URL nor repository full text. No full chapter, methods or tables were recovered.

The publisher abstract's release claim is "Our code and evaluation harness are released." No artifact link was established from visible publisher references or searches for SOCSentinel/IPIndustria; similarly named unrelated repositories were not treated as the authors' work. This is an unsuccessful retrieval observation as of 2026-10-17, not evidence that the artifact does not exist. The note remains abstract-only; expanded adaptive-attack analysis and measured-impact methodology remain unread. ^c2recheck-access
