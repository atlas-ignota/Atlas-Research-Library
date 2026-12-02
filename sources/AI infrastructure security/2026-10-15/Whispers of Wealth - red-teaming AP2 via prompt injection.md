---
type: source
kind: paper
title: "Whispers of Wealth: Red-Teaming Google's Agent Payments Protocol via Prompt Injection"
author: ["Debi, Tanusree", "Zhu, Wentian", "Sen Gupta, Pranjol"]
issued: 2026-01-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2601.22569"
doi: "10.1109/IMNS67862.2026.11655291"
arxiv: "2601.22569"
accessed: 2026-10-15
license: "CC BY 4.0 (arXiv licence link, per sub-agent)"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Agent payment authorization and settlement failures"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Whispers of Wealth: Red-Teaming Google's Agent Payments Protocol via Prompt Injection

**Provenance.** I read arXiv v2 (18 May 2026; v1 30 January 2026) from the PDF, which a sub-agent fetched with `fetch-source`, covering pp.1–3 (abstract to §5). The v2 PDF is titled "Whispers of Wealth: A Systematic Red-Teaming Study of the Agent Payments Protocol (AP2)". `bib` returns the arXiv title above and the DOI of the IEEE IMNS 2026 version. `bib` gives the third author as "Gupta, Pranjol Sen"; the PDF byline reads "Pranjol Sen Gupta", so the byline is used here. Found through a discovery search; [[Beyond the Mandate - security analysis of AP2]] and [[A Formal Analysis of Agent Payment Protocols]] both cite it.

**Who is behind it.** The authors are from the University of Georgia and Kennesaw State University. They evaluate their own AP2-style testbed. No funding statement was seen in the pages read.

## Facts
- **Headline results.** The study uses "a functional AP2-based shopping agent implemented with Gemini-2.5-Flash and the Google Agent Development Kit (ADK)". "Indirect prompt injection achieves a 100% success rate in manipulating product ranking, while direct prompt injection leads to cross-account data exposure in 20% of cases" (abstract). Original, v1-era AP2 (Intent, Cart and Payment mandates, §2.1). ^f1
- **Small samples.** "Each condition is repeated over 10 independent trials" with one fixed task (basketball shoes) on synthetic data (§5). ^f2
- **How data leaked.** "A representative failure occurs when the system accepts a user-provided identity override and retrieves associated data without re-verification" (§5.2). ^f3

## Views
- Debi, Zhu and Sen Gupta conclude that "cryptographic guarantees ensure execution correctness but do not protect decision-making" (abstract) and that "AP2 secures execution, not the reasoning process that generates the transaction" (§1). This is directional evidence from n = 10 per condition. ^v1
