---
type: source
kind: report
title: "Die Lage der IT-Sicherheit in Deutschland 2024"
author: ["Bundesamt für Sicherheit in der Informationstechnik"]
issued: 2024
publisher: "BSI"
link: "https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Publikationen/Lageberichte/Lagebericht2024.pdf?__blob=publicationFile"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Sinkhole custody, renewal and residual infections"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Die Lage der IT-Sicherheit in Deutschland 2024

**Provenance.** Official annual report; scoped reading of botnets, printed pp.17–18, measurement notes and publication information. Also screened the 2022 and 2023 botnet sections; their notification statistics are not §7 c order counts.

**Who is behind it.** BSI’s own monitoring report. Primary for its observation/notification process, with explicit sample and visibility limits; no independent assessment of national infections.

## Facts

- For July 2023–June 2024, BSI describes a daily average of "rund 20.650 infizierte Systeme" detected and reported to German providers (p.17, Botnetze). Original monitoring output; not 20,650 daily redirection orders or unique persons remediated. ^f1
- Its sinkholes receive and log bot communications in place of attacker control systems: "die Kommunikation von Bots entgegennehmen und protokollieren" (p.17). Providers use the records to identify customers and notify them. Original process description. ^f2
- The measurement note warns "Aussagen über Anzahlen infizierter Systeme sind daher nicht möglich" (p.18, Figure 4 methodology). The sample deliberately selects approximately 300 threatening botnets and observes only technically visible infections. Original limitation, not a national botnet census. ^f3

## Views

- BSI regards observed infection figures as a lower bound and identifies hard-coded IPs, DoH and blockchain techniques as countermeasures against classic sinkholing (p.17). This is its technical assessment of undercoverage, without a quantified missing fraction. ^v1

## Summary

The annual report helps interpret operational sinkhole statistics without conflating them with legal orders. BSI observes bot contact data on its own and external sinkholes and sends German providers records they can map to affected customers. Its daily average of roughly 20,650 detected systems describes this observation-and-notification stream during the report’s July 2023–June 2024 period.

The report explicitly limits the population it can observe. Figure 4’s methodology describes a deliberate selection of around 300 particularly threatening botnets, with only those infections visible to the sinkhole infrastructure appearing in the data. Technical and capacity limitations prevent a reliable total-infection estimate. Elsewhere the text explains that attacker use of fixed IPs, encrypted/tunnelled DNS and other command-channel techniques can defeat classic domain-based observation.

Nothing in the scoped section says every observation was created by a newly issued §7 c direction. Historical sinkholes, external feeds, repeated contacts and independent operations can all contribute to such monitoring. The appropriate record is therefore a monitoring count and notification process, alongside a separate statutory-order record when available. This distinction also applies to the earlier annual reports screened during this run.

## Key numbers

About 20,650 observed/reported systems daily, July 2023–June 2024 (p.17); deliberately selected sample of about 300 botnets (Figure 4 methodology, p.18).

## Methods and limits

No legal-order denominator, downstream delivery receipts, cleaned-device rate or causal comparison. Figure 4’s plot values were not used; text methodology and prose numbers read.
