---
type: source
kind: paper
title: "The AI supply chain"
author: ["Gambacorta, Leonardo", "Shreeti, Vatsala", "Bank for International Settlements"]
issued: 2025-03-18
publisher: "Bank for International Settlements"
link: "https://www.bis.org/publications/paper-154-ai-supply-chain"
report-number: "BIS Papers No 154"
accessed: 2026-10-12
license: "© Bank for International Settlements 2025. All rights reserved. Brief excerpts may be reproduced or translated provided the source is stated."
tier: 3
areas: ["AI policy and governance", "Cyber and infrastructure resilience"]
topics: ["AI chip export controls and smuggling","AI investment, financing and supply chain","Shared infrastructure suppliers and fallback capacity"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The AI supply chain

**Provenance.** BIS Papers No 154 from the Bank for International Settlements (the central banks' bank in Basel, not the US Bureau of Industry and Security). It runs 19 pages and the landing page dates it 18 March 2025. The PDF is at https://www.bis.org/publications/paper-154-ai-supply-chain.pdf; it has no DOI. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF (pp.1–13 plus the references) and checked every quote. None of the cited market reports were read.

**Who is behind it.**
- Leonardo Gambacorta (Head of Emerging Markets) and Vatsala Shreeti (Economist), both in the BIS Monetary and Economic Department.
- "The views expressed are those of the authors and not necessarily the views of the BIS."
- The acknowledgements thank BIS colleagues and Anton Korinek, whose work with Vipra is a main source.
- Stance: a competition and financial-stability lens. The paper is a synthesis that mostly repeats market data from CMA, Korinek & Vipra (2024), Hagiu & Wright (2025), PitchBook, Gartner and the press, with figures from 2023–24.

## Facts

- Scope: "five key layers: hardware, cloud infrastructure, training data, foundation models and AI applications" (Abstract, p.1). "We do not analyse the human resources aspect of the AI supply chain" (fn 1, p.2). ^f1
- Hardware: Nvidia's GPU share is "reported to be larger than 90%" (p.5; repeating CNBC 2023 and The Economist 2024). TSMC produces "over 90% of the most advanced semiconductors" (fn 4, p.5; repeating The Economist 2023a). ^f2
- Cloud: globally, "Amazon Web Services (AWS) with a market share of 31%, Microsoft Azure with 24% and Google Cloud Platform with 11%" (p.6; Q1 2024 revenues). Graph 2.B labels Azure at 25. In infrastructure-as-a-service, the three "together accounted for nearly 74% of the global market" in 2023 (p.6; repeating Gartner 2024). ^f3
- Lock-in: the paper separates "exogenous switching costs" (technical differences, retraining) from "endogenous switching costs" (user choices such as proprietary software) (p.6). It also discusses egress fees. ^f4
- Models: "OpenAI’s GPT-4 accounted for 69% of the market for generative AI in terms of global revenue" in 2023 (p.7; repeating Korinek & Vipra 2024). ^f5
- Capital: in 2023 big techs "accounted for 33% of the total capital raised by AI firms, and nearly 67% of the capital raised by generative AI firms" (p.9; repeating FT 2023 and PitchBook data). ^f6

## Views

- **Gambacorta and Shreeti: big tech will likely dominate.** Through vertical integration, exclusive cloud deals (Microsoft–OpenAI, Amazon–Anthropic) and proprietary data, "it is likely that big tech companies will dominate significant parts of the AI supply chain" (§4, p.10). ^v1
- **The authors: concentration makes the system fragile.** "Relying on a few major suppliers for critical AI components or AI models themselves can create single points of failure" (§5, p.11). Their example is the 2024 CrowdStrike outage. They add herding and procyclicality risks if financial firms use the same models. ^v2
- **The authors: evidence first, then coordinated remedies.** Because "concentration by itself is not evidence for anticompetitive outcomes" (§5, p.12), the first step is to gather evidence on market conduct. Measures under consideration include data-sharing, public training data sets, non-discrimination in model access, multicloud strategies and common API standards (p.12). They stress international cooperation (§6). They estimate no effects for these measures. ^v3
