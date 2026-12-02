---
type: source
kind: post
title: "The value of moral diversity"
author: ["Taylor, Mia"]
issued: 2026-04-14
publisher: "Forethought (ForeWord newsletter, Substack)"
link: "https://newsletter.forethought.org/p/the-value-of-moral-diversity"
accessed: 2026-10-12
tier: 2
areas: ["Internal power seizure", "AI policy and governance"]
topics: ["Automation, economic insecurity and democratic backlash","AI character proposals and constitutional legitimacy"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The value of moral diversity

**Provenance.** An essay on ForeWord, Forethought's Substack newsletter, dated 14 April 2026. It is marked "This article was created by Forethought." The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the full text, all eight footnotes and the one reader comment. Not inspected: the figures (charts of value against the number of powerholders), the underlying simulations, and Taylor's earlier essay on moral public goods that the post links to.

**Who is behind it.**
- Mia Taylor is listed as a Research Fellow at Forethought (About page, read 2026-10-12). Footnote 2: "Credit to Will MacAskill for this model" (the bodhisattva model).
- Forethought is funded "by generous donations from private individuals" (About page). It is one of the library's organizations.
- Stance: exploratory longtermist modelling. It assumes a single "correct" moral system and asks how many independent powerholders maximise the chance of a near-best future. The author flags heavy dependence on guessed parameters. This is not empirical work.

## Facts

- The scope is deliberately narrow: "There are other reasons to care about moral diversity and oppose concentration of power that I don’t cover in this post. Extreme concentration of power is unfair, and many mechanisms that produce it are illegitimate (e.g., coups)" (Caveats). ^f1
- A stated value assumption: "I will be assuming that the “correct” moral system—the moral system that I would endorse on reflection—is linear" (Caveats). ^f2
- Sensitivity, as the author flags it: "The bottom-line numbers are very sensitive to my guesses on difficult-to-estimate parameters" (Caveats). ^f3
- The rare-great-actor model gives the bodhisattvas a share of value of B/(R+B), where B counts bodhisattvas and R counts rivals. It relies on footnote 6: "This assumes that bodhisattvas and rivals individually have the same amount of resources on average." ^f4
- The author's back-of-envelope estimate of the bodhisattva rate: "This gives a range of 1 in 4 to 1 in 1 million" (Increasing the likelihood of rare great actors). ^f5
- The rate of destroyers (a single actor who can wipe out most value) is set "As a wild guess" at log-uniform between 10^-4 and 10^-8 (Increasing the likelihood of rare bad actors). ^f6
- The main limitation, as the author states it: the models treat powerholders as being as different as random humans, but "In most scenarios with concentration of power, powerholders will be much more similar to each other than that". This is judged most serious for small, close-knit groups such as "employees at a lab in a lab coup" (Introduction). ^f7

## Views

- **Taylor: the narrow-model optimum is about 10^4 to 10^6 powerholders, and the true optimum is probably larger.** The optimum holds "assuming they’re each about as different from each other as two randomly selected living humans". Once fairness, legitimacy, selection effects and non-linear values are added, "my best guess is that the overall optimal amount of moral diversity is greater than the range suggested by the models in this post" (Introduction and Caveats). ^v1
- **Taylor: small-group AI-enabled coups are the priority form of concentration.** "All this suggests that AI-enabled coups by small groups are a particularly important form of power concentration to prevent, relative to other forms of power concentration that are somewhat more diffuse (e.g., rising wealth inequality)" (Introduction). The reasoning: most benefit models give log returns up to about 10^4–10^6 powerholders, so the steepest losses come at very small numbers. ^v2
- **Taylor: reflection benefits come early.** "I expect most of this value comes from increasing the number of powerholders from 1 to 10-100", through exposure to equals who are not sycophants (Improving the quality of reflection). "Superreflectors" who steelman all value systems would capture the value of rare-value champions, so more powerholders add value "up until 10,000" (Increasing the quality of reflection). ^v3
- **Taylor: the destroyer risk ranks lower.** A single actor able to destroy most value is "somewhat unlikely, so I rate this consideration lower than the previous three models". Even so, with destroyers added, more powerholders help only up to about 10^4 (Introduction; Increasing the likelihood of rare bad actors). ^v4

## Summary

Taylor asks how much moral diversity among the people who end up controlling the future is best for reaching a near-best outcome, treating powerholders as about as diverse as random living humans. There are four toy models.

1. **Rare great actors ("bodhisattvas")**, competing with resource-incompatible "rivals" for distant space resources. More powerholders give more shots at a bodhisattva, with log returns up to roughly 10^5–10^6 and then a plateau.
2. **Moral public goods.** The chance of reaching the critical mass to fund goods everyone values a little. The multipliers are assumed log-uniform from 10^-6 to 1, which implies log returns up to about a million powerholders.
3. **Reflection.** Disagreeing peers improve reflection; most of the value comes by 10–100 powerholders, and rare-value "champions" matter up to about 10^4.
4. **Rare destroyers.** One actor able to destroy most value, which makes additional diversity harmful beyond about 10^4.

The author's headline range for this narrow question is 10^4–10^6 powerholders. The author expects the all-things-considered optimum to be broader, because fairness, legitimacy and non-linear values are left out. The policy-relevant takeaway Taylor draws is that coups by a few people are especially bad compared with more diffuse concentration.

Internal power seizure area, the essay is a rare attempt to put orders of magnitude on why the number of powerholders matters. It also adds the caveat that coup groups are likely to be value-homogeneous, which makes small-group seizure worse than the models suggest. All the numbers rest on guessed parameters.

## Key numbers

- Narrow-model optimum: about 10^4–10^6 powerholders (Introduction).
- Bodhisattva rate: 1 in 4 to 1 in 1 million (back-of-envelope estimate, rare great actors section).
- Bodhisattva model: log returns up to about 10^5–10^6 if the rival rate is within 1–3 orders of magnitude of the bodhisattva rate (rare great actors section).
- Moral public goods: multipliers log-uniform from 10^-6 to 1, "implying logarithmic returns to growing the population of powerholders up to around one million" (moral public goods section).
- Reflection: most value comes from 1 to 10–100 powerholders; superreflectors at 1/10 to 1/10,000, so value accrues up to about 10,000 (reflection section).
- Destroyer rate: 10^-4 to 10^-8 (a "wild guess"); with destroyers, more powerholders are beneficial up to about 10^4 (rare bad actors section).

## Methods and limits

- Toy models with author-chosen parameter ranges, sampled log-uniformly. There is no empirical grounding.
- They assume moral realism of a kind (a "correct" linear moral system), auctioned space resources, and equal average resources across types.
- They treat powerholders as independent random humans. The author notes that real concentrated groups are more homogeneous.
- Fairness, legitimacy and selection effects are explicitly excluded.
- A reader comment (Linch, 6 July) points out an ambiguity: does the essay claim that more than about 10^4–10^6 is merely no better, or actively worse? The text supports "worse" only under the destroyer model.
