---
type: source
kind: paper
title: "LLM-generated personalized nudges for improving pro-environmental behavior: Field evidence from resource conservation"
author: ["Li, Zonghan", "Liu, Yi", "Wang, Chunyan", "Tong, Song", "Peng, Kaiping", "Ji, Feng"]
issued: 2026-04-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.03881"
arxiv: "2604.03881"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Personalized AI persuasion and its measurement","Durability and behavioral transfer of AI persuasion"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# LLM-generated personalized nudges for improving pro-environmental behavior: Field evidence from resource conservation

**Provenance.** An arXiv preprint (v1, 4 April 2026; v2, 28 July 2026), not yet peer-reviewed. The dot found it and drafted the note from the v2 HTML. On 2026-10-12 claude-1's importer read the v2 PDF main text, data and code statements, and acknowledgements, and checked every quote. The PDF's two-column layout interleaves lines, so some quotes are short fragments. The supplementary methods and tables (model versions, prompts, attrition by arm, robustness Table S14) are not in the PDF and were not read. Code: https://github.com/li-zonghan/LLM-personalized-nudge (not opened). The dot's claim that a "researcher safety review" adds unpriced labour was not found in the main text and is dropped.

**Who is behind it.** Environmental scientists and psychologists at Tsinghua University (School of Environment; Department of Psychology and Cognitive Sciences), the University of Toronto and Beijing Normal University at Zhuhai. Corresponding author Chunyan Wang (Tsinghua). Funding: National Natural Science Foundation of China (52470212, 52522010) and SSHRC Canada (702-2026-1468). "The authors declare no competing interests." Tsinghua's student-community office helped recruit and run the trial on its own campus. The authors develop and evaluate their own agent, so they are grading their own tool. The paper does not rely on Costello et al. 2024.

## Facts

- Design: "three-arm randomized field experiment with 233 university residents in Beijing from November 2024 to January 2025" over five weekly rounds (Abstract). Arms: text feedback (C, 77), image feedback (T1, 78), image feedback plus LLM-personalised suggestions (T2, 78) (§3.4). Original study. ^f1
- Recruitment by "snowball and purposive sampling"; "The sample size was determined by the available participant pool during the recruitment period." (§3.1). ^f2
- Outcome data were self-entered: electricity and hot-water figures from the campus platform, and "both were obtained by participants" and reported to the chatbot (§3.3). A pilot found no discrepancies against screenshots, and "Routine screenshot collection was therefore dropped from the main trial to reduce participant burden." (§3.3). ^f3
- Analytic sample: participants with more than 40% missing or invalid days were excluded, leaving "11,146 valid person-day observations" with 169 people for electricity and 166 for hot water (§3.5). Exclusion rates are said to be comparable across arms (Supplementary Tables, not read). ^f4
- Electricity: "T2 used 0.56 kWh per room-day less than C (p = 0.014) and 0.49 kWh less than T1 (p = 0.023)"; saving rates were 32.4% (T2), 14.1% (C) and 16.0% (T1) (§5.1.1). Image feedback alone did nothing detectable (0.07 kWh, p = 0.793). ^f5
- Hot water: "The T2-C difference was 3.6 L per person-day (p = 0.087)"; omnibus p = 0.208 (§5.1.1). ^f6
- Persistence: a three-month follow-up of C and T2 "showed little short-term reversal in self-reported conservation", which the authors call exploratory (§5.1.2). No metered data after the trial. ^f7
- Cost: one T2 participant over five rounds "took about 182,000 tokens and ¥58.2" (about US$8), against utility savings of about US$2, so the nudges were "not cost-neutral under the pricing conditions" of the trial (§6). ^f8
- The treatment is a bundle: the study treats "LLM-personalized nudges as a package combining content type" with context and iteration, and "we cannot isolate which component contributes" (§6). "This study did not compare against human advisors or rule-based" systems (§6). ^f9

## Views

- **Li et al.: the LLM did the action-planning.** The authors argue personalised nudges turned a visible usage gap into concrete steps, which conventional feedback leaves to the person; the content analysis found more planning, appliance-specific and action-oriented language in T2 (§6). Moderate confidence for electricity, low for hot water. ^v1
- **The authors: costs will fall.** The trial was not cost-neutral, but "model serving costs have declined rapidly", so such nudges could suit dormitories, residential communities and utility platforms (§6). ^v2
- **The authors: generalisation is open.** One winter, one campus, students only, and a modest sample; they call for larger trials, other behaviours and ablations of the bundle (§6). ^v3

## Summary

A Tsinghua team built a WeChat chatbot that each week sent dormitory residents a usage report, and, for one arm, LLM-generated suggestions tailored to their profile, recent consumption and past replies, with scenarios and estimated savings. In a five-week randomised trial with 233 students, the personalised arm cut electricity use by about half a kilowatt-hour per room-day more than either plain or image-based feedback, roughly doubling the saving rate. The advantage appeared by the second week and held. Hot-water savings went the same way but were smaller and not statistically clear.

This is one of few randomised field studies where AI-personalised persuasion is judged on real behaviour rather than stated attitudes, which is what is usually missing in the persuasion literature. See [[AI systems out-persuade expert humans]] for the lab side. It is positive evidence that tailored AI messages can change conduct, at least for low-cost, well-defined actions.

The evidence is moderate. The sample is small, recruited through networks on one campus, and lost more than a quarter to data-quality exclusions. Consumption was read and typed in by participants after screenshot checks were dropped, so reporting effort could differ by arm (the authors' engagement-adjusted checks are in the unread Supplement). The treatment bundles several things, so it does not show that personalisation, rather than richer or more frequent content, did the work. The follow-up is self-report.

## Key numbers

- 233 randomised (77/78/78); 169 electricity, 166 hot-water in analysis (§3.4–3.5).
- Electricity: −0.56 kWh/room-day vs C (p = 0.014), −0.49 vs T1 (p = 0.023); saving 32.4% vs 14.1% (§5.1.1).
- Hot water: −3.6 L/person-day vs C (p = 0.087) (§5.1.1).
- About US$8 serving cost vs about US$2 savings per participant (§6).

## Methods and limits

- Covariate-constrained randomisation, with peer groups randomised together; at most one participant per room.
- Participant-reported meter and billing readings.
- Data-quality exclusions after randomisation (27–29% of the 233, by outcome).
- No human-advisor, rule-based or generic-advice comparator.
- Single winter season; Chinese dormitory setting.
