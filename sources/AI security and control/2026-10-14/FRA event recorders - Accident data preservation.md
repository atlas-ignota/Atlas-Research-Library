---
type: source
kind: legislation
title: "49 CFR 229.135 — Event recorders"
author: ["Federal Railroad Administration", "US Department of Transportation"]
issued: 2005-06-30
publisher: "Electronic Code of Federal Regulations"
link: "https://www.ecfr.gov/current/title-49/section-229.135"
report-number: "49 CFR 229.135; 70 FR 37940; amended 75 FR 2697, 2010-01-15"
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
license: "US government work; public domain"
---

# FRA event recorders: accident data preservation

**Provenance.** Delegated reader read official current eCFR; parent read the complete legal text through [Cornell LII](https://www.law.cornell.edu/cfr/text/49/229.135), including its rule-history line. Relevant provisions are (a), (e), (g); the original rule date and 2010 amendment are distinct from the access date.

**Who is behind it.** Federal rail safety regulator. This is an equipment and evidence-preservation rule, not a vendor specification or a measurement of accident-data completeness.

## Facts

- Covered trains generally require recording of the latest 48 operating hours, with exceptions and equipment conditions: "most recent 48 hours" (§229.135(a)). Current text read October 14, 2026; original regulation. ^f1
- In FRA-reportable accidents/incidents, the railroad using the locomotive preserves recorded data, subject to possibility and life/property safety: "Preserving accident data" (§229.135(e)). Same edition; original regulation. ^f2
- Railroad analysis is allowed, but the original download or an untouched exact copy must remain protected and usable only at FRA/NTSB direction: "an unanalyzed exact copy"; "secure custody" (§229.135(e)). Same edition; original regulation. ^f3
- The accident hold ends after one year unless FRA/NTSB requests the data in writing: "one (1) year" (§229.135(e)). Same edition; original regulation. ^f4
- Tampering/altering recorded data can bring civil penalties and disqualification from safety-sensitive duties under specified procedures: "tampers with or alters" (§229.135(g)). Same edition; original regulation. ^f5

## Views

No forecast or empirical efficacy claim; duties and sanctions are statutory/regulatory.

## Summary

This is the clearest analogy for preserving a master incident record while permitting analysis of working material. An AI agreement could state which export is the protected master, who holds it, how later copies are derived, and how investigator actions are distinguished from the evidence being examined. Those are proposed contractual questions, not rules this section applies to AI.

It is especially useful to separate a capture window from a preservation window. A long post-incident hold cannot restore activity overwritten before the hold began. Equally, a large rolling buffer offers little assurance if it continues to overwrite the incident during investigation. A review should ask whether an incident trigger actually suspended deletion across the relevant runtime, provider, tool and cloud records. That implementation question is not answered by the length of the stated archive.

The master-copy distinction also helps expose an integrity gap. An exact copy preserves what the download contained; it does not independently prove that the original recording captured every event or that a compromised system reported truthfully. AI investigators would need to distinguish preservation of received bytes from authentication of the underlying actions. For a claimed stop, this suggests retaining evidence from the control operation and the observed execution state as well as the agent transcript.

## Key numbers

- 48 operating hours: rolling recording requirement (§229.135(a); f1).
- One year from accident: accident-data hold, extendable by written agency request (§229.135(e); f4).

## Methods and limits

Primary legal-text comparison; does not measure compliance or establish a required hashing algorithm, multi-party custody log or perfect recorder reliability. The preservation safety qualification matters. Full text wanted for the importer.

## Library full text — 2026-10-14

Read the library full text. Complete cited provision from the October 2025 CFR edition, with neighboring sections cropped; current source-note citations remain separately dated.
