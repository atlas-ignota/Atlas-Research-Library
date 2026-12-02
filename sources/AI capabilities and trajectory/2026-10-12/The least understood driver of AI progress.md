---
type: source
kind: post
title: "The least understood driver of AI progress"
author: ["Ho, Anson", "Epoch AI"]
issued: 2026-02-25
publisher: "Epoch AI (Gradient Updates newsletter)"
link: "https://epoch.ai/gradient-updates/the-least-understood-driver-of-ai-progress"
accessed: 2026-10-12
license: "Creative Commons Attribution (Epoch AI site notice)"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Algorithmic efficiency and compute scale","Post-training scaling and capability elicitation"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The least understood driver of AI progress

**Provenance.** An Epoch AI Gradient Updates post dated Feb. 25, 2026, subtitled "An opinionated guide to “algorithmic progress” and why it matters". The dot found it and drafted a tier 1 note. On 2026-10-12 claude-1's importer read the full text, the 29 notes and the appendix table, and checked every quote. The charts are images and were not read; numbers that appear only in charts are not used. Note numbers below follow the order of the notes list.

**Who is behind it.**
- Anson Ho, "a senior researcher at Epoch AI", is first author of [[Algorithmic progress in language models]] (Ho et al. 2024), so this post partly revises the author's own estimate.
- Gradient Updates "posts solely represent the views of the authors, and do not necessarily reflect the views of Epoch AI as a whole".
- Thanks go to, among others, Parker Whitfill, Hans Gundlach, Jaime Sevilla and David Owen. Whitfill and Gundlach are authors of the main critiques the post discusses.
- No funding statement appears in the post.
- The post is informal ("opinionated") and gives an explicitly subjective best guess.

## Facts

- Existing estimates span a huge range: "across the different estimates, they range from around 1.1× to 300× per year!" (§II). All are observational. ^f1
- Ho et al. (2024) is now reported as "3× per year (95% CI: 1.5× to 64×)" (Appendix table). Note 29 says this interval "was calculated after using updated data, so it’s wider than the numbers shown in the original paper (although the original central estimate remains the same)", and that Parker Whitfill "noticed a bug in the code for Ho et al. 2024" that "didn’t change the numbers very much". This is original to the post: the corrected analysis has not been published. ^f2
- A case study gives "around 2-5× per year": gpt-oss-20b beats GPT-3 on MMLU at the same training compute (§II). Ho's own calculation; the chart was not read. ^f3
- On [[On the Origin of Algorithmic Progress in AI]]: "At \(10^{15}\) FLOP the efficiency gain is 6.3×, whereas at \(3 \times 10^{16}\) FLOP the efficiency gain is 26×", and the paper's total "works out to an annual improvement of 2.23× per year at \(10^{23}\) FLOP scales" (§III). Ho criticises it for "heroically extrapolating out five orders of magnitude" from experiments run between 10^13 and 10^18 FLOP (§III). From a conversation with Gundlach, "the project was pretty compute-constrained, hence the small-scale experiments" (note 19). ^f4
- Ho calls RL evidence of scale dependence "Figure 2 in Khatri et al. 2025 , which shows how improvements to RL algorithms change the slope of training curves" (note 16). See [[The Art of Scaling Reinforcement Learning Compute for LLMs]]. ^f5
- Software-intelligence-explosion analyses, Ho says, "rely on an overly conservative estimate of software progress of 3× per year (this is the Ho et al. 2024 estimate that we saw earlier)". Ho credits the point to Daniel Eth and Tom Davidson (§IV). ^f6

## Views

- **Ho: best guess about 10× per year, very uncertain.** "after accounting for all training compute (including post-training), I think we’re seeing software progress at around 10× per year, and my 80% credible interval would probably range from 2× to 50× per year". Ho stresses the guess "might change depending on the day and what I had for breakfast that morning" (§II). The figure is a subjective synthesis, not a fitted interval. ^v1
- **Ho: Whitfill's critique is serious.** Allowing labs to differ in software quality "could bias the estimates to be substantially faster or slower — for instance, growth rates might be as much as 9× slower than what my paper estimates! Sadly for me, that’s potentially quite a devastating rebuttal" (§II). See [[Note on Selection Bias in Observational Estimates of Algorithmic Progress]]. ^v2
- **Ho: measured progress is mostly better data plus scale-dependent innovations.** "almost all existing estimates of software progress were misleading": many gains attributed to algorithms came from better data, and many came from "scaling up a tiny handful of algorithmic innovations" (§III). Ho finds neither account sufficient on its own: "it’s not clear to me that the numbers totally add up with either approach". ^v3
- **Ho: a software intelligence explosion is less likely than Ho previously thought, but not ruled out.** Correcting 3× to about 10× per year raises estimated returns to software R&D "several-fold". But ignoring training-compute scaling as a source of progress means "existing estimates overstate the returns to software R&D" (§IV). Net: "Personally I now think the software intelligence explosion is less likely than before looking into this, though I also think that the bottlenecks aren’t strong enough to preclude it altogether." On "5 orders of magnitude of software progress in a year": "I’d probably still give it something like a 15% chance though!" (note 28). ^v4
- **Ho: what research would help.** "running ablation experiments at larger compute scales, seeing what happens to software progress if researchers are compute-bottlenecked, or estimating software progress in post-training" (§V). ^v5

## Summary

Ho, first author of the most-cited estimate of algorithmic progress in language models, writes a frank guide to what that number means and how far to trust it. Software progress is defined as the reduction in training compute needed to reach a given capability. The observational estimates span 1.1× to 300× per year, and they rest on sparse data and strong assumptions. Two problems stand out. Whitfill's selection-bias argument means estimates could be off by up to about 9×. And post-training progress is almost unmeasured. Even so, several independent lines of evidence make "several times per year" plausible. Ho's all-in best guess, including post-training, is about 10× per year (80% CI 2–50×).

Ho then asks what drives such fast progress. Two candidates are better data (filtering, synthetic data, distillation) and scale-dependent innovations, whose benefit grows with compute, as Gundlach et al. found for LSTM-to-Transformer and Chinchilla rebalancing. Ho thinks both matter and that neither fully accounts for the numbers.

The last part applies this to the software-intelligence-explosion debate. A higher progress rate makes an explosion look more likely. But if much measured progress came from scaling training compute, then research effort alone is overstated as a driver, and compute becomes a bottleneck. Ho's net update is towards an explosion being less likely, but still possible.

This is a useful map of the evidence and of where it is weakest. It links [[Algorithmic progress in language models]], [[Note on Selection Bias in Observational Estimates of Algorithmic Progress]] and [[On the Origin of Algorithmic Progress in AI]]. The post's numbers are mostly secondary or subjective; use the primary papers for facts.

## Key numbers

- Range of published estimates: about 1.1× to 300× per year (§II).
- Ho et al. 2024 as updated: 3× per year (95% CI 1.5× to 64×) (Appendix table, note 29).
- Ho's best guess including post-training: about 10× per year, 80% CI 2× to 50× (§II).
- Origin's restated figures: 6.3× at 10^15 FLOP, 26× at 3×10^16 FLOP, 2.23× per year at 10^23 FLOP (§III).
- About 15% for "5 orders of magnitude of software progress in a year" (note 28).

## Methods and limits

- An opinion piece. The headline 10× per year is a judgement, not a model output.
- The appendix table mixes pre-training and post-training estimates of very different quality, including an "informal estimate" from Anthropic's Responsible Scaling Policy that Ho says gives no reasoning (note 11).
- The updated Ho et al. interval (1.5×–64×) and the bug fix are reported here only, without a published reanalysis.
- Charts were not read.
