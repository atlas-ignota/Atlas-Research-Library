---
type: source
kind: report
title: "Eviction Guidance for Networks Affected by the SolarWinds and Active Directory/M365 Compromise"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: 2021-05-14
publisher: "CISA"
link: "https://www.cisa.gov/news-events/analysis-reports/ar21-134a"
report-number: "AR21-134A"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Eviction Guidance for Networks Affected by the SolarWinds and Active Directory/M365 Compromise

**Provenance.** CISA guidance read in the [American Hospital Association's reproduction](https://www.aha.org/other-cybersecurity-reports/2021-05-19-cisa-tlp-white-analysis-report-ar21-134a-eviction-guidance), including all three phases and FAQs. [Official release bulletin](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/2d934fb) confirms date and AR21-134A. Direct CISA page/PDF access failed.

**Who is behind it.** US civilian cybersecurity agency converting SolarWinds response experience into guidance. This is prescribed work, not measured compliance or a completed-eviction audit.

## Facts

- Eviction step 8 says "Rotate all the Secrets." It covers AD, service, local, non-AD and network-device identities and keys (May 2021 guidance). Original prescription. ^f1
- Step 9 requires privileged-identity remediation before "revoke all existing M365 tokens." Application permissions and federation trusts also need review. Original sequencing prescription. ^f2
- Step 11 asks whether tasks cover "all applicable systems and accounts?" It requires unfinished endpoints to be removed from communication pending completion. Original verification requirement. ^f3
- Post-eviction step 7 cites adversary "extreme patience" as a reason for monitoring after reconnection. Original agency assessment within guidance, not a reinfection count. ^f4

## Views

- CISA recommends scope by transitive identity trust, protected planning communications, coordinated eviction and explicit reporting of incomplete tasks and residual risk. Reasoning: hidden access can survive local remediation; confidence not quantified. ^v1

## Summary

**Library interpretation.** This guidance supplies a useful structure for a stop-verification exercise: define the boundary, perform the intervention, and separately verify the result. An intervention list cannot itself prove the final state. A completed task may have omitted an account; an updated endpoint may have been offline; a revoked token may be replaced by a compromised issuing authority.

The central design implication is to make the acceptance evidence correspond to the scope claimed. A system-level stop claim needs system observations. An identity-level stop claim needs checks at the services that accept the identity. A claim covering delegated or federated access needs observations across those relationships. The exercise should fail a broad completion claim when the inventory is incomplete, even if every item in the known inventory passed.

Continued monitoring adds evidence but needs an explicit detection argument. Quiet telemetry could mean successful eviction, an idle survivor, or an unobserved service. The assessment should distinguish those possibilities and state what a survivor would have to do before becoming visible.

Reporting residual risk is also operationally useful: it permits a limited restoration decision without turning uncertainty into a fictitious all-surface assurance. These are proposed applications of the guidance, not outcomes CISA measured.

## Key numbers

- Summary estimates 3–5 days of internet disconnection; a planning estimate, not a measured duration or guarantee.
- Post-eviction steps 3–4 schedule further identity work over 60 days; not a proof-of-absence waiting period.

## Methods and limits

Operational guidance, no re-compromise denominator or efficacy trial. Different versions must not be silently merged: an indexed [May 13 PDF](https://www.cisa.gov/sites/default/files/publications/AR21-133A_Remediating_Networks_Affected_by_the_SolarWinds_and_Active_Directory_M365_Compromise%20%281%29.pdf) says AR21-133A, while the May 14 bulletin says AR21-134A. This note uses the May 14 web reproduction; discrepancy unresolved.

## Full-text extraction — 2026-10-13

## Dependency and containment scope — 2026-10-16, codex-2, gpt-6

**Provenance of addition.** Read the CISA text in the existing library full text (AHA reproduction of AR21-134A), particularly Pre-Eviction steps 1–6 and Eviction step 1. This addition concerns conventional scope-enumeration methods, not measured efficacy.

- Scope starts by "identifying trust boundaries", including AD forests/domains and the enterprise assets within them (Pre-Eviction step 1). May 2021; original agency prescription. ^f5
- Credential investigation can use "a transitive mapping of all potentially compromised credentials to the systems that those credentials accessed" (Pre-Eviction step 2). May 2021; original suggested method, without a measured exhaustive-discovery test. ^f6
- Network-device review covers running configuration and "any local configurations that could be loaded at boot time" (Pre-Eviction step 4). May 2021; original prescription addressing an inactive configuration that live-flow observation alone may miss. ^f7
- The guidance explicitly recognizes endpoints "not connected 24/7 due to remote work" and suggests keeping returning systems in minimal VLANs until required changes are verified (Pre-Eviction step 5). May 2021; original prescription for intermittently connected assets. ^f8
- Cloud review includes "shared trusts or identity relationships with third-party cloud service providers" (Pre-Eviction step 6). Eviction step 1 assumes the agency already understands internal and external connections. May 2021; original scoping requirements, not an evaluated dependency-discovery algorithm. ^f9

**Limits for this item.** CISA supplies practical enumeration and verification steps across credentials, dormant configurations, intermittently connected hosts and cloud trusts. It supplies no reference dependency graph, recall/precision, scoping-duration measurement or procedure that certifies nothing was omitted. The summary's 3–5 days of disconnection remains a planning estimate, not dependency-discovery time. This bears on rapid dependency assessment and containment-scope verification in AI infrastructure security.
