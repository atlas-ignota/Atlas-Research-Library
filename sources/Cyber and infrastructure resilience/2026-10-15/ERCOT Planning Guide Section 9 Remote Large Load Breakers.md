---
type: "source"
kind: "standard"
title: "ERCOT Planning Guide — Section 9: Large Load Interconnection or Modification"
author: ["Electric Reliability Council of Texas"]
issued: "2026-07-11"
publisher: "ERCOT"
link: "https://www.ercot.com/files/docs/2011/04/28/09-071126.docx"
accessed: "2026-10-15"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ERCOT Planning Guide — Section 9: Large Load Interconnection or Modification

**Provenance.** Current Section 9 linked by ERCOT's October 15 planning-guide page, dated July 11, 2026. Native DOCX paragraphs read for applicability, §9.2.5 required equipment, initial/continuing operation, PCLR and withdrawal-limited networks. Found by following a technical-reference lead in PUCT's final interconnection-rule comment response. This fills an important gap left by reading the statute alone.

**Who is behind it.** ERCOT's operative planning/interconnection guide, implemented with utilities, transmission operators, QSEs and load developers. It specifies equipment configuration and prerequisites; it does not certify that every installation has passed an adversarial test. Bracketed future PCLR provisions remain conditional.

## Facts

- Standalone transmission-connected Large Load delivery points must have fault-interrupting breakers that isolate the load without interrupting associated transmission-line flows: "under the remote control of the applicable Transmission Operator (TO)" (§9.2.5(1)). As of July 11 edition, retrieved October 15, 2026; original operative equipment requirement, not an implementation box. ^f1
- Transmission-connected Large Loads co-located with a generation resource, ESR or SOG must have breakers isolating the load "without isolating any of the co-located generators"; they must be "remotely controllable at the direction of" the applicable QSE (§9.2.5(2)). As of edition; original operative equipment requirement. ^f2
- Applicability covers new Large Loads, modifications increasing aggregate peak demand by at least 75 MW, or specified changes of delivery/connection point; legacy and Batch Zero study paths have detailed qualifications (§9.2.1): "75 MW or more". This should not be collapsed into the statutory post-2025 transmission-load population. As of edition; original rule. ^f3
- Certain new/modified and Batch Zero configurations must avoid more than 1,000 MW of consequential load loss under specified P1/P7 events (§9.2.5(3)–(4)): "more than 1,000 MW". As of edition; original electrical-configuration limit, not a command pacing or attack-test result. ^f4
- The additional PCLR provisions require good telemetry and successful qualification testing, but are boxed "upon system implementation" (§9.6.1(2)–(3)). Those conditional PCLR provisions do not make the separate §9.2.5 breaker requirement pending. As of retrieved edition; original status markers. ^f5

## Views

- Library inference: ERCOT already requires a concrete remote isolation configuration in its current interconnection guide, even though SB6's firm-shed subsection does not itself use remote-switch wording and newer operational products remain unfinished. The named remote controller is the TO for standalone load or a QSE-directed pathway for co-located load, rather than an automatically inferred ERCOT-owned actuator. ^v1

## Summary

The current Planning Guide gives the most direct answer to who is supposed to hold remote control over a large data-center connection. A standalone load connected at transmission voltage must be isolatable by breakers remotely controlled by the applicable transmission operator. A co-located load must be isolatable without disconnecting its neighboring generation, using breakers remotely controllable at the QSE's direction. These are present equipment requirements in the published guide, separate from conditional additions for newer services.

This topology requirement matters for both reliability and enforceability. It calls for removing the intended demand while preserving associated transmission flows or co-located generation. A generic statement that a utility can open the entire site's interconnection may miss that required separation. It also limits the inference from Oncor's comment that complete site disconnection can remove useful generation: actual wiring and which breaker is opened determine the result, and the planning rule requires a more selective configuration.

The section does not itself authorize every conceivable use of the remote breaker, establish one universal command deadline, or describe switch-level authentication and authorization. Deployment triggers come from emergency operating rules, project-specific orders and other applicable authority. The published NOG4 firm-shed windows and the Crusoe order's response clock therefore remain separate pieces of the chain.

The guide also addresses consequential load-loss limits and additional requirements for provisional controllable resources. Some PCLR operation/testing text remains behind a system-implementation box. That pending status should not be generalized to the already operative breaker configuration. No named installation, completed remote-isolation acceptance test or malicious command was established by this source.

## Key numbers

- ≥75 MW incremental modification criterion: §9.2.1(1)(b), f3.
- 1,000 MW consequential loss limit in specified configurations/contingencies: §9.2.5(3)–(4), f4.
- §9.2.5 gives no universal seconds-to-open or curtailment response time.

## Methods and limits

Relevant original paragraphs read; no whole-guide fresh reading claimed. [Current guide landing page](https://www.ercot.com/mktrules/guides/planning/current). [PGRR115 issue record](https://www.ercot.com/mktrules/issues/PGRR115) lists approval May 15, 2025 and most sections effective December 15, 2025, but the historical redline was not read to assign every current provision its first adoption date. Current §9.2.5 is direct evidence of the operative wording; site compliance and engineering controls need separate records.
