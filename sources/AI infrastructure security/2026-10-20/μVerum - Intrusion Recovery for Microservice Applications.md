---
type: "source"
kind: "paper"
title: "μVerum: Intrusion Recovery for Microservice Applications"
author: ["Matos, David R.","Pardal, Miguel L.","Silva, António Rito","Correia, Miguel"]
issued: 2023
publisher: "IEEE Access"
link: "https://doi.org/10.1109/ACCESS.2023.3298113"
doi: "10.1109/access.2023.3298113"
original: "https://web.tecnico.ulisboa.pt/david.r.matos/media/files/Verum_Intrusion_Recovery_for_Microservice_Applications.pdf"
version: "Read edition shown as 2023-07-24; bibliographic issued date from bib"
accessed: "2026-10-20"
license: "Creative Commons Attribution4.0"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# μVerum: Intrusion Recovery for Microservice Applications

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/μVerum - Intrusion Recovery for Microservice Applications.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://web.tecnico.ulisboa.pt/david.r.matos/media/files/Verum_Intrusion_Recovery_for_Microservice_Applications.pdf); this is a source reading, without experimental replication.

## Who is behind it

Matos, David R.; Pardal, Miguel L.; Silva, António Rito; Correia, Miguel produced the source. The findings and limits below are attributed to this source; no independent replication was checked.

## Facts

- MTTR starts when administrator starts recovery and ends at successful execution of every PATCH method. SockShop batches 10-100 intrusions repeated 10 times; atomic recovery 5 to about 50 seconds; ordered recovery 11 to 107 seconds. Exact excerpt: "every PATCH method is successfully executed" (p.78467, SectionV-D, Mean Time to Recover). As of 2023 paper. Original prototype evaluation; all selected numbers stated in prose. ^f1
- Request latency during recovery is 1-5 seconds versus about 30 ms normally; these tests varied intrusions from 1-10 and ran concurrent workload traffic. Exact excerpt: "from 1 to 5" (p.78467, Figure7 discussion). As of 2023 paper. Original prototype evaluation; numeric prose corroborates figure. ^f2

## Views

- Authors consider recovery-time latency increase an acceptable cost of preserving availability; they assign compensation and invariants to developers and treat detection as largely orthogonal. ^v1

## Summary

μVerum logs requests across microservices and coordinates compensating operations to repair application state after malicious requests are identified. Its recovery mechanisms enforce atomicity or ordering invariants supplied by developers. In SockShop, batches of 10-100 intrusions are repeated 10 times: atomic recovery takes 5 to about 50 seconds and ordered recovery 11 to 107 seconds. MTTR begins when an administrator starts recovery and ends when every PATCH method has successfully completed. During another recovery experiment, ordinary request latency rises from about 30 ms to 1-5 seconds. Thus continuing availability can involve substantial queuing delay. The approach trusts application and recovery microservices, covers intercepted REST requests and requires provider-specific compensation for external services. The evaluation supports state-repair performance within this architecture, rather than whole-incident response time or reversibility of arbitrary external consequences.

## Methods and limits

Title/byline/funding/license, system/threat models, compensation/guidelines, V-D and Figure 7 prose.

Author prototype evaluation; no independent replication, compromised-log robustness or irreversible external-effect validation. Draft correctness experiment details were not the two sampled facts.

**Full-text handling.** Tier2 selected; CC BY4.0 first page permits full text if upgraded.

## Source and versions

- https://web.tecnico.ulisboa.pt/david.r.matos/media/files/Verum_Intrusion_Recovery_for_Microservice_Applications.pdf
