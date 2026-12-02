---
type: source
kind: paper
title: "Practice-Informed, Practice-Ready: An AI security incident taxonomy"
author: ["Bieringer, Lukas", "McGregor, Sean", "Nichols, Nicole", "Paeth, Kevin", "Paverd, Andrew", "Petit, Jonathan", "Stängler, Jochen", "Wespi, Andreas", "Alahi, Alexandre", "Grosse, Kathrin"]
issued: 2024-12-19
publisher: "arXiv"
link: "http://arxiv.org/abs/2412.14855"
arxiv: "2412.14855"
accessed: 2026-10-15
license: "PDF states: Copyright © 2025, Association for the Advancement of Artificial Intelligence. All rights reserved."
tier: 2
areas: ["AI security and control"]
topics: ["Incident report fields and coding reliability"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Practice-Informed, Practice-Ready: an AI security incident taxonomy (Bieringer et al., v5 August 2026)

**Provenance.** arXiv 2412.14855v5, dated 26 August 2026. The `issued` date is the v1 date from `bib` (2024-12-19); this note reads v5. A delegated reader retrieved it with `fetch-source` while searching for agent incident fields. This lane read the introduction, method, taxonomy sections, pilot deployments and limitations in this session, plus parts of Tables 2–3. `bib` verified the title and authors after earlier HTTP 429 failures. The PDF carries an AAAI "All rights reserved" notice, so no full text is proposed.

**Who is behind it.** Practitioners and researchers from QuantPi, the Responsible AI Collaborative (AIID), Palo Alto Networks, UL Research Institutes, Microsoft Security Response Center, Qualcomm, Germany's BSI, IBM Research and EPFL. Several authors also helped write the OECD and ETSI formats. The paper claims the taxonomy "has been adopted as the basis for the ETSI reporting standard for AI common incident expressions" (Introduction). No funding is stated in the parts read.

## Facts
- Method: "We organized twelve calls (30-60 minutes) with distinct seasoned subject matter experts … inquiring about their 'wish list' for a reporting scheme (mid2024)", followed by internal and external feedback rounds (Approach and Verification). ^f1
- Structure: incidents and vulnerabilities are separate records with an n-to-m link. Incident specification (I2) covers "Lifecycle stage, actual use, attacker's intent, access, security measures, fail safe measures" (Figure 1). Vulnerability fields include "V2.2 Model version" and "V2.9 System prompt" (Table 3). ^f2
- Date uncertainty is built in: the incident date is "Date or Time interval, if unkown estimate interval" (Table 2; spelling as in the original). The metadata records "the alleged date (or interval, or unknown) of the incident" (Metadata section). ^f3
- Model identity: "This identifier should allow for correct identification of the specific model version" (Table 3, V2.2). ^f4
- Access and controls: "Access rights to all components of the AI system (data, model, queries, etc) should be reported". It also proposes "reporting existing security measures" and "fail-safe measures" that were in place but did not prevent the incident (Relevant components and defensive measures, I2.4–I2.6). ^f5
- Pilot coding: two authors coded 16 incidents, then three authors coded five incidents with "The index ranges between 0.65 and 0.78 (mean 0.71)" (Jaccard). "The largest disagreement was in fields regarding harm classification". LLM tagging agreed with humans at "around 0.55" (Pilot Deployments). ^f6
- Burden: "Early feedback indicated that the taxonomy is bureaucratic, asking for information not known to the reporter, or not desirable to exchange outside the company" (Limitations). ^f7
- Scope: "our taxonomy does not cover offensive use of AI, AI agents, multi-agent systems … determining which fields are optional or mandatory is still an open research question" (Limitations). The authors say they were collecting feedback "from another 20 experts to adapt our taxonomy to agentic AI systems" (Approach and Verification). ^f8

## Views
- The authors recommend importing model and supply-chain fields "from a model card or similar documentation to reduce documentation work" (V2 section). They also say LLMs "should thus only be used to support human annotation" (Pilot Deployments). Their stated confidence rests on small pilots. ^v1

## Summary
This is the most developed practitioner taxonomy for AI *security* incidents, and the stated basis for ETSI's incident-expression work. It separates the vulnerability (model type, exact version, specification, intended use, supply chain for data, weights and code, hardware, system prompt, attack, target asset) from the incident. The incident record covers metadata with an allowed date interval or "unknown", domain, lifecycle stage, actual use, access rights, security and fail-safe measures in place, attacker intent, and implications (regulatory violation, harm, CIA impact, generalisation).

For agent reconstruction it supplies three useful ideas: exact model version, the access and permissions in force, and the controls that existed but failed. It also models uncertainty for dates. But it explicitly excludes agents and multi-agent systems. Its pilots are tiny: 16 and 5 incidents, with harm fields producing the most disagreement. Practitioners called it "bureaucratic", asking for things the reporter does not know or would not share outside the company. That is the same burden-versus-completeness tension the medical and cyber evidence shows.

## Key numbers
- 12 expert calls; 16 incidents in the first coding round; 5 incidents coded by three authors with Jaccard 0.65–0.78 (mean 0.71); about 0.55 agreement for the LLM (^f1, ^f6).

## Methods and limits
- Wish-list elicitation plus small pilots, with no real reporting deployment measured. The agreement statistic is per incident over open tags, not per field.
- This lane did not read the full appendix tables (Tables 2–4), and some fields are known only from Figure 1 and the text.
