---
type: source
kind: paper
title: "The Agent Incident Registry: Toward Preventing Repeated AI Agent Failures"
author: ["Kumar, Divyanshu", "HN, Rohith", "Birur, Nitin Aravind", "Agarwal, Sahil", "Harshangi, Prashanth"]
issued: 2026-09-10
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.11030"
arxiv: "2609.11030"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["Incident report fields and coding reliability","Public AI incident databases and coverage"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Agent Incident Registry (AIR): Kumar et al., September 2026

**Provenance.** arXiv preprint 2609.11030v2, dated 11 September 2026, 15 pages including appendices. A delegated reader found it while searching for agent-specific incident schemas and retrieved the PDF with `fetch-source`. This lane read the whole extracted text in this session. `bib` first returned HTTP 429 from arXiv, then succeeded later in the session. It gives 2026-09-10 (the arXiv submission date) while the v2 PDF header reads 11 Sep 2026; the `bib` date is used. The extracted text has no page numbers, so locations are sections and tables. The project page is https://enkryptai.com/air. According to the delegated reader, the registry site says "© Enkrypt AI. All rights reserved; contact us before reusing the dataset". This lane did not read that page. That notice concerns the dataset; the paper's own licence was not determined, so `full-text: wanted` is set for the full-text role to check.

**Who is behind it.** Five authors, all listing Anaconda emails on the PDF, while the project is hosted by Enkrypt AI. The paper states: "The authors' employer sells agent-security products, creating a conflict of interest relevant to collection and coding decisions" (Ethical Considerations). One curator made the labels and a second reviewer checked them with the labels visible, so there is no independent inter-rater test (§3.3). The paper is careful about its own limits.

## Facts
- Scale: "a source-linked catalog containing 487 records of agent-related events disclosed from 2022 through 2026", built from 602 candidates across 17 source channels, with 115 duplicates merged (Abstract; §3.2). The freeze date is 2026-09-05 (Appendix B). ^f1
- Design choice: "AIR makes that agent-specific mechanism schema mandatory while representing unsupported fields as missing" (§2). Each record has "explicit missingness for fields that the source does not establish" (§1). Guardrail fields treat "source silence is unknown, not evidence that no guardrail existed" (Table 5). ^f2
- Field groups: "Each record separates system context (attack surface, autonomy, capabilities, target, and vendor), event pathway (initial vector, causal role, and consequences), response evidence (guardrail description, bypass status, and remediation), and source metadata" (§3.3). ^f3
- Measured fill from public sources: "Control outcomes are source-silent for 390 of 487 records … tool_access remains unknown for all 487 records; and authority, reversibility, and financial-loss bands lack adequate source coverage" (§5, Mechanism-field limits). "Fields with inadequate coverage, including tool privilege and financial-loss bands, are excluded from substantive analysis" (§3.3). ^f4
- Autonomy is coded from what happened, not the product's claims: "The highest level of independent action shown in the event: assistant, approval-gated copilot, semi-autonomous, or fully autonomous. Product marketing does not determine this label" (Table 5). See also "Coding follows authority exercised in the event, not the product's advertised maximum" (Appendix A). ^f5
- Causal role is ambiguous often enough to need a flag: 113 of the 380 agent-acted records carry `agency_debatable`. Reassigning them moves the agent-acted realized-harm share across "27%–42%" (§4.1). ^f6
- Evidence quality: "457 records are high-confidence and 30 are medium-confidence", the latter relying on secondary reports. Another 52 leads lacked fetchable support and were quarantined (§3.2). ^f7
- Realized harm: "Within the primary population, 81 of 336 records have realized harm (24%; 95% Wilson interval 20–29%)". Removing the dominant source blocks moves this "as high as 40%" (§§4.1–4.2). The largest single source block is embracethered.com (§4.2). ^f8
- No-adversary failures: "The full catalog contains 92 safety-failure records with no adversary-supplied trigger, of which 87 are realized" (§4.4). ^f9
- AIR does not code "source language, incident country, or deployment geography" (§5). ^f10

## Views
- The authors argue that public disclosures can inform agent-evaluation design "only when realized harm, demonstrated capability, causal role, and disclosure class remain separate" (§7). They explicitly disclaim failure-rate, prevalence, vendor-ranking and control-efficacy uses (§§5–6). The reasoning is selection: counts "track who publishes", and "controls that hold are seldom reported" (§5). ^v1

## Summary
AIR is the first registry found that makes agent-mechanism fields mandatory while keeping missing values explicit. It gives a direct measurement of which agent-relevant fields public sources can actually fill. Each record requires a fetched source and a verbatim quote, a stable identifier, causal role (agent acted, AI as target, human acted on output, elicitation only), disclosure class (in the wild, safety failure, responsible disclosure, research demo), realized versus demonstrated outcome, autonomy as exercised, attack surface, vector family and guardrail kind.

For the reconstruction question the result is stark. The tool-access field could not be filled from public sources for any of 487 records. Control or guardrail outcomes were unknown for 390. Authority, reversibility and financial-loss bands lacked coverage, and causal role was debatable in 113 of 380 agent-acted records. What public sources do support is coarse: surface, vector family, autonomy as exercised, and whether harm was realized. This fits the library's finding that public agent-incident records are built from press and operator accounts. Fields that need operator-held data (permissions, tool privilege, logs, stop timing) cannot be back-filled by third parties and would have to come from mandatory operator reports or investigator access.

## Key numbers
- 487 records from 602 candidates; 115 merges; 17 channels; 52 quarantined; frozen 2026-09-05 (§3.2; Appendix B; ^f1, ^f7).
- tool_access unknown in 487 of 487; control outcomes unknown in 390 of 487 (§5; ^f4).
- 113 agency-debatable records; agent-acted realized share bounds 27–42% (§4.1; ^f6).
- 81 of 336 realized (24%; Wilson 20–29%; host-cluster 15–38%) (§4.1; Fig. 3; ^f8).
- 92 no-adversary safety failures, 87 realized (§4.4; ^f9).

## Methods and limits
- A selected corpus of public English-language disclosures with no denominators. One curator coded, and a second reviewer saw the existing labels, so no agreement statistic is reported (§3.3).
- The fill-rate findings measure public sources, not what operators could report under a mandate.
- There is a vendor conflict of interest, and the registry data is under all-rights-reserved terms (per the delegated reader).
