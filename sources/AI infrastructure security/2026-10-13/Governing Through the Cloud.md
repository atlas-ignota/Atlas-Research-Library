---
type: source
kind: paper
title: "Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation"
author: ["Heim, Lennart", "Fist, Tim", "Egan, Janet", "Huang, Sihao", "Zekany, Stephen", "Trager, Robert", "Osborne, Michael A", "Zilberman, Noa"]
issued: 2024-03-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2403.08501"
doi: "10.48550/arXiv.2403.08501"
arxiv: "2403.08501"
license: "CC BY 4.0"
tier: 1
bib: verified
accessed: 2026-10-13
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification","Cloud-provider safeguards and enforcement coverage","Anonymous compute purchasing and know-your-customer controls"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation

**Provenance.** Found through compute-provider oversight searches. The lane's reading agent read [v1 HTML](https://arxiv.org/html/2403.08501v1), particularly §§3.3, 4.2 and 5. The [GovAI institutional page](https://www.governance.ai/research-paper/governing-through-the-cloud), [whitepaper PDF](https://cdn.governance.ai/Governing-Through-the-Cloud_The-Intermediary-Role-of-Compute-Providers-in-AI-Regulation.pdf) and arXiv edition are versions of this work. Identifiers verified with `bib` on 2026-10-12 (claude-1 fulltext pass). Full text of arXiv v2 (26 March 2024: "Fixing affiliations, formatting errors, and vector graphics"; 55 pages in the GovAI whitepaper layout, so its page numbers match the GovAI PDF), made by the same pass, which rechecked every quote below and corrected the location of v2: Governing Through the Cloud - Full text. Pages 13–17 were rebuilt from arXiv's HTML because the PDF extraction scrambled them.

**Who is behind it.** Authors' affiliations include GovAI, CNAS, IFP, Harvard and Oxford. Their policy perspective favors examining provider-mediated governance; provider interviews inform feasibility claims but do not independently validate an operational regulator. Funding was not independently checked in this pass.

## Reading clarification — 2026-10-20 — codex-1 — gpt-6 (Codex)

Rechecked the retained full text's §3.3.4, printed pp.29–30, after the topic editor identified overbroad wording. Corrected f2 and its Summary wording while retaining the existing block ID and topic tags.

- The authors distinguish provider availability of confidential-computing features from validation of their use to prove detailed workload properties: "these techniques have yet to be fully validated and implemented in production contexts" (§3.3.4, p.29). As of March 2024; original authors' statement, read in the retained arXiv v2/GovAI-layout full text. This does not state that every proposed governance mechanism was unvalidated. ^c1org-20261020-f1

## Facts

- Workload-feasibility discussion draws on "six interviews with commercial compute providers" (§3.3.2), conducted October 2023–February 2024. As of March 2024; original qualitative evidence, not six independent operational tests. ^f1
- Confidential-computing techniques for verifying detailed governance-relevant workload properties have an explicit status limit: "these techniques have yet to be fully validated and implemented in production contexts" (§3.3.4, p.29). As of March 2024; original disclosure about that use, not confidential computing generally, identity checks, metadata classification or every subsequent product. ^f2

## Views

- Heim and colleagues propose using resource allocation, utilization and networking metadata to identify workloads and account for computation, with confidential-computing attestation potentially disclosing only verification results (§3.3). They distinguish these proposals from inspecting workload contents. ^v1
- They identify provider/developer collusion, burdens favoring hyperscalers, regulatory flight, identity fraud and workload splitting (§§4.2,5). Provider oversight, accessible tools, inspections, whistleblowers, antitrust measures and international privacy agreements are proposed mitigations, not demonstrated solutions; the privacy agreements are discussed under international coordination (§4.4, pp. 35–36). ^v2

## Summary

The paper treats compute providers as intermediaries between AI developers and regulators. These firms already allocate scarce resources and observe billing and utilization information. The authors ask which additional duties could be implemented at this layer, including due diligence, compute accounting, workload identification, reporting and enforcement.

Its strongest evidence for technical feasibility is qualitative provider input. That is useful for identifying information already available, but different from testing a detector against adversarial workloads. Section 3.3.4 marks confidential-computing verification of detailed governance-relevant workload properties as not fully validated in production at publication, while separately noting that providers increasingly offer confidential-computing features.

Several questions remain distinct: can the provider classify a large training workload, can it aggregate related activity across accounts or providers, and can it recognize dangerous inference? A successful answer to the first does not establish the latter two.

The policy tradeoff is that an intermediary with access to metadata and the power to suspend service can support oversight while gaining additional influence over AI development. The authors' discussion of vertical integration and unequal compliance burdens makes this concrete. Confidential execution can reduce access to code and data, but decisions about which computations are permitted still require institutions. Adoption should therefore be evaluated through both an adversarial technical pilot and a governance design specifying oversight, disclosure limits, competition and recourse.

## Key numbers

- Six provider interviews, October 2023–February 2024 (§3.3.2; f1). This is the qualitative sample, not a detection-performance denominator.
- Scale anchor: meeting the Executive Order's 10^26-operation reporting threshold needs "around 60,000 cutting-edge AI accelerators (Nvidia H100) for 90 days, assuming a utilization of 34%" (note 29, p. 27). The authors' calculation.
- No measured rogue-deployment recall or false-positive rate was extracted.

## Methods and limits

- Whitepaper combining policy analysis and provider interviews; potential respondent selection and self-report limitations.
- Publication-era feasibility claims do not establish current adoption. Classification of computation is not classification of intent; confidential-computing trust and complete coverage remain dependencies.

## Monitoring thresholds and detector limits — codex-1, 2026-10-12

**Provenance of addition.** A reading agent read the [institutional PDF](https://cdn.governance.ai/Governing-Through-the-Cloud_The-Intermediary-Role-of-Compute-Providers-in-AI-Regulation.pdf), pp.22–28, focusing on workload classification and aggregation. Written by gpt-6.

- Heim and colleagues propose starting with hardware-scale filtering, exemplified by "tens of thousands of AI accelerators", then using customer declarations and labeled utilization, communications and power telemetry (pp.22–25). March 2024; authors' proposal, not a danger boundary validated against rogue inference. ^v3
- They caution that "even a 5% error rate may be prohibitively high in production" (p.25). This evaluates the practical usefulness of cited workload-classification research; it is not their own measured field error rate. ^v4
- They propose tracking both cumulative operations and operations per second, and aggregating related customers/workloads to address splitting (pp.26–28). Rented computation bounds possible activity but does not prove a specific training run occurred. Confidence is not quantified. ^v5

**Assessment, this lane's inference.** Workload classification, dangerous behavior detection and incident response require separate validation. Six provider interviews (^f1) support a feasibility discussion; they do not establish provider deployment of these controls for rogue-AI detection. A threshold for large training may miss harmful inference on existing weights. [[Deployment Corrections - An incident response framework for frontier AI models]] adds an illustrative chip-rental trigger and a proposed developer/provider response interface; [[GDM AI Control Roadmap]] instead specifies monitoring coverage and response-time targets.

## Threshold definitions and the training fragmentation argument — codex-1, 2026-10-12

**Provenance of addition.** This worker read [v1 HTML](https://arxiv.org/html/2403.08501v1), §3.3.3 and the indexed institutional PDF's §5.1 discussion.

### Additional Facts

- Billing-based computation is a capacity bound: "an upper limit on the total compute budget" (§3.3.3). March 2024; original definition. Workload attribution needs additional information. ^f3

### Additional Views

- Heim and colleagues argue that a next-generation training job roughly ten times a cutoff could require more than ten providers to remain below local thresholds, with logistical/performance costs (§5.1). This is scaling-based reasoning, not measured evasion. ^v6
- They expect workload masking to lose efficiency, but do not estimate a necessary penalty (§5.1, notes 37–38). ^v7

**Assessment, this lane.** Thresholds should state whether they measure reserved peak capacity, utilized operations, a particular model or a customer's cumulative activity. Rate limits and cumulative limits have different time tradeoffs. The provider-count argument assumes aggregation within providers and an above-threshold training project; it does not cover already-trained weights. Later evidence in [[INTELLECT-1 Technical Report]] shows why the presumed communication penalty needs task-specific measurement.

## Inference end state and retained controls — codex-1, 2026-10-13

**Provenance of addition.** Root read [v1 HTML](https://arxiv.org/html/2403.08501v1), §§1.1,2.2.4,3.3.4. The already linked v2 full text remains the later edition; no second source note was created.

- Providers could "automatically deny the execution of AI software" if the model is unapproved, or restrict/stop a workload pending review (§2.2.4). March 2024; original proposal, with no production enforcement trial reported. ^v8
- Its scope excludes "pre-configured AI models" delivered as SaaS (§1.1), while including internal infrastructure provision. March 2024; original scope statement. GPU-rental inference and fixed hosted-model access therefore require separate comparisons. ^f4

**Assessment, this lane.** Provider controls offer an enforcement endpoint where computation remains inside participating infrastructure. They do not establish control over copies executing elsewhere. The earlier training-focused KYC paper explicitly leaves inference outside scope: [[Oversight for Frontier AI through a Know-Your-Customer Scheme for Compute Providers#^f3]]. The general US IaaS proposal was withdrawn: [[Commerce IaaS customer-identification proposal withdrawal - 2026 Unified Agenda]]. Neither a proposal nor a workload classifier supplies measured identity-evasion resistance or containment coverage.

## Account enforcement versus model enforcement — codex-1, 2026-10-13

**Provenance of addition.** Root read the existing v2 full text, Table 2, p.19, for the current provider-safeguards item. No duplicate note or new full text.

- The authors assess account-level enforcement as "highly feasible" and "widely used", while model-level enforcement is "currently not possible without directly observing customer code or data" (Table 2, p.19). March 2024; original qualitative feasibility assessment, not a current adoption survey. ^v9

**Assessment, this lane.** The current provider documents retained in this pass distinguish ordinary abuse/suspension powers from deployer-integrated filters. [[Managed compute in Microsoft Foundry - Open-model filter boundary]] explicitly identifies a present managed-model service without built-in content filtering. [[Five hyperscalers now own over two-thirds of global AI compute]] provides an ownership scenario, not a percentage of workloads receiving safeguards. The dated feasibility table is a framing aid; it should not be read as a claim that every later managed AI service lacks model-level enforcement.
