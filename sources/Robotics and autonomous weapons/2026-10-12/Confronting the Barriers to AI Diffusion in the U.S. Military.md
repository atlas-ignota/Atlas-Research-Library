---
type: source
kind: report
title: "Confronting the Barriers to AI Diffusion in the U.S. Military"
author: ["Steckler, Jake"]
issued: 2026-08-10
publisher: "Carnegie Endowment for International Peace"
link: "https://carnegieendowment.org/research/2026/08/confronting-the-barriers-to-ai-diffusion-in-the-us-military"
accessed: 2026-10-12
tier: 2
areas: ["Robotics and autonomous weapons", "AI capabilities and trajectory", "AI policy and governance"]
topics: ["Military AI decision support and human control","Defence technology adoption and procurement assurance"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Confronting the Barriers to AI Diffusion in the U.S. Military (Carnegie, August 2026)

**Provenance.** A Carnegie Technology and International Affairs Program paper of more than 30 pages (the notes begin on p. 32), "Published on Aug 10, 2026" (web page; the PDF is dated August 2026: https://assets.carnegieendowment.org/files/Steckler_AI-1.pdf). The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole web text and the PDF front matter and checked every quote. The endnotes and the underlying news and official sources were not checked. On 2026-10-13 codex-1 reopened [GovAI’s listing](https://www.governance.ai/research-paper/confronting-the-barriers-to-ai-diffusion-in-the-us-military). It names Jake Steckler, gives the date “August 17, 2026”, and links to the same Carnegie paper. This is a separate listing date, preserving Carnegie’s August 10 publication date.

The PDF says: "No part of this publication may be reproduced or transmitted in any form or by any means without permission in writing from the Carnegie Endowment for International Peace" (front matter). For that reason no full text is made.

**Who is behind it.**
- Jake Steckler "is a research scholar at GovAI. He previously worked as a Senate staffer, volunteered with organizations supporting the frontlines in Ukraine, and served as an aviation officer in the U.S. Army" (About the Author). Steckler draws on firsthand experience in an Apache–Shadow squadron.
- No acknowledgements or funding statement appear in the web text or the PDF front matter. Carnegie "does not take institutional positions".
- Stance: favours faster, effective US military AI adoption while keeping testing, oversight and accountability. Evidence is qualitative: Steckler's experience, interviews and secondary sources. Several numbers repeat press reports.

## Facts

- Method: "Drawing on the author’s experience as an Army aviation officer, as well as interviews with experts in the DoD, Ukrainian armed forces, defense tech industry, and academia" (Executive Summary). The barriers are bucketed into "eight categories that often overlap" (Introduction): technical, cultural, bureaucratic, political, industrial, testing and evaluation, integration, and oversight. ^f1
- AI in current operations: Palantir's Maven Smart System is "accelerating targeting operations in Iran, with the U.S. military striking more than 13,000 targets during the first thirty-eight days of the war". Per a National Geospatial-Intelligence Agency official, "computer vision has sped up targeting processes from fewer than one hundred per day to 1,000; when Claude was integrated into Maven and streamlined operators’ workflows, that figure was boosted to 5,000" (Introduction). Repeats press and official sources, not read. ^f2
- Replicator: "By its August 2025 deadline, the program had delivered only hundreds of drones", mostly Switchblades at about $100,000 each (§3). Repeats press reports. ^f3
- Testing capacity: "in May 2025, the Pentagon issued a memorandum reducing its testing office staff by nearly 74 percent and its budget by 80 percent" (§6). Ukraine cut "its testing and approval timeline for unmanned systems from a pre-2022 average of one to two years down to as little as two weeks" (§6). Repeats DoD memo and press sources. ^f4
- Oversight: DoD Directive 3000.09 "is now required to receive updates by September 2026" and requires "appropriate levels of human judgment over the use of force", a standard Steckler calls "loose by design" (§8). See [[Defining Autonomy - Why Software, Not Drones, Will Decide the Next War]] for the NSPM-11 update order. ^f5
- Pilots, not autonomy, still dominate: "Ukraine trained over 50,000 drone pilots in 2025" (§6). "all unmanned systems still require at least one human pilot, and in many cases, a crew" (§1). ^f6

## Views

- **Steckler: war removes most barriers, but not all.** "A total war with a peer adversary would reduce most—but not all—barriers". Political and bureaucratic barriers would fall first. Industrial chokepoints (Chinese components, labour costs) and integration would persist, so "what the U.S. military can improvise under fire will matter far less than what it built, tested, trained on, and integrated before the first shot was fired" (Key Findings; Implications and Outlook). This is qualitative judgement from historical analogies (WWII, Iraq, Afghanistan), with no stated confidence. ^v1
- **Steckler: some barriers should stay.** "Some barriers—testing, evaluation, and oversight—should be modernized, not eliminated".
  - The DoD should invest in red-teaming and test ranges and set minimum technology-readiness and interoperability standards.
  - It should "preserve meaningful human authority and accountability over the use of force".
  - Offloading responsibility carelessly to autonomous systems "would likely lower the threshold for use of force and increase the likelihood of conflict".
  - "The most important structure to preserve, then, is a clear and enforceable accountability regime" (Executive Summary; Other Barriers Serve a Critical Purpose). ^v2
- **Steckler: other barriers should go.** Expand AI talent at unit level, align rank and pay for drone operators, create anonymous feedback channels, and fund small specialised firms (Some Barriers Can and Should Be Broken). ^v3

## Summary

Steckler asks how fast the US military can actually absorb AI, using autonomous drones as the hardest case. The author sorts barriers into eight overlapping categories and illustrates each with cases:
- the Army's decade-long Apache–Shadow teaming programme, kept alive by a culture that rewards persistence;
- Replicator delivering hundreds rather than thousands of drones;
- the Fire Scout and THAAD testing histories;
- drone manufacturing that is "100 times more expensive" in the US than in Ukraine because Chinese parts are restricted.

Steckler's bottom line is that AI already speeds decision support and targeting (Maven in Iran), but transformation of how the force fights is slow. Physical autonomy faces edge-compute, data and robustness limits. Diffusion depends on doctrine, training, logistics and trust, which take years even in wartime.

The author separates barriers to remove (bureaucratic friction, talent and incentive problems, industrial gaps) from barriers to keep and modernise (testing and evaluation, minimum standards, human authority over force), and criticises the 2025 cuts to the testing office.

The paper is useful in two ways. It is a sober counterweight to forecasts of rapid AI-driven military transformation, with diffusion, not invention, as the bottleneck. It also argues from a safety-compatible position that oversight and testing improve adoption by building trust. The evidence is anecdotal and partly second-hand, and no timelines or probabilities are offered.

## Key numbers

- More than 13,000 targets struck in the first 38 days of the Iran war; Maven targeting throughput of fewer than 100 to 1,000 per day with computer vision, and 5,000 with Claude (Introduction; second-hand).
- Testing office cut by nearly 74% in staff and 80% in budget (May 2025 memo, §6).
- Ukraine testing and approval: 1–2 years before 2022, as little as 2 weeks now (§6).
- Ukraine trained more than 50,000 drone pilots in 2025 (§6).
- Defense tech venture investment rose from $7 billion a year a decade ago to nearly $50 billion in 2025 (§5).
- FY2027 defence request: $1.5 trillion (§5).

## Methods and limits

- Qualitative synthesis: personal experience, a modest set of named and unnamed interviews, and secondary sources. There is no systematic sample or coding.
- Many numbers repeat press reports and official statements without independent checking. The Maven and Claude throughput figures come from a single official's account.
- Barrier categories are a framework, not estimates of each barrier's relative weight.
- Focused on US autonomous drones. The author notes that software-only AI tools face fewer technical and industrial limits.
