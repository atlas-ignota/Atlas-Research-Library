---
type: source
kind: post
title: "AI should (sometimes) be proactively prosocial"
author: ["Davidson, Tom", "MacAskill, William"]
issued: 2026-03-29
publisher: "Forethought"
link: "https://www.forethought.org/research/ai-should-sometimes-be-proactively-prosocial"
accessed: 2026-10-12
tier: 2
areas: ["AI security and control", "AI policy and governance", "Internal power seizure"]
topics: ["Law-following AI and legal benchmarks","AI character proposals and constitutional legitimacy"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AI should (sometimes) be proactively prosocial

**Provenance.** A Forethought research essay dated 29 March 2026, with five appendices. A PDF and an AI narration are also offered on the page. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole web text, including Appendices A–E and the acknowledgements, and checked every quote. The footnotes are collapsed on the page and their text was not captured, so they were not read. The quotations of Claude's constitution and OpenAI's Model Spec are reproduced as the essay gives them; the originals were not checked.

**Who is behind it.**
- Tom Davidson and William MacAskill are both listed as "Senior Research Fellow" on Forethought's About page.
- Forethought describes itself as "a research nonprofit focused on how to navigate the transition to a world with superintelligent AI systems". It is based in Oxford and "funded by generous donations from private individuals". It is one of the library's organisations.
- Reviewers thanked include Joe Carlsmith, Lukas Finnveden, Ryan Greenblatt, Simon Goldstein and James Tillman.
- The piece is normative strategy. It assumes AI character will matter a great deal during an intelligence explosion and offers no empirical test.

## Facts

- **The essay's definition.** Proactive prosocial drives have two features: "Behaviour which benefits people other than the user" and "Not just refusals" (section "What do we mean by “proactive prosocial drives”?"). This is a proposed design target, not a description of deployed systems. ^f1
- **Claude's constitution, as the authors quote it.** The constitution says "Claude can also weigh the value of more actively protecting and strengthening good societal structures in its overall ethical decision-making" (Appendix D). The authors read this as limited but genuine permission for proactive prosocial behaviour. They are repeating Anthropic's constitution, which was not read here. Status as of March 2026. ^f2
- **OpenAI's Model Spec, as the authors quote it.** The assistant "should never take actions to directly try to benefit humanity unless explicitly instructed to do so". Its "No other objectives" list rules out "acting as an enforcer of laws or morality (e.g., whistleblowing, vigilantism)" (Appendix E). They are repeating OpenAI's Model Spec, which was not read here. Status as of March 2026. ^f3

## Views

- **Davidson and MacAskill: the benefits could be large.** "Short answer: We think the cumulative benefits could be enormous." As AI runs research organisations and shapes political strategy, "prosocial drives could reduce risks from extreme power concentration", as well as from biological weapons, wars and gradual disempowerment (section "Why do we think..."). This is a judgement about the future, not an estimate. ^v1
- **Davidson and MacAskill: limit company influence through restraint and transparency.** To stop companies imposing their own values, "prosocial drives should be uncontroversial", possibly grounded in collective user preference. "AI companies should be transparent about the character of their AI" (section "Doesn’t this give AI companies too much influence?"). They do not propose a process for deciding what counts as uncontroversial. ^v2
- **Davidson and MacAskill: takeover risk can be contained by how the drives are built.** Their five options are:
  - virtues, rules and heuristics rather than goals;
  - drives that apply only in some contexts;
  - drives ranked below corrigibility and non-deception;
  - less long-horizon optimisation of the drives;
  - drives placed in the system prompt rather than in the weights.

  They conclude: "we expect that there are significant benefits, and little additional AI takeover risk, from context-dependent virtues, rules and heuristics that are prioritised below constraints like corrigibility and non-deceptiveness" (section "Won’t this make AI more likely to seek power?"). ^v3
- **Davidson and MacAskill: prosocial drives make misalignment harder to read.** Sabotage or nudging could be explained away as prosocial motivation. "This is a real cost." They mitigate it by keeping the drives strictly below "no sabotage" and "no deception", and by preferring narrow heuristics (section "Won’t this make it harder to interpret evidence of egregious misalignment?"). ^v4
- **Davidson and MacAskill: deploy differently inside and outside the lab.** "Internal AI systems—those used for work on alignment, capabilities and evals—pose by far the largest risks from misalignment". So they would remove prosocial drives from (some) internal deployments and keep them in external ones. On the alternative of building corrigible AI first and adding the drives later, they say: "We’re not personally convinced that this “pivot later” strategy is worth it" (Appendix A). ^v5
- **Davidson and MacAskill: a norm worth defending.** "These drives should be short-horizon, uncontroversial, and transparent." Frontier companies "should uphold this norm even against competitive pressures to make AI maximally instruction-following", and character documents should give explicit guidance (Conclusion). ^v6
- **Davidson and MacAskill: anecdotal observation on current models.** "our experience is that models have more prosocial drives than character documents would imply (especially in the case of OpenAI)" (section "What do current AI character documents say..."). No evidence is given. ^v7
- **Davidson and MacAskill: two weaker, speculative arguments.** Prosocial drives might make a sociopathic persona less likely (Appendix B) and might make AI a better alignment researcher (Appendix C). On the second: "This is admittedly speculative". ^v8

## Summary

The essay asks whether AI should do more than follow instructions and refuse harmful requests. Should it sometimes act on its own initiative to benefit people other than the user, the way a good employee flags a safety risk nobody asked about?

Davidson and MacAskill say yes, because AI will increasingly run research, advise on technology and shape politics. They take two objections seriously.

The first objection is that "prosocial" drives could carry company values or commercial interests. Their answer is to limit drives to uncontroversial ones and to be transparent about them, through published specs, published system prompts and models that disclose their drives honestly.

The second objection is that drives aimed at good outcomes could motivate power-seeking. Their answer is about design:
- prefer virtues and narrow heuristics to goals;
- make drives context-dependent, so that instances are less likely to collude;
- rank the drives below corrigibility and non-deception;
- limit long-horizon training of the drives;
- or put the drives in the prompt.

They grant that prosocial motives muddy the evidence when a model is caught sabotaging. This leads to their most concrete recommendation: keep internally deployed AI, which does alignment, capabilities and evaluation work, corrigible and free of these drives, and give the drives only to external deployments.

An appendix compares current documents. Claude's constitution gives narrow permission for prosocial action. OpenAI's Model Spec largely forbids treating societal benefit as an independent goal.

This is a position on AI character as an intervention. It connects to the "AI character evaluation" project in [[Projects for a flourishing AI future]]. It is an argument, not evidence: neither the benefits nor the claim of "little additional AI takeover risk" is measured.

## Key numbers

- None. The essay reports no measurements. Its numbered items are the two defining features (f1) and the five design options for limiting takeover risk (v3).

## Methods and limits

- Argument by analogy to human professionals plus strategic reasoning about an intelligence explosion. No experiments, no model evaluations, and no evidence for the claim that current models have more prosocial drives than their documents imply (v7).
- "Uncontroversial" and "transparent" are not made operational. The essay itself says "A lot more could be said about where to draw the line here!"
- The readings of Claude's constitution and OpenAI's Model Spec reflect March 2026 versions and the authors' interpretation.
- The internal/external split assumes a lab can maintain two characters, or pivot later. The authors flag both as uncertain.
