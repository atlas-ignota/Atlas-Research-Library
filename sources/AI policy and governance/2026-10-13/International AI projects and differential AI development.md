---
type: source
kind: post
title: "International AI projects and differential AI development"
author: ["MacAskill, William"]
issued: 2026-01-26
publisher: "Forethought"
link: "https://www.forethought.org/research/international-ai-projects-and-differential-ai-development"
accessed: 2026-10-13
tier: 3
areas: ["AI policy and governance", "Epistemics and persuasion", "AI infrastructure security"]
topics: ["Frontier AI policy priorities and strategy","International AGI project proposals and precedents","Frontier-lab research automation, measurement and control"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5; end-state addition by gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# International AI projects and differential AI development

**Provenance.**
- A research note by William MacAskill, published on Forethought's website on 26 January 2026. It is part 4 of 7 of "The international AGI project series". The page metadata links crossposts on LessWrong and the EA Forum, both with the URL slug "design-international-ai-projects-with-daid-in-mind"; the crossposts were not read.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the full web text and footnote 1 with `fetch-source`. It checked the draft's three quotes, and all held.
- Lowered from tier 2 to 3: a short note that the author calls work in progress.
- On 2026-10-13 codex-1 reread the original's proposal and risks and the full [Forethought newsletter crosspost](https://newsletter.forethought.org/p/international-ai-projects-should), titled "International AI projects should promote differential AI development", published 3 February 2026. The canonical page still gives 26 January 2026; these dates describe versions of one work.

**Who is behind it.**
- MacAskill is a Senior Research Fellow at Forethought and sits on its Board (About page, read 2026-10-12). Forethought is a UK non-profit "funded by generous donations from private individuals" and one of the library's organizations. Rose Hadshar is thanked "for help with editing".
- The note revises the author's own earlier proposal, [[What an international project to develop AGI should look like]]. It applies "differential technological development" to AI capabilities; footnote 1 links a Science and Public Policy article (doi 10.1093/scipol/scae043), which was not read.
- It has no empirical content: it is a strategy argument.

## Facts

- **Status.** The note comes from "a research avenue that I don’t currently plan to pursue further" and is "more like work-in-progress than Forethought’s usual publications" (opening caveat). ^f1
- **The gap it names.** Existing proposals "usually propose that any frontier AI development (often defined above a certain compute threshold) takes place under the auspices of the international project", which would block helpful capabilities as well as dangerous ones (Introduction). ^f2
- **A narrower monopoly.** The international project would monopolise training "only that is both above a certain FLOP threshold AND that is aiming at producing AI that can meaningfully automate ML research and engineering or chip design, or produce other potentially-catastrophic technologies like engineered pathogens". There are two variants: permission with oversight, or an outright ban on such training without a permission route. "The former is more restrictive; the latter is riskier" (Limiting the most dangerous AI capabilities). ^f3
- **Helpful capabilities to accelerate.** The list includes "AI for forecasting and strategic foresight", policy analysis and advice, ethical deliberation, AI that helps make trades and agreements, and rapid education. MacAskill calls the set "artificial wisdom". The proposed instruments are grants or subsidies, prizes, "creating Advance Market Commitments", and building such capabilities directly within an international project (Encouraging the most helpful AI capabilities). ^f4
- **Risks the author lists.** "Ensuring that all sufficiently dangerous capabilities are covered", and ensuring that models with allowed capabilities "can’t easily be augmented by third parties (e.g. via fine-tuning) into models with prohibited capabilities" (Risks of this approach). ^f5

## Views

- **MacAskill: AI R&D automation is the key danger.** The ability to do AI R&D "is the most worrying capability". Once AI automates it, "progress in AI capabilities likely becomes extremely fast". In MacAskill's view this drives the jump to hard-to-control superintelligence, the flood of non-alignment challenges, and intense concentration of power (Limiting the most dangerous AI capabilities). ^v1
- **MacAskill: enforceable without precise definitions.** Because the FLOP threshold is high, "these restrictions would only apply to a handful of actors", so intense oversight is feasible. The note's examples are regular capability audits and supervisors employed at the company. Evasion would be risky and penalties severe, so "I think this looks enforceable even if one cannot precisely specify which capabilities are prohibited", by analogy with fraud law (same section). ^v2
- **MacAskill: advantages over a blanket monopoly.** Decision-makers keep up for longer. "It would be more acceptable to industry". "It would decrease the incentives for countries/actors outside the international project to race". And some capabilities, such as AI for "market-making" or treaty-finding, help even when adversaries have them (Advantages of this approach). ^v3
- **MacAskill: accept some added risk.** "it could well be worth increasing the risk from dangerous capabilities a little, to increase the benefits from helpful ones" (Risks of this approach). The note gives no estimate of either side. ^v4

## End-state reading — 2026-10-13

The intended state is an international monopoly over sufficiently large training aimed at dangerous R&D capabilities, alongside broad access to useful capabilities. The post gives no numeric FLOP threshold or operational test of meaningful R&D automation. It does not itself provide a control protocol for the permitted models. As a separate prerequisite, those models and the international project's systems would still need adequate safety measures. This last dependency is Library interpretation, not an additional mechanism supplied by MacAskill. The source's explicit failure tests remain completeness of capability coverage and resistance to conversion of allowed models into prohibited ones (^f5).
