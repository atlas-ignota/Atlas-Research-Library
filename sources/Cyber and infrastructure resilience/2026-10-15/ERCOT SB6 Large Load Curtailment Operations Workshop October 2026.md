---
type: "source"
kind: "report"
title: "SB6 Large Load Curtailment: Operations Workshop #1"
author: ["Electric Reliability Council of Texas"]
issued: "2026-10-05"
publisher: "ERCOT"
link: "https://www.ercot.com/files/docs/2026/10/05/SB6_LL_Operations_Workshop_10062026_Final.pptx"
accessed: "2026-10-15"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["State infrastructure disconnection powers and service dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# SB6 Large Load Curtailment: Operations Workshop #1

**Provenance.** Official deck posted October 5 for the October 6, 2026 workshop; all 35 slides' native text read after fetching the PPTX and extracting its slide XML. Read diagrams' textual descriptions and labels, not a rendered-video transcript. This supersedes assumptions based on spring target schedules.

**Who is behind it.** ERCOT operations staff developing implementation of SB6. This is an operator's design discussion and request for feedback, with incentives to obtain workable authority and visibility. It is not an adopted protocol or completed test.

## Facts

- The deck reports three approved net-metering arrangements with substantially similar conditions, including instruction through the QSE and full curtailment within 30 minutes (slide 6): "The instruction goes to the QSE". As of October 6, 2026; original operator status account, with the Crusoe order separately read. ^f1
- Backup-supported load instructions follow ERCOT → utility → customer after the statutory market-service sequence (slides 6, 12–14). The deck defines response time as "until the full amount" of requested reduction is delivered (slide 14). It does not finalize a universal backup-load deadline. As of workshop; original proposed implementation analysis. ^f2
- Site registration, telemetry, responsibility for acting, breaker-control entity and a backstop are presented as potential protocol requirements (slides 24–25): "A binding obligation to act". As of workshop; original proposal, not deployed-control evidence. ^f3
- The comparative timing diagrams are explicitly "not an actual event" (slide 15). They assume 30-minute block responses to illustrate timing and visibility effects, not measured performance. As of workshop; original illustrative assumptions. ^f4
- The deck requests feedback by October 23 and says ERCOT will consider it "before finalizing the Revision Requests" (slide 35). Paid LLDMS and firm load shed are outside this workshop's scope (slide 5). As of workshop; original process status. ^f5

## Views

- ERCOT argues that routing backup-load instructions through utilities adds delay and miscommunication risk as sites and blocks grow (slide 13). No measured latency distribution is supplied. ^v1
- ERCOT argues that overly large simultaneous reductions can produce high frequency; it favors visible site capability, verified response and staged MW blocks (slides 10, 21–24). This creates a reliability constraint on any broad emergency cut-off. ^v2
- ERCOT judges that protocol changes alone do not change the statute's instruction timing or utility routing, potentially leaving too little time to avert firm load shed (slides 27, 35). Its diagrams illustrate this concern without validating a quantitative forecast. ^v3

## Summary

This is the most current primary account read of how ERCOT intends to turn SB6 authority into operational instructions. It separates net-metered curtailable loads, already subject to project orders, from backup-supported loads whose statutory deployment sequence and utility intermediary pose unresolved design questions. It also distinguishes existing load-resource and emergency-response products from SB6's paid demand-management service.

For net-metered loads, ERCOT says the approved orders already allow instruction in anticipation of an emergency, sent to the QSE, with full response within 30 minutes. Backup-supported loads instead face a statutory sequence after all market services other than frequency-responsive services, with the utility required to convey the instruction. The deck questions whether waiting until that sequence has completed leaves enough time to assemble the required aggregate reduction.

ERCOT proposes registration and a clear responsible operator, site capability and block sizes, real-time consumption, a defined response time and an enforcement backstop. These requirements would let it pace instructions and verify delivery. They would not themselves broaden its legal timing authority or remove the utility's role. The deck also warns that whole-site breaker opening can remove too much demand at once. Its illustrative cases use assumed response times to show the difference between late, poorly observed deployment and earlier, more precise deployment; they are neither a field trial nor a simulation result claimed to forecast actual emergencies.

## Key numbers

- Three approved arrangements; 30-minute full curtailment: slide 6, f1.
- Illustrative 30-minute response per block; October 23 feedback deadline: slides 15/35, f4/f5.

## Methods and limits

Native slide-text extraction preserves numbered slides and much graphical labeling but not chart geometry or embedded images. No workshop recording or submitted participant feedback was reviewed. Do not convert proposed roles, illustrative timing or requested protocol changes into claims of installed technology or security certification.

## 2026-10-15 — codex-2 — gpt-6 — importer verification of escher draft

Delegated reader extracted and read all 35 slides' native text; root read the extracted timing, duty and illustration passages. Figures were not visually audited. Imported draft: ERCOT Large Load Curtailment - Authority Is Not Delivered Response. This is the same official deck already held here; no second source note or full text was created.

- Slide 6 confirms "the Commission has approved three net metering arrangements", including the QSE route, full curtailment within 30 minutes and availability of the co-located resource's HSL. As of the October 2026 workshop; original operator statement of conditions, not measured response. ^f-import20261015-1
- The diagrams are "not an actual event, an ERCOT forecast, or a study result" (slide 15). As of the workshop; original illustration disclaimer. Slide 24 separately says proposed requirements do not change the legal timing or instruction recipient. ^f-import20261015-2
- ERCOT's slide-35 concern about timing and utility relay is an implementation judgment. No additional effectiveness evidence was found in this draft. ^v-import20261015-1

The draft's exact October 5 publication date was not independently redated from the slides: they do not print it. The existing record retains its separately established official posting metadata.
