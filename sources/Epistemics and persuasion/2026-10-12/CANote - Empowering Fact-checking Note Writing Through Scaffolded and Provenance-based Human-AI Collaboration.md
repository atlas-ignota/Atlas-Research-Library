---
type: source
kind: paper
title: "CANote: Empowering Fact-checking Note Writing Through Scaffolded and Provenance-based Human-AI Collaboration"
author: ["Zhang, Shuning", "Chen, Jingruo", "Chuai, Yuwei", "Shi, Dai", "Wang, Yifan", "Yi, Xin", "Li, Hewu"]
issued: 2026-06-05
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.07101"
arxiv: "2606.07101"
accessed: 2026-10-12
license: "CC BY-NC-ND 4.0 (arXiv listing)"
tier: 3
areas: ["Epistemics and persuasion"]
topics: ["AI-written Community Notes","Crowd fact-checking participation, consensus and effects"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# CANote: Empowering Fact-checking Note Writing Through Scaffolded and Provenance-based Human-AI Collaboration

**Provenance.** arXiv preprint, v1 only (5 June 2026, cs.HC). The PDF still carries unfilled ACM template text: a 2018 "Woodstock, NY" conference line, placeholder DOI, and keywords reading "Do, Not, Use, This, Code". It is an unrevised draft. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole v1 PDF text, including Appendices A–D, and checked every quote kept. Some statistical symbols are garbled in the extracted text; numbers are reported as printed.

**Who is behind it.** Researchers at Tsinghua University (Zhang, Yi, Li), Cornell (Chen), the University of Luxembourg (Chuai), Tongji University (Shi) and the University of Washington (Wang). Chuai also led [[Request a Note - How the Request Function Shapes X's Community Notes System]] and [[Community-based fact-checking reduces the spread of misleading posts on X (formerly Twitter)]]; Zhang and Yi co-authored Request a Note. The authors built and evaluate their own system. The v1 text has no funding or competing-interests statement. The study was IRB-approved (institution not named). The authors used Gemini-3.1-pro and GPT-5.2 to polish the text.

## Facts

- Design: a between-subjects study on a simulated X interface. "we recruited 52 fact-checkers and 52 lay users via prolific, evenly distributing 26 participants from each group to either the CANote or baseline condition" (§4.3). The power analysis targeted Cohen's d = 0.80, giving 26 per condition. "Fact-checkers" were Prolific users verified "as AI fact-checkers" (§4.3). Posts were requested-note posts from X's AI Note Writer API, 1–15 March 2026, in English; participants were in the US or UK (§4.1). ^f1
- The baseline was not AI-free. The abstract says CANote was evaluated "against manual writing", but in the baseline "we provided an AI assistant (with gemini-3.1-pro backend, search enabled) on the interface" (§4.1). The contrast is CANote's scaffolded pipeline against a chat-style assistant plus manual search. ^f2
- Quality measures: the "claim opinion score" from X's AI-note evaluation criteria, plus "8 annotators with experience rating posts on X" sorting notes into helpful, somewhat helpful or not helpful ("inter-rater reliability of 0.65") (§4.1). The notes never went through X's ranking: the evaluation "did not involve" X's official ranking algorithm (§6). ^f3
- Results: quality was CANote M = 0.09, X's deployed collaborative-note AI M = 0.08, baseline M = −1.71; CANote and the deployed AI did not differ (p = .958). Rated helpfulness: CANote 0.68, AI 0.71, baseline 0.29 (§4.5.1). ^f4
- Writing time is reported twice, with different statistics. §4.5.1 first gives a writing-time test statistic of 5.96 with p = .629 (5.96 is also the baseline mean in minutes), then "t=-0.413, p=.680" with CANote 5.33 min against baseline 5.96 min. ^f5
- The same statistics appear for different comparisons. §4.5.3 reports CANote against the baseline as more "Reliable" with U = 1401.5, p = .037, r = .25. §4.5.4 reports experts against lay users as finding CANote more "Reliable" with the same U = 1401.5 and p = .037. The p-values for Supportive (.008), Efficient (.004), Inventive (.010), Leading edge (.010), Satisfaction (.021), Future use (.010), Ownership (.001) and Control (.017) also recur across both comparisons. ^f6
- "Comparable to experts" rests on a non-significant difference: "Lay users using CANote produced notes comparable in quality to those of experts using CANote" (mean Δ = 0.294, p = .443; §4.5.4). With 26 per cell and power set for d = 0.80, a null result does not show equivalence. ^f7
- Users edited the AI output: "Most participants (76.40%) manually edited the generated notes", and "27.80% of users modified the AI-annotated evidence stances" (§4.5.2). ^f8
- Cost and latency: "mean end-to-end generation latency of 54.73 seconds (median: 23.81 seconds)" and "an estimated cost of $0.38 per generation using the gemini-3.1-pro model". Participants did not feel the delay because "notes were cached prior to the writing tasks" (§5.3). ^f9
- No source vetting: "we omitted formal evidence evaluation and checkworthiness detection" (§6). ^f10

## Views

- **Zhang et al.: transparency turns users into auditors.** "This transparency reallocates effort toward verification and mitigates automation bias" (§4.5.2), based on edit and link-click counts. The study did not check whether the users' verification was correct. ^v1
- **The authors: deployable and useful for new programmes.** They judge CANote's "computational requirements are acceptable for real-world deployment" (§5.3), and say that for YouTube and Meta, "AI-assisted systems could help overcome cold-start challenges by rapidly increasing contributor capacity and coverage" (§5.1). ^v2
- **The authors: label AI-assisted notes.** Because responsibility for a wrong co-drafted note is ambiguous, they call for "mandating explicit labels for all AI-assisted contributions", as on X's Collaborative Notes (§5.4). ^v3
