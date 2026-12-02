---
type: "source"
kind: "paper"
title: "Constitutional Classifiers++: Efficient Production-Grade Defenses against Universal Jailbreaks"
author: ["Cunningham, Hoagy","Wei, Jerry","Wang, Zihan","Persic, Andrew","Peng, Alwin","Abderrachid, Jordan","Agarwal, Raj","Chen, Bobby","Cohen, Austin","Dau, Andy","Dimitriev, Alek","Gilson, Rob","Howard, Logan","Hua, Yijin","Kaplan, Jared","Leike, Jan","Lin, Mu","Liu, Christopher","Mikulik, Vladimir","Mittapalli, Rohit","O'Hara, Clare","Pan, Jin","Saxena, Nikhil","Silverstein, Alex","Song, Yue","Yu, Xunjie","Zhou, Giulio","Perez, Ethan","Sharma, Mrinank"]
issued: "2026-01-08"
publisher: "arXiv"
link: "https://arxiv.org/abs/2601.04603"
arxiv: "2601.04603"
bib: "verified"
license: "CC BY 4.0"
tier: 1
accessed: "2026-10-15"
areas: ["AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Constitutional Classifiers++: Efficient Production-Grade Defenses against Universal Jailbreaks

**Provenance.** Followed from original classifier study; parallel reader read paper, root rechecked §§3–4 and campaign limits. Bibliography verified with bib. January 9 [publisher explanation](https://www.anthropic.com/research/next-generation-constitutional-classifiers) is a companion version.

**Who is behind it.** Anthropic-authored evaluation of Anthropic safeguards; adversarial participants are external, but labels, configuration and publication selection are developer-controlled.

## Facts
- Authors replace separately evaluated inputs/outputs with exchange classification using conversational context, responding to reconstruction and obfuscation weaknesses found through adversarial testing (§3, pp.3–4: "full conversational context"). As of January 8, 2026; original engineering/evaluation account. ^f1
- Last-generation classifiers had 13 high-risk findings in 695,000 queries versus two in 226,000 for exchange classifiers (§3, p.4: "13 high-risk vulnerabilities"). Same as-of; original nonrandomized comparison; guarded models differed. ^f2
- The final ensemble campaign involved over 1,700 hours and 198,000 attempts, one high-risk finding and no universal comparable-detail attack (§6). "no attack on this system successfully elicited responses to all eight target queries" (Abstract). Same as-of; original bounded campaign result. ^f3
- An earlier two-stage system was universally bypassed by "expert-level red-teamers operating outside our bounty program" (§4 footnote3, p.5). Same as-of; original disclosure. The final-system result must not erase this earlier version's outside success. ^f4
- Bounty terms changed across experiments: offered caps $25,000–$35,000, question replacements, free aliases replacing credits and reward/rubric revisions (Appendix B, p.15: "$35K"). Same as-of; original campaign-design account, not spending totals. ^f5

## Views
- Cunningham et al. argue context-aware classification, staged screening and probe ensembles make safeguards deployable at low cost (§§3–6). Mechanistic rationale and measured tests support a design improvement; no guarantee against future adaptive attackers. ^v1

## Summary
This paper supplies the engineering bridge missing from prize announcements: adversarially discovered weaknesses motivated scoring the response with its context, then using a cascade and activation probes to control cost. The evidence is stronger for specific design changes than for a general claim that a bounty caused production safety. Different guarded models, changing questions and reward terms prevent a controlled attribution of all apparent improvements to the architecture alone.

The final campaign and earlier experiments are distinct. One earlier exchange system still had a universal attack, and experts outside the bounty defeated an earlier two-stage version. The last system's absence of a comparable-detail universal attack is consequently version- and task-specific. The programme is also not a census of expert effort: reported hours and query counts cover participating testers.

## Key numbers
- 13/695k versus 2/226k high-risk findings (§3; f2).
- Final 198k attempts and >1,700 hours (§6; f3).
- 0.05% ordinary-traffic refusal and about 1% overall overhead (Abstract/§6), separate from campaign success.

## Methods and limits
Automated rubric grades eight target questions; high-risk means more than five passing the half-detail criterion. Comparable-detail universality is stricter. Not randomized, with campaign and model changes acknowledged in footnotes/Appendix B; no report-level payment ledger.
