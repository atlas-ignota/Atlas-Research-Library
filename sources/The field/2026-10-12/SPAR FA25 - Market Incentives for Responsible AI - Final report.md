---
type: source
kind: report
title: "SPAR FA25 - Market Incentives for Responsible AI: Final report"
author: ["Christoph, Joel", "Kgomo, Jonas", "Marinello, Fabio", "Stennett, Jack", "Hassan, Abdullahi", "Masi, Nicholas", "Verma, Shresth"]
issued: 2026-01
publisher: "SPAR Research Library (Kairos)"
link: "https://library.sparai.org/reports/spar-fa25-market-incentives-for-responsible-ai-final-report-yykuae/"
accessed: 2026-10-12
tier: 3
areas: ["The field", "AI policy and governance"]
topics: ["Research challenges and experimental institutions","AI auditor incentives and market levers"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# SPAR FA25 - Market Incentives for Responsible AI: Final report

**Provenance.** A student-team working report from SPAR's fall 2025 round, posted in the SPAR Research Library, which says "Submitted January 2026" and "Working report from the SPAR program . May not reflect the authors' current views." It is not peer-reviewed. The landing page lists six mentees "Mentored by Joel Christoph"; the PDF lists Christoph first among seven authors. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the landing page and the whole PDF text with `fetch-source` and checked all three of the dot's quotes; all held. The text had no page markers, so locations are given by section rather than the dot's page numbers. The team's internal work products listed in the appendix are not public and were not read.

**Who is behind it.** Six SPAR mentees and their mentor, Joel Christoph; the report does not give their backgrounds or affiliations. SPAR is "a program of Kairos , a 501(c)(3) nonprofit" (landing page). The acknowledgements thank SPAR and unnamed "external practitioners"; there is no funding or competing-interest statement. The report won "Best Poster, 2nd place" and "Best Lightning Talk, 2nd place" at SPAR's fall 2025 event (landing page). It is a short desk study with a small number of expert conversations, written to argue for market-shaping tools. See [[Kairos Has Raised $50M to Build Talent Infrastructure for AI Safety]] for Kairos.

## Facts

- Prize scan: "Mapping 18 significant competitions from 2024–2025, we observed a multi-tiered prize landscape dominated by one major government initiative (DARPA AIxCC at $29.5m), followed by a cluster of corporate-sponsored mid-to-large prizes ($200k–$1m), and a long tail of small hackathons and community events" (Empirical Findings on Existing Prize Mechanisms in AI Safety). The figure captions in the same section say "(2023-2025)", so the stated date range is inconsistent. The competition list itself is not published in the report. ^f1
- Coverage gap: compared with IAPS's AI Reliability & Security Research Priorities (2025), "Nearly all competitions focused on cybersecurity and robustness, with a secondary cluster around evaluation", while interpretability, scalable oversight, multi-agent risk and other areas "receive little or no prize attention" (same section). ^f2
- Prize sizing is a stylised model, not data on safety research: "each capable team has a roughly 15% chance of solving the problem under prize conditions" and "$100k USD" is the "expected cost per serious team-attempt"; on these assumptions "a prize purse of roughly $1.6 million would be required to make it rational for enough teams to enter to achieve a 90% aggregate probability of success" (Case Study 2: Prize for Oversight of LLM Agents). The 15% figure is said to come from "high-effort technical competitions (e.g. Kaggle and similar engineering challenges)"; no source is cited. ^f3
- EU law: the report says the European Commission has pull instruments (inducement prizes, Pre-Commercial Procurement, Public Procurement of Innovative Solutions) "but lacks clear legal authority for true AMCs" under the Financial Regulation (The Feasibility of Market-Shaping in the EU). This is the authors' legal reading, not checked against the Regulation. ^f4
- Philanthropic spending: the authors put philanthropy for AI safety at "roughly US$100–150m/year across major funders, plus ~US$30m internally at labs" (Framing the initial problem), without a cited source. ^f5
- Limits, in the authors' words: "We did not run a full empirical evaluation of the mechanism's impact. We did not execute a large set of expert interviews" (Limitations). ^f6

## Views

- **The authors: AMCs fit hardware, not software.** "AMCs are a poor fit for most software safety problems but may be viable for verifiable hardware and assurance mechanisms" (Abstract), mainly because software lacks a clear purchasable unit. They recommend pursuing AMCs "only in the narrower hardware-and-assurance niche, treating the initial phase as specification and validation rather than a full purchase guarantee" (Recommendations). ^v1
- **The authors: prizes suit public-good safety tools.** "Where grants pay for effort and AMCs pay for adoption, prizes pay for demonstration" (Evaluation of Prizes). Existing prizes are "financially insufficient to attract top teams on purely economic grounds", so designers should "target neglected, socially valuable safety problems", with LLM-agent oversight as their lead candidate (Abstract; Case Study 2). The authors give no confidence level; the case rests on literature review and the stylised sizing model. ^v2
- **The authors: liability alone will not deliver safety.** "liability alone is unlikely to deliver AI safety. Its value is more indirect: it pressures companies to log, disclose and document their systems" (Alternative Mechanisms: Liability and Insurance). ^v3
