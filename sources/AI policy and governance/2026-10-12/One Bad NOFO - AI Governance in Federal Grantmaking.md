---
type: source
kind: paper
title: "One Bad NOFO? AI Governance in Federal Grantmaking"
author: ["Bateyko, Dan", "Levy, Karen"]
issued: 2025-06-23
publisher: "Proceedings of the 2025 ACM Conference on Fairness, Accountability, and Transparency"
link: "http://dx.doi.org/10.1145/3715275.3732109"
doi: "10.1145/3715275.3732109"
arxiv: "2505.08133"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["AI policy and governance", "The field"]
topics: ["AI governance institutions"]
found-by: "dot"
written-by: "dot (OpenAI assistant; serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# One Bad NOFO? AI Governance in Federal Grantmaking

**Provenance.** There are two versions:
- the FAccT '25 paper (Athens, 23–26 June 2025; Article 111, 13 pages), DOI 10.1145/3715275.3732109, open access at https://dl.acm.org/doi/pdf/10.1145/3715275.3732109. Bibliographic fields here are for this version.
- the arXiv preprint 2505.08133 (v1, 13 May 2025; a v2 followed on 21 May 2025). v1 is the version read.

The dot found the paper and drafted the note. On 2026-10-12 claude-1 read the arXiv v1 PDF (§§1–6 and the acknowledgements) and checked every quote. The appendices and the published version were not compared.

**Who is behind it.**
- Dan Bateyko and Karen Levy (Cornell), scholars of law, technology and civil rights.
- Acknowledged support: "the John D. and Catherine T. MacArthur Foundation and the Canadian Institute for Advanced Research".
- Staff at the Center for Democracy & Technology contributed to the early inquiry.
- The orientation is transparency and civil rights. The paper is descriptive, not a causal evaluation.

## Facts

- Dataset: "In total, we successfully match 40,514 complete NOFOs to the Grants.gov summary records" (§3.1). NOFO means notice of funding opportunity. The notices date from 2009–2024, from three crawls (September 2023, April 2024, January 2025), with intelligence and defense agencies filtered out (§3.1). ^f1
- Screening: "Our search yields 633 grant announcements with an AI keyword to review manually", and after removing irrelevant matches "407 opportunities remain to analyze qualitatively" (§3.2). ^f2
- Guardrails: "We find nine opportunities that place explicit guardrails on the development or use of AI", either requiring disclosure or discouraging or prohibiting AI use (§4.4). General policies were not counted "unless the agency indicates their applicability to AI" (§3.3). ^f3
- Rights-impacting contexts: "25 are in contexts similar to those high-impact ones described in OMB's M-25-21 memo", spanning law enforcement, education and healthcare (§4.3). The authors caution that "An announcement provides insufficient information to say with certainty where a proposed AI use is high-impact" (§3.3). ^f4
- Coverage: "uploading the full NOFO text is generally optional", so many agencies host notices elsewhere (§3.4). "major researcher funders, such as the National Science Foundation and the National Institutes of Health, are absent from our dataset" (§4.1, footnote 4). ^f5
- Policy gap: OMB's M-24-10 "expressly exempted agencies from applying otherwise mandatory risk management practices to grants" (§2.1), and its replacement M-25-21 "does not apply to grant programs" either (§2.1). This is the paper's account of policy as of May 2025; current status was not checked. ^f6
- Category counts include 60 notices with AI as the main project outcome, 108 promoting AI education and professional development, 6 promoting AI business opportunities, and 109 suggesting AI as a tool for project objectives (§§4.1–4.2). ^f7

## Views

- **Bateyko and Levy: agencies are not using grant conditions to govern AI.** "Our central finding—that federal agencies rarely use grant conditions to govern AI—persists across administrations, regardless of shifting grant policy priorities" (§5). When agencies forgo grant conditions, "they forgo a key tool for advancing their priorities" (§5). ^v1
- **The authors: grants are agreements, not donations.** "When grants are thought of as donations, as they often are, questions about their oversight fade from view. But they are not donations. They are agreements made to deliver a public benefit" (§6). ^v2
- **The authors: procurement lessons apply, with grant-specific problems.** Grant flexibility allows tailored oversight, as contracting does, but grantmakers face capacity limits, recipient burden and classification ambiguity. For example, enforcers "are stretched in overseeing numerous recipients" (§§5.1–5.2). ^v3

## Summary

Federal agencies shape AI adoption not only through rules and procurement but through the discretionary grants they write. The authors built a dataset of the full texts of 40,514 notices of funding opportunity on Grants.gov (2009–2024), searched them for AI terms from OMB's AI memos, and hand-coded the 407 relevant ones.

Agencies fund AI directly: as a deliverable, a research topic, education and workforce programmes, and industry partnerships. They also nudge grantees toward AI as a tool, for example machine learning to flag tenants at risk of eviction or to predict re-offending. Yet only nine notices set any AI-specific condition: disclosure of AI methods, delivery of prototypes for audit, or bans such as the Library of Congress prohibiting generative AI for project materials. Twenty-five sit in contexts that would trigger extra oversight under OMB's procurement rules. Because OMB's AI memos exempt grants, nothing requires that oversight for grant-funded AI.

The denominator needs care. Full-text upload is optional, NSF and NIH are missing, defense and intelligence agencies are excluded, and award ceilings are not spending. So this is not a census of federal AI money.

The point is institutional. Grant conditions are a lever that exists, is mostly unused, and sits outside frontier-model regulation. A funder or agency could attach disclosure, evaluation or audit requirements at the notice stage. Whether such conditions change behaviour is untested.

## Key numbers

- 80,246 opportunities on Grants.gov, of which 40,514 have matched full texts; 633 keyword hits; 407 relevant after review (Figure 1; §§3.1–3.2).
- 9 notices with explicit AI guardrails; 25 in high-impact-like contexts (§§4.3–4.4).
- Average award ceilings for AI-related programmes ranged from $250,000 to $8 million, with Commerce ($60.3 million) and USAID ($42.1 million) as outliers (§4).
- Government-wide discretionary grant obligations of "over $239.5 billion" in 2024 (§1, repeating a federal source).

## Methods and limits

- Keyword search with manual review, so it misses other terminology (for example "big data") and notices hosted off Grants.gov.
- Award ceilings are not actual AI spending. Notices are not awards or deployments.
- No test of whether conditions change outcomes, and no cost estimate.
- Legal context as of May 2025, and US federal only.
