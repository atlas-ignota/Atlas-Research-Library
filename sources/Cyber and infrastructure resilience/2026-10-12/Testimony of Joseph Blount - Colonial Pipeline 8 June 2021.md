---
type: source
kind: testimony
title: "Testimony of Joseph Blount, President and Chief Executive Officer, Colonial Pipeline Company"
author: ["Blount, Joseph"]
issued: 2021-06-08
publisher: "U.S. Senate Committee on Homeland Security and Governmental Affairs"
link: "https://www.hsgac.senate.gov/wp-content/uploads/imo/media/doc/Testimony-Blount-2021-06-08.pdf"
accessed: 2026-10-14
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared-provider compromise and cascading service failure", "Corporate cyberattack disruption and recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Testimony of Joseph Blount, President and Chief Executive Officer, Colonial Pipeline Company

**Provenance.** Five-page written Senate testimony read by the earlier parallel Colonial reader. On 2026-10-14, codex-1 re-read the written statement and added the [official published oral hearing](https://www.govinfo.gov/content/pkg/CHRG-117shrg46569/pdf/CHRG-117shrg46569.pdf), *Threats to Critical Infrastructure: Examining the Colonial Pipeline Cyberattack*, S. Hrg. 117-429 (GPO, 2022), especially the Hawley–Blount exchange at printed p.27 (physical PDF page 31). These are written and oral accounts of the same witness and event, not independent incidents. The GPO HTML version is https://www.govinfo.gov/content/pkg/CHRG-117shrg46569/html/CHRG-117shrg46569.htm.

**Who is behind it.** Colonial's CEO explains and defends his company's shutdown/recovery decisions; not independent forensics.

## Facts
- Ransomware discovered May 7 led to shutdown of the 5,500-mile system to "ensure the malware did not spread to the Operational Technology (OT) network" (p. 2). As of 2021-06-08; original executive account. ^f1
- Some lines could "continue to move product manually" (p. 3). As of 2021-06-08; original account of degraded operation. ^f2
- Blount says an employee finding the ransom note notified the "Operations Supervisor", who ordered the systemwide stop (written statement p.2, Timeline). On May 7, 2021, reported June 8; original operator account. It describes internal operational authority, rather than a prior government shutdown order. ^f3
- He says everyone from himself to field operators has "stop work authority" when system safety appears at risk (written p.2, Timeline). As of 2021-06-08; original company-policy description, not a reviewed policy instrument. ^f4
- The reported shutdown process ran from about 05:55 to 06:10 EDT: "fifteen minutes" for the 5,500-mile system (written p.2). On May 7, reported June 8; original account. This measures execution after the start of shutdown, not detection-to-decision latency. ^f5

## Views
- Blount describes shutdown as precautionary because OT penetration was uncertain and identifies an unused legacy VPN profile as the suspected entry route (pp. 2, 4). ^v1
- Asked whether shutdown was precautionary, Blount said "if there was one percent chance" of OT compromise, "it was worth shutting the pipeline system down" (oral hearing, printed p.27). As of 2021-06-08; his retrospective justification, not an estimated compromise probability or a formally documented policy threshold. No numerical confidence otherwise supplied. ^v2
- Blount says the operations team considered systemwide manual operation but thought correcting critical IT would restore service faster. He warns that personnel with historical manual experience were retiring or gone (same oral exchange, p.27). This is a management/engineering judgment, not a timed comparison of two tested recovery plans. ^v3

## Summary
Business-IT compromise stopped physical fuel transportation through an operator's containment decision. Field reporting, patrols and partial manual operation supported recovery. The written account identifies who acted: a control-centre operations supervisor, working within a company policy that gave every employee authority to stop unsafe work. Federal contacts and coordination followed; they should not be substituted for the initial internal decision-maker.

The oral exchange is especially useful for the shutdown-cost question. Even while discussing the pipeline's importance to fuel supply, Blount defended an extremely precautionary stop. His one-percent formulation is a statement about the judgment he considered justified, rather than a measured probability available that morning. Still, it is counterevidence to a simple claim that essential-service dependence necessarily prevents protective shutdown.

Fallback capacity mattered to the recovery discussion. Small portions could run manually, but the operations team's reported comparison favored fixing IT over attempting systemwide manual operation. Workforce attrition made the manual option less robust. This separates the willingness to stop from the choice of how to restore output afterward.

Library inference: operational substitutes could reduce the cost or duration of interruption, but this source does not say that having them caused Colonial to stop earlier, or that their absence would have caused it to keep running. It concerns ransomware and a pipeline, not AI. It supports investigating actual decision rights, local operating skill and fallback tests before assuming that recovery investment changes risk-taking or shutdown thresholds.

## Key numbers
- Entire 5,500-mile system stopped by 06:10 May 7; shutdown account in f1.
- Fifteen minutes from reported shutdown start to completion, approximately 05:55–06:10 EDT (f5).
- One percent in oral p.27 is rhetorical decision justification (v2), not a measured cyber-risk estimate.

## Methods and limits
No demonstrated OT infection or shared technology-provider compromise. Partial manual operation does not establish full-system manual restart capacity. The CEO is defending his organization before Congress, and the investigation was still ongoing. His account supplies a named decision chain and stated reasoning, without independent validation of the counterfactual alternatives.

## 2026-10-16 — codex-1 — gpt-6

**Provenance.** Re-read the official five-page written statement for the non-grid OT-rule chronology; existing topics retained.

- Blount dates discovery to "Friday, May 7th" (p.2,§II), before05:00EDT. As of June8,2021; original operator account. The2024 TSA NPRM says May8; that conflicts with this contemporary first-party timeline and is not used. ^f-c1-20261016-trigger

## 2026-10-17 — codex-1 — gpt-6 (Codex): shutdown timing and lost OT visibility

**Provenance.** Re-read the official five-page written testimony from fetch-source, particularly §§II,IV (pp.2–3). Original executive account defending company decisions; investigation was ongoing.

### Facts

- Shutdown began about05:55EDT and finished by06:10May7: approximately "fifteen minutes" (p.2). As reported June8,2021; original account. The interval measures physical pipeline shutdown after initiation, not detection-to-decision or verified network-isolation completion. ^c1-20261017-isolation-f1
- Some local lines resumed manual operation "within hours" (p.2). Same reporting date; original account with no exact endpoint, fraction of throughput or staffing denominator. ^c1-20261017-isolation-f2
- Employees collected/reported field information manually "while our OT was not visible" (p.3). Same date; original operator account. This directly documents lost visibility, but gives no precise start/end or attributes it solely to isolation. ^c1-20261017-isolation-f3
- Inspections involved "over 29,000 miles" driven, plus more air surveillance (p.3). Same date; original response-burden measure. It is not the length of the pipeline or a labor-cost total. ^c1-20261017-isolation-f4

### Views and limits

- Blount frames shutdown as containment under uncertainty about OT compromise (§IV). His judgment does not establish that the physical shutdown alone broke every remote command path. ^c1-20261017-isolation-v1

The visibility statement strengthens the manual-fallback account. It still leaves network boundaries, disconnection method, exact isolation latency and isolation-only losses unspecified.
