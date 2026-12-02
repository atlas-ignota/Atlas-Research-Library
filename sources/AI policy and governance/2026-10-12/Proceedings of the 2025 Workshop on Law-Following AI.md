---
type: source
kind: report
title: "Proceedings of the 2025 Workshop on Law-Following AI"
author: ["O'Keefe, Cullen", "Winter, Christoph", "Maas, Matthijs", "Tay, Janna", "Arbel, Yonathan", "Atkinson, Katie", "Benthall, Sebastian", "Boeglin, Jack", "Boine, Claire", "Burri, Thomas", "Caputo, Nicholas", "Chagal-Feferkorn, Karni", "Chan, Alan", "Cheong, Inyoung", "Diamantis, Mihailis", "Dias, Talita", "Dorff, Michael", "Frazier, Kevin", "Guha, Neel", "Hattingh, Julius Mentis", "Herbosch, Maarten", "Latsonas, Apostolos", "Linna, Dan", "Lior, Anat", "Merane, Jakob", "Rane, Sunayana", "Salib, Peter", "Sargeant, Holli", "Schwarcz, Daniel", "Selvadurai, Niloufer", "Thompson, Henry A.", "Weitzel, Paul", "Williams, Spencer"]
issued: 2026-05-08
publisher: "Lawfare (The Lawfare Institute)"
link: "https://www.lawfaremedia.org/article/proceedings-of-the-2025-workshop-on-law-following-ai"
report-number: "Lawfare Research Report 26-8"
archived: "https://web.archive.org/web/20260609204009/https://law-ai.org/wp-content/uploads/2026/05/proceedings-of-the-2025-workshop-on-law-following-ai-1.pdf"
accessed: 2026-10-12
license: "CC BY-ND 4.0 (stated in the report)"
tier: 2
areas: ["AI policy and governance", "Internal power seizure"]
topics: ["Law-following AI and legal benchmarks","Legal AI benchmarks and compliance assessment"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Proceedings of the 2025 Workshop on Law-Following AI

**Provenance.**
- Lawfare Research Report 26-8, dated May 2026 on its cover. The Lawfare page is dated Friday, May 8, 2026.
- The Institute for Law & AI (LawAI) also posts it ("Report | May 2026"; "This piece was originally published by The Lawfare Institute") with a 30-page PDF. The live LawAI site returns HTTP 403, so the PDF was read from the Wayback capture of 9 June 2026.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF (pp. 1–30) and checked every quote. The workshop session videos cited in the footnotes (YouTube, posted 31 January 2026) were not watched.
- The dot's draft said Spencer Williams's authorship came from Neel Guha's publication page. In fact the report's own author list (p. 30) includes Williams.

**Who is behind it.**
- The workshop was organised by LawAI. The four organisers listed first (O'Keefe, Winter, Maas, Tay) are the authors or proponents of the law-following AI (LFAI) proposal it discusses ([[Law-Following AI - Designing AI Agents to Obey Human Laws]]).
- It was supported by the Leverhulme Centre for the Future of Intelligence and "the UK's Advanced Research & Innovation Agency" (the report's name for ARIA) (p. 1).
- The other 29 authors are legal scholars and computer scientists, among them Arbel, Diamantis, Guha, Lior, Salib and Schwarcz.
- This is a proponent-written synthesis of critiques. The organisers write that "participants generally found the topic intellectually generative and meritorious" (p. 7), and the conclusion is optimistic.

## Facts

- The event, hosted "at the University of Cambridge from August 6–8, 2025", "convened more than forty scholars from law, computer science, and related disciplines" (p. 1). The report says it is "Rather than attempting to capture any particular consensus" (p. 3). As of May 2026; original. ^f1
- On liability: participants disagreed about private-sector liability and insurance. However, "few participants contested the premise that liability will be a weaker deterrent for governmental AI agents than for governmental human agents" (p. 9). ^f2
- On evaluation, from Neel Guha's session: assess benchmarks on "(1) whether the inputs are representative of real-world distributions, (2) how subjective the normative outputs are, (3) the temporal stability of the benchmark" and on leakage and gameability (p. 12). It also notes that "GPT-5 performs almost twenty percentage points better than GPT-3.5 on Legal Bench" (p. 11), repeating Vals AI. ^f3
- On automated compliance: "Automated compliance is similar to perfect enforcement of the law." (p. 15). On how rigorously LFAIs should obey, "Per the perfect enforcement literature, the answer should probably not be" perfectly, "at least for many laws" (p. 16). ^f4
- On legal status: one critique of the "legal actor" idea was "that it was obfuscatory", possibly deflecting attention from developers (p. 22). Another was that duties without procedural and substantive rights would be unworkable. The organisers respond: "This seems correct." They add that "it still seems possible to give AI agents many fewer rights than most legal persons" (p. 23). ^f5
- On mental states: "When polled on their views as to the appropriate approach for humans, workshop participants were evenly split between realism and interpretivism." For AI, "most participants endorsed some form of interpretivism" (p. 21). ^f6
- On fiduciary duties: "Participants overwhelmingly agreed that AI chatbots" satisfied each element traditionally used to justify imposing fiduciary duties (p. 19). ^f7

## Views

- **The organisers: the public-sector case is strongest.** Given the liability consensus, "the case for LFAI in the public sector stands on firmer ground" (p. 9). They note a worry that LFAI as ex ante regulation in the private sector could favour incumbents (n. 48). ^v1
- **Daniel Schwarcz (sceptic): insurance may not turn liability into safety.** Liability promotes safer behaviour only if insurers can price or reduce AI risk. "regulation by insurance" in cybersecurity has apparently not improved security practice (p. 9). Anat Lior is more optimistic about insurance (n. 46). ^v2
- **Jakob Merane: automated compliance hard-codes contested choices.** "Law-following requires explicit design decisions about legal interpretation and values". Rarely enforced rules could start to bite at scale (p. 16). ^v3
- **Sebastian Benthall: a networked fiduciary approach may beat LFAI.** Benthall argues that a network of duties is "more realistic than the command-and-control approach to legal compliance that LFAI imagines" (p. 20). ^v4
- **Mihailis Diamantis and Karni Chagal-Feferkorn: the human baseline is too low.** Quoting Diamantis: "Assessing algorithms by reference to how reasonable people behave [may] set too low of a bar—AI can and should outperform humans on many tasks." (p. 18). ^v5
- **Holli Sargeant: LFAI refusals could discriminate.** A model might learn proxies for protected characteristics when deciding whether to refuse an order, raising disparate-impact issues (pp. 16–17). ^v6
- **Scott Sullivan (international humanitarian law session): design-based rules fit where use-based rules cannot ensure compliance.** Opacity, emergent behaviour and systematic error may make use-based rules insufficient, "possibly justifying design-based regulation like LFAI" (p. 26). ^v7
- **The organisers' conclusion.** "The main uncertainty, then, is not whether further research on LFAI will be useful, but rather whether such insights will keep pace with advances in AI technology." (p. 27). ^v8

## Summary

The report summarises a three-day Cambridge workshop on law-following AI. The idea is that AI agents should refuse illegal orders and illegal means, and that law should require this in some settings. It restates the 2025 Fordham article's case: law is a more legitimate, authoritative and precise target than developer-chosen values, and ex ante design matters most for government agents, because immunities and indemnities weaken ex post liability.

It then maps the objections and open problems raised by about forty participants:
- whether tort and insurance can do the work for private actors;
- how to evaluate automated legal reasoning, including judgment prediction versus explanation;
- the risks of "perfect enforcement" and of embedding contested interpretive choices at scale;
- what standard of care an AI agent should meet;
- fiduciary framings as an alternative or complement;
- how to attribute mental states to AI;
- whether duties can be imposed without rights;
- how LFAI fits international humanitarian law, which mostly regulates use rather than design.

The organisers concede some points, notably that some rights may be needed for fair adjudication. They report wide disagreement but an optimistic overall tenor.

The useful parts are the near-consensus that liability is a weak check on government AI agents, which strengthens LFAI's link to preventing seizures of power, and the list of unresolved design choices. Those choices include whose interpretation controls, how rigorous compliance should be, and how to validate evaluations. Any LFAI mandate would have to settle them.

## Key numbers

- Workshop held 6–8 August 2025, more than forty participants (p. 1).
- 33 report authors (pp. 28–30).
- LegalBench: GPT-5 almost twenty percentage points above GPT-3.5 (p. 11, repeating Vals AI).

## Methods and limits

- A synthesis by the proposal's own organisers, not a representative survey of experts. The polls (on mental states) are informal and give no counts.
- Most claims are attributed to session remarks and slides "on file with the Institute for Law & AI", which outsiders can check only through the session videos.
- U.S. and EU legal examples dominate.
