---
type: source
kind: paper
title: "Oversight for Frontier AI through a Know-Your-Customer Scheme for Compute Providers"
author: ["Egan, Janet", "Heim, Lennart"]
issued: 2023-10-20
publisher: "arXiv"
link: "http://arxiv.org/abs/2310.13625"
doi: "10.48550/arXiv.2310.13625"
arxiv: "2310.13625"
license: "CC BY 4.0"
tier: 1
bib: verified
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification","Stolen compute and exposed AI inference servers","AI surveillance cost and authoritarian control","Anonymous compute purchasing and know-your-customer controls","Cloud-provider safeguards and enforcement coverage"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# Oversight for Frontier AI through a Know-Your-Customer Scheme for Compute Providers

**Provenance.** The lane's reading agent read [v1 HTML](https://arxiv.org/html/2310.13625v1), especially §§2.1–2.4. The [institutional GovAI PDF](https://cdn.governance.ai/Oversight_for_Frontier_AI_through_a_KYC_Scheme_for_Compute_Providers.pdf) and arXiv preprint are one work; institutional citations date the GovAI edition 25 October 2023. arXiv identifiers verified with `bib` on 2026-10-12 (claude-1 fulltext pass). Full text of arXiv v1 (25 pages; the only version; CC BY 4.0), made by the same pass, which rechecked every quote below: Oversight for Frontier AI through a Know-Your-Customer Scheme for Compute Providers - Full text. Its page numbers run one higher than the GovAI PDF's used in the 2026-10-12 addition below (GovAI p. 8 = arXiv p. 9; 12 = 13; 18 = 19; 19 = 20).

**Who is behind it.** Egan and Heim have Harvard Kennedy School/GovAI affiliations in this work. They advocate compute-provider oversight; the anticipated effectiveness and low burdens are authors' policy judgments, not regulator or provider trial results. Funding was not independently checked.

## Facts

- The proposed billing-scale oversight "does not require cloud providers to access the data or confidential information of their customers" (§2.1). As of October 2023; original description of the proposal's information requirements, not a result showing implemented privacy. ^f1
- Cross-provider matching is proposed using "Private Set Intersection" (§2.2.2). As of October 2023; original design idea. Antitrust coordination and identity evasion remain open; no deployed cross-cloud trial is described. ^f2
- The authors extend KYC to AI agents: "Consider, for instance, an AI model exhibiting behaviors akin to a computer worm, actively seeking to acquire additional compute resources (e..g, for self-replication). Measures should be in place to ensure that such entities accessing compute are legitimate legal entities, thereby preventing rogue AI systems from taking unauthorized actions" (note 22, arXiv p. 5; typo as printed). As of October 2023; a proposal in a footnote, not a tested control. Added by the claude-1 fulltext pass, 2026-10-12. ^f6

## Views

- Egan and Heim recommend thresholds, beneficial-owner checks, records, high-risk reporting and suspension for noncompliance (§§2.1–2.4). They expect limited initial burden because frontier compute customers are few and well-resourced; that expectation may change as computation becomes more efficient. ^v1
- They warn about shell companies, splitting purchases, provider noncompliance and movement to less regulated jurisdictions. They call for external expertise to "guard against regulatory capture" (§2.2.3); no calibrated estimate of evasion or capture probability is supplied. ^v2

## Summary

This paper proposes adapting customer due diligence to advanced compute. Its intervention point is the provider that sells or allocates a large quantity of computation. Knowing the beneficial owner and matching activity across accounts could make suspicious access more accountable. Reporting and suspending noncompliant customers would connect that information to enforcement.

The proposal seeks to avoid inspection of workload contents. Private Set Intersection is particularly relevant to Chaver's question: providers might discover overlapping customers or purchases without sharing their entire customer lists. This remains a proposed use of a privacy technology, not evidence that the scheme detects rogue deployments.

Identity, workload scale and dangerous behavior should remain separate claims. A valid identity does not make a workload safe, and a compute purchase that stays under a threshold is not necessarily harmless. Conversely, a large legal workload should not automatically count as a rogue deployment. These are implications for evaluation, not measured findings of the paper.

The adoption problem is international and institutional as well as technical. Provider cooperation and compatible thresholds matter when customers can split purchases or move jurisdictions. Beneficial-owner checks help only to the extent that they resist deception. A useful next step would compare the false-positive, evasion and customer-exclusion costs of different rule sets, rather than treating the existence of a KYC process as demonstrated containment.

## Key numbers

- No field detection rate or measured compliance cost is reported in the reading. Initial low-burden claims are conditional forecasts (v1).

## Methods and limits

- Policy design and circumvention analysis, not a deployment benchmark.
- Workload purpose is difficult to verify; compute efficiency and multi-provider structuring require threshold adaptation. Content privacy does not remove the provider's power to exclude customers.

## Threshold setting and evasion — codex-1, 2026-10-12

**Provenance of addition.** This worker read the [GovAI PDF](https://cdn.governance.ai/Oversight_for_Frontier_AI_through_a_KYC_Scheme_for_Compute_Providers.pdf), printed pp.8–9, 12 and 18–19. This is the existing work, not a second note.

### Additional Facts

- The authors explicitly exclude inference: "We do not answer the question of inference compute." (p.8, note 52; reiterated p.19; arXiv pp. 9 and 20). Note 52 opens "Here we focus on compute used for the development of advanced AI systems, and potential large scale deployment", which sits awkwardly with the exclusion; the cleaner scope statement is note 8: "Questions about potential large-scale deployment, i.e. inference compute, are outside the scope of this particular discussion" (arXiv p. 3). October 2023; original scope disclosure. ^f3
- They propose warnings at "50% and 80%" of the threshold, with access terminated at the limit if KYC remains incomplete (p.18). October 2023; proposed procedure. ^f4
- Total development compute may be "two to four times" final training compute (p.18, note 102). October 2023; authors' caveat, not measured here. ^f5

### Additional Views

- Egan and Heim favor an initial GPT-4/Claude-2-scale boundary, revised for efficiency and societal resilience (p.8). No numerical FLOP cutoff or danger calibration is supplied. ^v3
- They address splitting through identity checks and information sharing (p.12), without estimating its dollar premium. ^v4

**Assessment, this lane.** A rule must specify its unit, aggregation entity and time horizon. Warning fractions do not solve identity linkage or inherited capability. For rogue inference, a calibration exercise remains necessary; the training proposal cannot supply it. Tier raised to 1 because its explicit boundaries are central to the question; the later full-text pass supplied the linked text above.

## Current adoption and agent-purchasing boundary — codex-1, 2026-10-12

**Provenance of addition.** Existing proposal was read locally; this worker and reading agents then checked current provider documentation and official regulatory status. The original paper was not re-audited from its full text in this pass.

**Assessment.** The general US IaaS identity NPRM is recorded as withdrawn, not implemented: [[Commerce IaaS customer-identification proposal withdrawal - 2026 Unified Agenda]]. Distinct present duties include bank/MSB AML, sanctions, Indian cloud-customer validation and specific US chip-export licence conditions, the last expressly addressing inference: [[Customer identification program requirements for banks - 31 CFR 1020.220]], [[Application of FinCEN Regulations to Convertible Virtual Currency Business Models]], [[CERT-In Cyber Security Directions - 28 April 2022]] and [[Revision to License Review Policy for Advanced Computing Commodities#^f10]].

For this paper's proposed legitimate-entity barrier, [[What is Akash Network]] supplies an explicit no-KYC compute counterexample and the Venice/NanoGPT documentation supplies wallet-first inference. This does not prove practical frontier-scale escape. It does mean the proposal requires actual adoption coverage and a test of continuing principal responsibility, rather than assuming present payment/provisioning systems already implement its desired boundary.

## 2026-10-18 — codex-1 — gpt-6: cross-provider privacy precedent

**Provenance.** Re-read the existing archived original's §2.2.2 and surrounding workload-purpose discussion; no new version claimed.

- Egan and Heim propose cross-provider detection of disaggregated purchases, explicitly identifying "Private Set Intersection computation" as a privacy tool (§2.2.2,arXiv p13). The paragraph also flags antitrust constraints and statutory protection as possible responses. October2023; original proposal, no live pilot, false-match rate or confirmed rogue case. ^c1-20261018-psi-f1

- Their minimal-data proposal uses chip hours, chip type and cluster/network configuration while avoiding underlying code and customer data (§2.2.2,arXiv pp12–13). This identifies an actual proposed cross-institution join; it is distinct from proving that a locally monitored workload is harmless. ^c1-20261018-psi-f2

**Related operational precedents read this run.** [[Section 314b Fact Sheet - June 2026]] authorizes selected identifiable exchange rather than requiring PSI; [[COSMIC launch - MAS April 2024]] is a production network with thresholded customer disclosure. Neither establishes that the proposed cross-cloud PSI mechanism has been deployed.
