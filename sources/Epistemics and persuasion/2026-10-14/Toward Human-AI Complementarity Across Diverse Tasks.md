---
type: source
kind: paper
title: "Toward Human-AI Complementarity Across Diverse Tasks"
author: ["Xu, Yuzheng","Dahmani, Annya","Blanchard, Matthew D.","Dern, Niclas","Nastase, Edy","Bianco, Francesca","Pavlovic, Maja","Krishna, Sukanya","Modesitt, Eric","Christ, Miranda Anna","Singh, Arth","Molinaro, Gaia","Sengupta, Sikata Bela","Pamarthi, Jaji","Menon, Arjun","Jain, Rishub"]
issued: 2026-04-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.04070"
arxiv: "2605.04070"
accessed: 2026-10-14
license: "CC BY 4.0"
tier: 2
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["Measuring human-AI complementarity"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Toward Human-AI Complementarity Across Diverse Tasks

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read main text and selected appendices. SPAR-supported preprint; one model, lay raters and reused benchmarks limit generalisation.

## Who is behind it

Multi-institution AI-safety preprint funded with recruiting infrastructure by SPAR Fall 2025; authors disclose extensive LLM assistance.

## Facts

- Best hybrid accuracy was “69.3%” versus 68.9% AI alone on 952 test items. Table 2. This is 0.4 percentage points, not evidence of large complementarity. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Authors report “inconsistent tie-breaking” affecting 14 items and defer correction. Section 3.1 footnote. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Baseline participants could use “the internet or other AI tools”. Appendix D.1.2. Thus human-alone does not mean tool-free human cognition. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3
- Subtask interface displays “the AI’s answer and a confidence indicator”. Appendix D.3.3. This contradicts Section 4.2's description of answering without viewing model answers. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f4

## Views

Authors identify confidence-based routing and catching model mistakes as bottlenecks. Useful diagnostic hypotheses; low weight for deployment gains, given low power and protocol inconsistencies. ^v1

Analyst: distinguish calibration from discrimination, and assistance that helps accept correct answers from assistance that catches wrong ones. Separate subgroup significance does not establish a interaction. ^v2

## Summary

The benchmark tests confidence-based routing and assistance across knowledge, factuality, reasoning and deception tasks. GPT-5-mini responses are aggregated, while human judgments supply comparison and potential fallback. Overall hybrid gains are small because the model usually outperforms human raters and confidence poorly locates cases where humans can rescue errors. Top-two assistance helps mainly when the model is already correct. The work is particularly useful as a diagnostic of oversight bottlenecks, but protocol details matter. Baseline raters may use internet and other AI tools, and the subtask interface displays proposed model answers despite a main-text description implying otherwise. Tie-breaking inconsistencies also affect subset selection.

## Key numbers

- Table2: N=952; 69.3% hybrid, 68.9% AI. §3.1: 14 affected items.

## Methods and limits

- One model, lay raters, small gains, protocol inconsistency and tool-permitted human baseline.

Draft’s additional limits: Twenty sampled model responses are aggregated. SimpleQA is excluded because model accuracy is near ceiling. Expert oversight, workflow costs and adversarial deployment were not established.

## Source check — 2026-10-14

- f1: verified (§4.2/Table 2, full test set). Best hybrid majority accuracy versus 68.9% AI, N=952, a .4-percentage-point gain. [Primary passage](https://arxiv.org/html/2605.04070v1).
- f2: verified (§3.1 footnote). Affects 14 low-confidence subset items; authors retain original results and defer correction. [Primary passage](https://arxiv.org/html/2605.04070v1).

- No selected fact correction. Reviewer additionally confirmed f3 in Appendix D.1.2 and f4 in D.3.3. HTML masthead says 13 Apr 2026 despite May-form identifier; use root helper/page submission metadata rather than infer date from ID.

## Versions and access routes

- [Source edition / access route](https://arxiv.org/abs/2605.04070).
- [Source edition / access route](https://arxiv.org/html/2605.04070v1).
