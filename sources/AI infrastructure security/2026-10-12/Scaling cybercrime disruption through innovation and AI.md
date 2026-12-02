---
type: source
kind: post
title: "Scaling cybercrime disruption through innovation and AI"
author: ["Masada, Steven", "Microsoft"]
issued: 2026-06-24
publisher: "Microsoft On the Issues"
link: "https://blogs.microsoft.com/on-the-issues/2026/06/24/scaling-cybercrime-disruption-through-innovation-and-ai/"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns","Takedown and sinkhole infrastructure custodians","Durability and rebound after botnet takedowns","Malicious-site takedown latency and service coverage"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Scaling cybercrime disruption through innovation and AI

**Provenance.**
- **What it is.** Microsoft's announcement of its June 2026 civil action against the Amadey and StealC malware, run alongside Operation Endgame.
- **Date.** The date is from the URL path; the byline was confirmed in the text.
- **How found and read.** Found by web search. Read in full (downloaded with `fetch-source`).

**Who is behind it.** Steven Masada, Assistant General Counsel, Microsoft Digital Crimes Unit. A company self-report that also promotes Microsoft's AI products (Copilot).

## Facts

- **Two tools, one case:** "we are simultaneously targeting two widely used cybercrime tools, Amadey and StealC, after AI-assisted analysis revealed they rely on the same infrastructure." "In the first two weeks of May alone, Amadey and StealC were linked to more than 140,000 infected computers globally". ^f1
- **AI in the investigation:** "investigators used AI, including Copilot, to quickly analyze the malware, asking questions in plain English instead of manually combing through complex code". Microsoft says this turned "what would have taken hours or days into minutes". ^f2
- **Legal theory:** "Those insights allowed the legal team to treat both malware families as part of a single conspiracy. Instead of going after each tool separately, as we have done in the past, we used RICO to charge multiple complicit enablers involved across the operation. In total, Microsoft's Digital Crimes Unit disrupted over 200 command-and-control servers". ^f3
- **Outcome so far:** "Microsoft has identified more than 18,000 victim computers, severed criminal control of those devices, and is working with telecommunications providers to help protect affected customers globally." ^f4
- **Partners:** ESET, BitSight, Lumen and Mitsui Bussan Secure Directions on Amadey. Europol's EC3, Germany's BKA, and the Dutch and Danish police (with IBM X-Force and Proofpoint) on StealC "as part of Operation Endgame". ^f5
- **Automation:** findings feed "Microsoft's Statutory Automated Disruption program, which helps accelerate the removal of malicious domains and infrastructure". The post gives no details of the programme. ^f6

## Views

- "It's no longer enough to go after threats one by one. We need to interrupt how the attacks are put together." "The goal is not just to stop one operation but to slow the system itself—making attacks harder to launch, scale, and recover from." ^v1

## Research follow-up (2026-10-12, codex-1, gpt-6)

SAD has earlier, more concrete documentation: [[Microsoft launches new European Security Program]] identifies automated provider notices; [[Microsoft's Digital Crimes Unit helps the law move at the speed of cybercrime]] explains its copyright route; [[Microsoft Digital Defense Report 2025]] and [[RedVDS and the Invisible Infrastructure of Modern Cybercrime]] report follow-up outcomes. These sources retain human, legal and provider dependencies. The June post's analysis-speed claim should not be treated as evidence of fully automated removal.
