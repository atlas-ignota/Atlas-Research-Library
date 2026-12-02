---
type: source
kind: paper
title: "Post-Mortem of a Zombie: Conficker Cleanup After Six Years"
author: ["Asghari, Hadi", "Ciere, Michael", "van Eeten, Michel J. G."]
issued: 2015-08
publisher: "Proceedings of the 24th USENIX Security Symposium"
link: "https://www.usenix.org/conference/usenixsecurity15/technical-sessions/presentation/asghari"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Takedown and sinkhole infrastructure custodians","Durability and rebound after botnet takedowns","Sinkhole custody, renewal and residual infections"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Post-Mortem of a Zombie - Conficker Cleanup After Six Years

**Provenance.**
- **What it is.** A USENIX Security 2015 paper (pp. 1–16). No DOI was found.
- **Copy read.** The open TU Delft repository copy (`repository.tudelft.nl/file/File_3f4fd3f9-4f5f-499c-8ed8-def06614af92`), downloaded with `fetch-source`. The USENIX PDF is also free.
- **How found.** Through the Conficker reading.
- **How read.** A sub-agent read it in full; I checked the quotes below against the extracted text. Page numbers are printed pages.

**Who is behind it.**
- **Authors.** Hadi Asghari, Michael Ciere and Michel van Eeten of Delft University of Technology. Van Eeten is a leading researcher on ISPs as botnet-mitigation control points.
- **Data.** Sinkhole data came from Conficker Working Group insiders (thanks to Chris Lee, Paul Vixie and Eric Ziegast).
- **Funding.** None stated.
- **Stance.** The negative finding on national anti-botnet centres runs against the authors' own earlier advocacy of ISP-led mitigation, which adds to its credibility.

## Facts

- **Abandoned but alive:** "It has been six years since the Conficker botnet was sinkholed. The attackers have abandoned it. Still, nearly a million machines remain infected" (Abstract, p. 1). ^f1
- **Waiting bots:** after a botnet is sinkholed, "the bots or zombies basically remain waiting for the attackers to find a way to reconnect to them, update their binaries and move the machines out of the sinkhole" (p. 1). ^f2
- **Asymmetry of the domain defence:** "The attackers needed to register only one of these domains … Defenders, on the other hand, needed to block all these domains, every day, to disrupt the C&C" (p. 2). ^f3
- **Equilibrium, then decay:** the 2010–11 peak was "the worm reaching some form of saturation where all vulnerable computers are infected", with "the force of new infections and the force of recovery … locked in dynamic equilibrium" (p. 7). After that, a "median decay rate estimate is .009, which corresponds to a 37% decline per year" (p. 9). ^f4
- **Arrests did not drive the decline:** "Arrests related to Conficker occurred mid 2011, while the decline started earlier" (p. 7). The arrests concerned a "$72-million scareware ring" linked to Conficker (p. 3, repeating Krebs and others). ^f5
- **National anti-botnet centres made no measurable difference:** "The p-value … is 0.54, which is too large to conclude that the ABIs had a meaningful effect" (p. 9). ^f6
- **Neutralised threats get neglected:** ISPs "might have judged Conficker infections to be of low risk, since the botnet had been neutralized" (p. 9). Yet "a surprising 15% of all GameoverZeus bots are also infected with Conficker" (p. 9). ^f7
- **Still prominent years later:** "As recent as June 2014, it was listed as the #6 botnet in the world by anti-virus vendor ESET" (p. 3, repeating ESET). ^f8

## Views

- "bot remediation needs the mindset of a marathon runner, not a sprinter" (p. 13). ^v1
- "future anti-botnet initiatives should support, and perhaps fund, the long-term sustainability of sinkholes" (p. 13). They should also "commit ISPs to take action on such data sources, even if the sinkholed botnet is no longer a direct threat" (p. 13). ^v2
- "automatic updates and unattended cleanups are some of the strongest tools in our arsenal" (p. 13). ^v3

## Summary

Conficker is a natural experiment in cleanup. The Conficker Working Group's domain blocking cut the operators off early, and the attackers abandoned the botnet, so later infection trends reflect only what defenders did. Using sinkhole logs from 2009 to 2014 (around 178 million unique IPs a year, normalised by broadband subscribers and corrected for IP churn), the authors fit each of 62 countries with a growth-then-decay curve. Infections rose until the worm ran out of vulnerable machines around late 2010, then fell by a near-constant median 37% a year, leaving nearly a million infected six years on. Neither national anti-botnet centres nor the 2011 arrests explain the decline. Country-level factors (ICT development, software piracy) explain most of the variation in peak infection. The authors infer that cleanup is driven mostly by slow, ordinary machine replacement and automatic updates. Because the threat had been "neutralised", ISPs had little reason to act, even though the same machines hosted other, live botnets.

## Key numbers

- Infected after six years: nearly one million (p. 1; ^f1).
- Median decay: 37% a year, with a range of 23% to over 50% (p. 9; ^f4).
- Anti-botnet centre effect: p = 0.54, not significant (p. 9; ^f6).
- Overlap with GameOver Zeus bots: 15% (p. 9; ^f7). A daily comparison in footnote 6 gives 6%.
- ICT development and piracy explain 78% of the variance in peak infection (R² = 0.78, p. 12).

## Methods and limits

- Sinkhole IPs stand in for machines; the authors correct for churn but cannot remove it.
- Two countries (India, Malaysia) are excluded for data reasons.
- Observational: national policies are not randomly assigned.
