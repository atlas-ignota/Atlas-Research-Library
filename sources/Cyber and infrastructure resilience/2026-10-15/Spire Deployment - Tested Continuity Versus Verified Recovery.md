---
type: source
kind: paper
title: "Deploying Intrusion-Tolerant SCADA for the Power Grid"
author: ["Babay, Amy", "Schultz, John", "Tantillo, Thomas", "Beckley, Samuel", "Jordan, Eamon", "Ruddell, Kevin", "Jordan, Kevin", "Amir, Yair"]
issued: 2019-06
publisher: "2019 49th Annual IEEE/IFIP International Conference on Dependable Systems and Networks (DSN)"
link: "http://dx.doi.org/10.1109/DSN.2019.00043"
doi: "10.1109/dsn.2019.00043"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Software-independent grid protection"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/Spire Deployment - Tested Continuity Versus Verified Recovery.md"
---

# Deploying Intrusion-Tolerant SCADA for the Power Grid

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: Author-hosted DSN2019 paper; all eight pages read.

The importer checked facts f1 and f2 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://sites.pitt.edu/~babay/pubs/DSN_2019_SCADA_Experience.pdf). Bibliography verified with the library bib helper using `10.1109/DSN.2019.00043`; identifier lookup and retraction flag succeeded.

## Who is behind it
University/vendor developers bring systems expertise and commercialization incentives. Amir discloses Spread Concepts equity (Acknowledgement).

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- During the bounded 2017 Sandia trial, attackers granted control of one replica remained "unable to disrupt" Spire. That configuration lacked automatic proactive recovery (§IV, pp.4–5). Source as of 2019-06. ^f1
- A separate 2018 deployment ran six days "without interruption" at a grid-connected, non-generating plant, controlling real breakers alongside emulated scenarios (§V, pp.5–6). Source as of 2019-06. ^f2
- Plant engineers instrumented breaker-to-display response; authors report meeting their "timing requirements" and outperforming the commercial comparator. Numerical timings are unpublished (§V, p.6). Source as of 2019-06. ^f3

## Views
Authors stress supporting protocol assumptions with end-to-end security (§VI-A). Plausible deployment lesson, not universal intrusion tolerance. ^v1

## Summary
The paper reports two bounded deployments with different configurations and adversarial-testing conditions. One survived a red team controlling a replica; another provided six days of continuity while using real breakers and emulated scenarios. Support for proactive recovery is not a count of completed, verified restores. The observations do not establish long-term availability or eradication after broader compromise.

## Key numbers and locations
- 2017 Sandia trial and 2018 six-day deployment; numerical breaker-to-display timings unpublished (§§IV–V; f 1–f 3).

## Methods and limits
Developer observations, red-team debrief and engineer measurements; no independent audit report read. The 2018 configuration supported proactive recovery, but completed restores and durations are unenumerated. Its penetration testing was restricted, unlike the earlier trial. Six-day continuity does not establish long-term reliability, clean-state verification or restoration of historical data.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f2 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015

## 2026-10-17 — codex-1 — gpt-6 (Codex): common-mode software limits

**Provenance.** Read the author-hosted 2019 paper's introduction and §§II–IV for the control-centre concentration question: https://sites.pitt.edu/~babay/pubs/DSN_2019_SCADA_Experience.pdf . Re-ran bib for DOI 10.1109/DSN.2019.00043; title/authors match, retracted false. Existing topics retained.

### Facts

- The implementation uses compile-time diversity to stop an attacker from being able to "reuse that same exploit" against all replicas (§II, p.2). Original design account as of 2019; compiler variation is not equivalent to using independent EMS vendors. ^f4
- The paper's specific experimental setup was at PNNL, with a Sandia red team, in April 2017 (§IV, pp.3–4). It used four replicas and did not yet provide automatic proactive recovery. Quote: "four SCADA master replicas" (p.3). Original experiment; this locates rather than contradicts the earlier note's shorthand Sandia-trial attribution. ^f5

### Views

- The authors warn that application-level diversity is inadequate if "all replicas run an operating system with known vulnerabilities" (§III-B, p.3). Their reasoning is that compromise below the replicated application can defeat the fault-tolerance threshold. This is a stated design limitation, not an observed nationwide failure. ^v2
