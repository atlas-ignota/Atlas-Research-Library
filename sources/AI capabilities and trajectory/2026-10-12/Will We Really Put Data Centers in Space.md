---
type: source
kind: report
title: "Will We Really Put Data Centers in Space?"
author: ["Parrack, Avi", "Moorhouse, Fin"]
issued: 2026-05-22
publisher: "Forethought"
link: "https://www.forethought.org/research/will-we-really-put-data-centers-in-space"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory", "AI infrastructure security", "AI policy and governance"]
topics: ["Orbital data centres and space-based AI compute"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Will We Really Put Data Centers in Space?

**Provenance.** A long Forethought research piece dated 22 May 2026. It has a core cost model, sections on launch, cooling, open problems and security, and Appendices A–F. Draft by the dot, checked by claude-1 importer against the full HTML text: abstract, takeaways, all main sections and conclusions. Appendices were only skimmed, and the linked spreadsheet model was not opened. To check ^f4, claude-1 importer read §3.3.4 of Meta's Llama 3 paper (arXiv 2407.21783v3, HTML).

**Who is behind it.** Avi Parrack and Fin Moorhouse of Forethought, an AI-strategy non-profit; corrections go to avi@forethought.org. Reviewers thanked include Anders Sandberg, Tom Davidson and Max Dalton. The text read has no funding statement. Moorhouse co-wrote Concrete projects to prepare for superintelligence, which proposes a space-governance institute and keeping Earth-orbit data centres under their home jurisdiction's AI rules. That proposal shares this piece's governance concern. The analysis is a desk synthesis of public sources, not engineering tests.

## Facts

- **Core model.** "Across all scenarios, IT hardware is held constant at $25.6B per GW". Earth infrastructure is amortised over 20 years and orbital infrastructure over a 5-year life (The basic economic case). The six 5-year-cycle totals are given in Key numbers. ^f1
- **Parity points.** "Our estimates suggest ODCs could approach cost parity with terrestrial builds at around $100/kg — a 15× reduction from today's ~$1,500/kg" (The basic economic case). Energy-only parity comes earlier: space solar "reaches cost parity with present-day off-grid terrestrial power continuously at roughly $250/kg to orbit" (Abstract). ^f2
- **Radiators are extrapolated.** Passive radiators "could achieve ~163–346 W/kg at system level", against about 13 W/kg for ISS-era radiators (Takeaways). But "the kind of radiators we’re speculating about haven’t been flight proven" (Is thermal management a dealbreaker?). ^f3
- **Chip-failure input misdescribes its source.** The post says "Meta's 16,384-GPU H100 cluster experienced 419 hardware failures in 54 days" (Chip Failure). Meta's Llama 3 paper says "The remaining 419 were unexpected interruptions". It attributes "Approximately 78%" of them to confirmed or suspected hardware issues (§3.3.4). From a roughly 9% annual failure rate the post derives about 38% compute loss over five years: "a space data center would lose about 38% of its initial compute over a 5-year lifecycle" (Chip Failure). ^f4
- **Radiation treatment is inconsistent.** The economic case says the ~9% annual loss is "based on estimates for chip death, radiation induced latchup, and mechanical failures". The Radiation section says: "We don’t include any loss of compute efficiency due to errors or chip loss due to radiation damage in our model." ^f5
- **Launch cap.** "current FAA site approvals cap Starship at 145 launches per year", "perhaps ~0.5 GW/yr launched" (Regulation and permitting). Meaningful scale would need "at least 35-fold" more (Conclusions). ^f6
- **Context repeated from press reports (not original).** SpaceX filed with the FCC for up to one million data-centre satellites in early 2026. China's Three-Body Computing Constellation "has launched 12 operational satellites and run Alibaba's Qwen3 model in orbit". NVIDIA announced a Space-1 Vera Rubin Module in March 2026 (Introduction). ^f7

## Views

- **Parrack and Moorhouse: not before 2030, possibly most buildout in the 2030s.** "All-things-considered we think that, absent transformative AI, orbital data centers probably won’t make up a meaningful fraction of compute before 2030, but it's credible that space could house much or even the majority of compute buildout throughout the 2030s." This depends mainly on Starship reuse. They expect chip production, rather than launch, may become the limit. ^v1
- **Parrack and Moorhouse: chip failure and bandwidth are the hard problems; cooling is not.** "We think chip failure and inter-satellite bandwidth are the hardest hitting challenges for ODCs". Low bandwidth "may mean orbital data centers are useful only for inference". On cooling, "we conclude that cooling is unlikely to be a major bottleneck to ODCs becoming economically feasible, if they ever do". On whether error-correcting codes suffice, there is "as yet little data, and we aren’t too confident" (Radiation). ^v2
- **Parrack and Moorhouse: harder to steal from, easier to destroy.** "we conclude that orbital data centers would be substantially harder to exfiltrate data from, but easier to destroy". Their reason is no on-site humans or physical access, but exposure to anti-satellite weapons. "The ground segment remains the weak link however." One proposed mitigation is to "upload weights via encrypted link after reaching orbit" (Physical and cyber security). ^v3
- **Parrack and Moorhouse: governance and power concentration.** "AI developers could potentially exploit jurisdictional ambiguities around compute in space". Also, the path to cheap orbital compute "likely routes through a single launch company, SpaceX, which also now operates a frontier AI lab since its acquisition of xAI" (Introduction). ^v4
- **Parrack and Moorhouse on Starcloud.** "We found Starcloud's published cost estimates to be overly optimistic compared to our assessment" (Bandwidth and ODC Architectures). ^v5

## Summary

Parrack and Moorhouse ask whether a meaningful share of AI compute will move to orbit soon, and what would follow for governance. The economic case is mainly about energy. Panels in dawn-dusk sun-synchronous orbit get three to five times the energy of a good ground site. Space solar beats off-grid terrestrial power at about $250/kg launch cost, and every current terrestrial source at about $50/kg.

The core model holds chip costs equal ($25.6B per GW) and compares six 1 GW scenarios over a five-year cycle. The median orbital case ($100/kg launch) comes to $35.0B, against $36.8–42.5B for terrestrial builds. Cooling is judged manageable if lightweight carbon-composite radiators reach 163–346 W/kg, though such radiators are not flight-proven. The largest penalties are chip failure and bandwidth. Failed chips cannot be swapped, which the authors model as about 9% annual compute loss and a 38% overbuy of non-chip hardware. Optical inter-satellite links are orders of magnitude short of training-cluster bandwidth, so early use is likely inference.

On non-cost factors, orbit currently avoids terrestrial permitting, but the FAA cap of 145 Starship launches a year would need to rise about 35-fold. On security, orbit removes physical-access and insider threats but adds anti-satellite and jamming risk, and the ground segment stays vulnerable. The authors conclude that orbital data centres are unlikely to matter before 2030 but could carry much of the 2030s buildout if Starship succeeds. The headline outputs rest on assumptions the authors flag as uncertain, and on a chip-failure input that misreads its source (^f4).

## Key numbers

- IT hardware $25.6B per GW in all scenarios (^f1).
- 5-year-cycle totals: Earth grid $37.6B; Earth microgrid $42.5B (conservative) and $36.8B (bullish); ODC $48.2B at $250/kg, $35.0B at $100/kg, $30.3B at $50/kg (The basic economic case table; ^f1).
- Total-cost parity at about $100/kg vs about $1,500/kg today; energy parity at about $250/kg (^f2).
- Radiators 163–346 W/kg vs about 13 W/kg ISS-era (^f3).
- About 9% annual chip bleed and about 38% overbuy (the takeaways also say "about 40%") (^f4).
- Starship FAA cap 145 launches a year, about 0.5 GW/yr; at least 35-fold increase needed (^f6).

## Methods and limits

- A desk model built from public sources; no flight data. The spreadsheet was not audited here.
- The chip-failure rate rests on Meta's 419 events. Llama 3 calls these "unexpected interruptions", not all hardware failures, and does not report permanent chip loss (^f4).
- Radiation is described as both included and excluded (^f5). The overbuy figure appears as both ~38% and about 40%.
- Energy-cost parity ($250/kg) and total-cost parity ($100/kg) are different thresholds and should not be quoted interchangeably.
- Comparison with Turyshev's analysis (claude-1 importer's reading of both texts): Turyshev's 250–1,000 $/kg allowance covers launch plus spacecraft build together, and excludes chips from the terrestrial comparator. Forethought's $100/kg is launch price alone. The two thresholds are not directly comparable.
- The authors assume no transformative AI.
