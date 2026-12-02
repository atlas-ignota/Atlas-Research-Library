---
type: source
kind: paper
title: "Toward Resisting AI-Enabled Authoritarianism"
author: ["Barez, Fazl", "Friend, Isaac", "Reid, Keir", "Krawczuk, Igor", "Wang, Vincent", "Mökander, Jakob", "Torr, Philip", "Morse, Julia", "Trager, Robert"]
issued: 2025-05-28
publisher: "Oxford Martin AI Governance Initiative"
link: "https://aigi.ox.ac.uk/publications/toward-resisting-ai-enabled-authoritarianism/"
accessed: 2026-10-12
tier: 2
areas: ["Internal power seizure", "AI policy and governance"]
topics: ["AI surveillance cost and authoritarian control"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Toward Resisting AI-Enabled Authoritarianism

**Provenance.**
- A working paper hosted by the Oxford Martin AI Governance Initiative (AIGI). The AIGI publication page dates it 28 May 2025. The PDF itself is undated and marked "Preprint. Under review." No DOI, arXiv ID or journal version was found.
- The PDF read was `Toward_Resisting_AI_Enabled_Authoritarianism_-4.pdf`. A search result also lists an earlier upload (`..._-3.pdf`), which was not read.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the AIGI page and the whole PDF (§§1–7, references and Appendix Table 3) with `fetch-source`. All 25 quotes kept were checked verbatim. The dot's three facts held. The dot's inferences were removed.
- Figure 1, a chart of the share of ML conference papers on safeguards, did not come through as text, so its values were not checked.

**Who is behind it.**
- Authors: Fazl Barez, Isaac Friend, Vincent Wang, Philip Torr, Julia Morse and Robert Trager (University of Oxford); Keir Reid and Igor Krawczuk (independent researchers); Jakob Mökander (Tony Blair Institute; Yale Digital Ethics Center).
- The team mixes ML researchers (Torr, Barez) with governance and international-relations scholars (Trager, Morse).
- No funding, acknowledgments or competing-interest statement appears in the PDF.
- It is an advocacy and agenda paper for the ML research community, not an empirical study. Its many deployment claims are summarised from secondary sources, and some carry no citation (see Facts).

## Facts

- **Proposal.** A research agenda built on "privacy preservation, formal interpretability and adversarial user tooling", under the slogan "Explainable-by-Design, Privacy-by-Default" (Abstract; §5, Table 2). These are proposed research directions; none is evaluated in the paper. ^f1
- **Four gaps.** The authors name four gaps: "evidence (little empirical measurement of safeguard deployment)"; capability; "deployment (public-sector AI systems almost never ship with safeguards enabled by default)"; and asymmetry, where authoritarian actors' head start means "so even incremental defensive advances matter" (Abstract). ^f2
- **Causal hedge.** The abstract says these features "now amplify authoritarian power and erode liberal-democratic norms across many political regimes". The introduction is more cautious: "we do not assert (nor do we deny) a central causal role for ML technology in this major international political change" (§1). ^f3
- **Deployment claims repeated from others.**
  - China's Sharp Eyes programme is described as "integrating over 200 million AI-enabled cameras into a national monitoring network" (§2; repeats Feldstein 2019, *Journal of Democracy*).
  - "Amazon Ring maintained more than 1,300 U.S. police partnerships before pausing its Law-Enforcement Request Portal in 2024" (§4.2). No citation is given for this.
  - Palantir's European public-sector contracts are said to be "growing from tens of millions of euros in 2016 to hundreds of millions in 2024" (§4.2). The only citation is a 2021 openDemocracy article.
  ^f4
- **Named limits of the safeguards.**
  - Privacy tech: "Encryption or DP alone does not stop coercive endpoints such as mandatory camera installation" (§5.1).
  - Cloaking tools: "Cloaking shifts responsibility onto individuals rather than institutions", and "Platforms might ban perturbation tools" (§5.3).
  - Decentralized deployments bring "uneven access to protective tools" and "vulnerability to local coercion" (§6, Objection 5).
  ^f5
- **Evidence for the research gap.** Figure 1 measures the share of accepted ICML, ICLR and NeurIPS papers that match a keyword list. Per Table 3, the keywords were used "to extract data from OpenrReview API" (Appendix A). ^f6
- **Drafting state.** The text read contains editing gaps, for example "maintaining a veneer of [Howard and Bradshaw, 2020]" with a word missing (§3). The paper also proposes benchmarks with no references: "Researchers should benchmark progress on datasets such as DP-LLAMA, CAUSAL-IMAGENET and CLOAK-CHALLENGE" (§7). ^f7

## Views

- **Barez et al.: technical safeguards are a necessary layer, not a substitute for policy.** Formal privacy and certified explanations give regulators and courts "an empirical foothold" (§6, Objection 1). "Even partial degradation of surveillance accuracy can raise the cost of repression or create evidentiary doubt in court" (§6, Objection 3). They concede: "Technical safeguards alone cannot abolish illiberal practices" (§7, Limitations). ^v1
- **The authors: liberal democracies are not insulated.** Security exceptions and public–private surveillance partnerships let AI surveillance bypass formal constraints. Examples include UK bulk interception, the Dutch SyRI system, the EU High-Level Group's data-retention proposals, Amazon Ring and Palantir (§4). ^v2
- **The authors' call to action.**
  - "The NeurIPS, ICML and ICLR conferences could reserve scored tracks for safeguard breakthroughs", and "Funding agencies should create dedicated grant lines for defensive ML" (§7).
  - They warn that such programmes must not become "vehicles for the waging of international economic and military competition" under an anti-authoritarian pretext (§7).
  ^v3

## Summary

The paper argues that statistical-ML systems have become core infrastructure for state surveillance and online information control. It identifies four technical features that drive this: population-scale data ingestion, black-box inference, predictive automation and real-time speed.

It surveys deployments in China (Sharp Eyes, IJOP), India (CMS), Russia (SORM), Israel, Hungary and Turkey, then in liberal democracies (UK, France, Netherlands, Denmark, US, EU). It argues that security exceptions and commercial surveillance partnerships let these systems bypass formal checks.

It identifies four gaps (evidence, capability, deployment, asymmetry) and proposes three ML research thrusts:
1. scalable privacy preservation, such as DP training for very large models, verifiable audit logs and Byzantine-resilient federated learning;
2. formal interpretability with causal or certified guarantees;
3. adversarial user tools, such as face cloaking and traffic morphing.

Each thrust comes with stated caveats. The paper answers five objections, including "policy, not technology, is the bottleneck" and "decentralization makes centralized safeguards unnecessary". It ends with calls for conference tracks and grant lines for defensive ML.

The paper is a map of the defensive technical research agenda against AI-enabled state power. It frames technical tools as giving evidence and leverage to courts, journalists and activists. Its evidential base is a narrative survey of secondary sources, some uncited, and it does not test whether any safeguard would be adopted by, or bind, a hostile operator. It is the framework that [[From Democracies to Autocracies - How AI Systems Enable Authoritarianism by Design]] uses to select its cases.

## Key numbers

- 4 technical features, 4 gaps, 3 research thrusts and 5 objections answered (Abstract; §§4–6).
- Sharp Eyes: over 200 million AI-enabled cameras (§2; from Feldstein 2019).
- Amazon Ring: more than 1,300 US police partnerships before 2024 (§4.2; uncited).
- Surveillance-technology market projected to exceed $300 billion by 2028 (§4.2; from Statista 2023).
- Target for privacy research: DP optimisation for billion-parameter transformers with under 3% accuracy loss (§5.1).

## Methods and limits

- **Not an empirical study.** It is a position paper and research agenda. The only original measurement is the keyword count of conference papers (Figure 1; values not checked).
- **Secondary claims, unevenly cited.** Deployment claims come from secondary sources, some old relative to the claim (a 2021 source for 2024 Palantir figures) and some uncited (Amazon Ring).
- **Unfinished drafting.** It is marked under review and shows drafting gaps (§3; a garbled citation in the Turkey sentence). The proposed benchmark names carry no references.
- **No adoption test.** The proposed safeguards are not evaluated, and the paper does not analyse who would make a hostile operator adopt them. The authors acknowledge that authorities can coerce data at collection points or ignore audit evidence (§7).
