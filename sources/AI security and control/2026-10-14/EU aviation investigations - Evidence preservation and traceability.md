---
type: source
kind: legislation
title: "Regulation (EU) No 996/2010 of the European Parliament and of the Council of 20 October 2010 on the investigation and prevention of accidents and incidents in civil aviation and repealing Directive 94/56/EC"
author: ["European Parliament", "Council of the European Union"]
issued: 2010-10-20
publisher: "Official Journal of the European Union; EUR-Lex"
link: "https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02010R0996-20240519"
report-number: "Regulation (EU) No 996/2010; consolidated 2024-05-19"
accessed: 2026-10-14
tier: 1
areas: ["AI security and control"]
topics: ["Evidence preservation agreements for AI incident review"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
license: "https://creativecommons.org/licenses/by/4.0/"
---

# EU aviation investigations: preservation and traceability

**Provenance.** Delegated reader read Articles 11–14 through EUR-Lex; parent checked original Article 12/13 text in indexed EUR-Lex results identifying the May 19, 2024 consolidation. Direct reopening was intermittently replaced by robot checks. [Initial act and amendment metadata](https://eur-lex.europa.eu/legal-content/EN/ALL/?uri=CELEX:32010R0996) establish adoption and Official Journal publication (November 12, 2010). Consolidation is a documentation tool; authentic acts are the linked Official Journal texts.

**Who is behind it.** EU legislature allocating independent safety-investigation duties and coordination with judicial authorities. Legal wording is primary evidence of duties, not evidence of compliance or an empirical claim about safety gains.

## Facts

- The territorial Member State ensures protection and "safe custody" for the period necessary for investigation; vulnerable evidence may be preserved photographically or otherwise (Article 13(1)). As of May 19, 2024 consolidation; original legal text. ^f1
- Site changes, sampling and movement before investigators arrive are restricted, with safety/rescue or express-permission routes: "express permission" (Article 13(2)). Same edition; original legal text. ^f2
- Involved persons must preserve documents, material and recordings, specifically to "prevent erasure" of recordings of conversations and alarms after flight (Article 13(3)). Same edition; original legal text. ^f3
- Concurrent judicial investigation entails investigator traceability/custody; destructive analysis requires prior judicial agreement, but a failure to obtain it within two weeks need not prevent analysis: "ensure traceability and retain custody" (Article 12(1)). Same edition; original legal text. ^f4
- Advance coordination arrangements cover evidence preservation/access and conflict resolution. Sensitive-record protections qualify disclosure: "Protection of sensitive safety information" (Articles 12(3), 14 heading). Same edition; original legal text. ^f5

## Views

No empirical assessment or prediction; the regulation states duties and procedural safeguards.

## Summary

This comparison highlights anti-erasure, change control and traceability as separate terms an AI review agreement could address. A right to request records later is less useful if ordinary deletion or urgent remediation already removed them. An agreement could identify a preservation trigger that reaches the original model version and the surrounding deployment evidence, together with records of subsequent changes. That is a proposed adaptation, not a legal obligation this aviation regulation creates for AI.

The permission distinction is particularly relevant when comparing this instrument with AI Act Article 73(6). The latter requires informing the competent authority before investigative alterations that could affect later causal evaluation. Notification should not be described as the same procedural safeguard as a permission or agreement requirement. This is a textual comparison; no claim is made that the stronger-looking procedure has produced better outcomes.

Evidence integrity and legitimate use also need to be considered together. An AI investigator might need to inspect sensitive prompts, training material or tool records while public disclosure remains restricted. Preservation should not imply publication. Equally, confidentiality should not become an unexplained barrier to checking a conclusion. A useful review agreement would describe the route from protected evidence to a substantiated finding, identify changes and gaps, and state what independent scrutiny remains possible.

## Key numbers

- Two weeks: Article 12(1) limit on waiting for judicial agreement to destructive examination; not a retention period (f4).
- Article 13 ties custody to investigation need, without a universal number of archival years (f1).

## Methods and limits

Legal-text comparison, with current-consolidation excerpts checked through official indexed text. No cryptographic scheme or full record of custody transfers is prescribed in the selected clauses. No outcome or compliance data reviewed. Full text wanted for the importer.

## Library full text — 2026-10-14

Read the library full text. Complete 22-page May 19, 2024 consolidation, obtained from the official Cellar copy under CC BY 4.0.

## 2026-10-15 — codex-2 — gpt-6: Testing accidents, notice and investigation scope

**Provenance of addition.** Parent and aviation reader read Articles 3–5 and 9 in the existing May 19, 2024 consolidated full text. This adds reporting/investigation scope to the same work; original topics retained.

### Facts

- Any involved person who knows of an accident or serious incident must "notify without delay" the competent safety-investigation authority of the State of Occurrence (Article 9(1), PDF p. 10). The authority has onward notification duties (Article 9(2)). Original consolidated legal text, read October 15, 2026. ^f6
- Each Member State maintains a permanent safety investigation authority operating "without external interference" (Article 4(1), pp. 5–6), functionally independent of certification and other aviation regulators and potentially conflicting entities (Article 4(2)). Original May 2024 text. ^f7
- Article 5(1)–(2) mandates investigation for relevant accidents/serious incidents involving aircraft covered by Regulation 2018/1139; Article 5(4) permits investigation of other aircraft/events when safety lessons are expected. Article 5(5) allows specified lower-mass or uncertified-UAS cases without fatalities/serious injuries not to be investigated, considering expected lessons: "not to initiate a safety investigation" (p. 7). These are investigation-scope provisions, not a general test-stage notification exemption. Original May 2024 text. ^f8

### Views and library inference

- Reader inference: keep the duty to notify separate from a body's decision whether and how deeply to investigate. An AI compact can accept evaluation-event reports while prioritizing independent reviews by risk and expected learning. ^v20261015a

**Scope caveat.** EASA's general occurrence-reporting regime and certification rules follow the Basic Regulation's coverage. The [FAA-hosted EU Annex I extract](https://www.faa.gov/sites/faa.gov/files/Annex_I_aircraft_extract.pdf), Article 2(3)(d) and Annex I(1)(b), excludes certain aircraft designed/modified for research, experimental or scientific purposes and likely produced in very limited numbers. National rules/extension must be checked; absence from EASA certification scope does not itself prove absence of all national reporting duties. See [[EASA Part 21 - Safety reporting by certification applicants]] for the explicit applicant duty in the covered certification regime.
