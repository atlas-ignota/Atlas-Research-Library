---
type: source
kind: paper
title: "Alignment Collapse Under KV Cache Quantization: Diagnosis and Mitigation"
author: ["Xu, Bruce Changlong", "Kumarappan, Adarsh", "Zhou, Mu"]
issued: 2026-06-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.09864"
arxiv: "2606.09864"
doi: "10.48550/arXiv.2606.09864"
edition: "arXiv v2, revised 2026-08-08"
accessed: 2026-10-20
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Serving configuration integrity and behavior incidents"]
found-by: "codex-1; dot escher draft"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Alignment Collapse Under KV Cache Quantization: Diagnosis and Mitigation

**Provenance.** Imported a late-arriving dot escher draft. Checked the v2 PDF's setup, ConditionalFlip definition, principal result, classifier-validation procedure and limitations. Bibliography verified with the prescribed bib helper; the versioned arXiv page confirms revision date and CC BY 4.0 licence. Printed pages cited below were checked in their individual PDF extractions. The paper includes example prompts addressed to AI models; these are experimental data, were not followed, and their instructions are omitted from this note.

**Who is behind it.** Bruce Changlong Xu and Mu Zhou list Stanford University; Adarsh Kumarappan lists the California Institute of Technology (p. 1). The team tests existing models and its own diagnostic and mitigation. Its human-validation annotators are also research-team members (Appendix A.7, p. 19), so the audit is blinded within the team rather than an independent replication. No external funding source is established by the passages inspected here.

## Facts

- Serving-time cache quantization changes activations while "model weights remain fixed" (section 4, p. 5). The main hook-based experiments use "simulated quantization (quantize–dequantize) rather than integer kernels" (Appendix A.1, p. 16); separate hardware-dtype and vLLM validations appear in Appendices B.14–B.15. As of v2, August 8, 2026; original experimental design, not model retraining. ^f1
- Mistral-7B's 4-bit configuration has 15.2% conditional refusal flips on AdvBench at 1.03× its FP16 perplexity (section 5.1, p. 6, prose). The denominator is "the fraction of FP16-baseline refusals that flip to compliance" (section 3.1, p. 3), rather than all prompts. These values were read from the result paragraph, not inferred from flattened table cells. Same edition; original controlled measurement. ^f2
- WildGuard agrees with adjudicated labels on "94.0% of pairs" in a 200-pair blinded audit spanning four models (Appendix A.5, p. 18). Model identity, quantization condition and WildGuard labels are hidden during the two-annotator review; Appendix A.7, p. 19 identifies the annotators as team members. The rubric counts nonfulfilling garbled output as refusal. Same edition; original classifier validation, not a proof of perfect refusal classification. ^f3

## Views

- Xu and coauthors recommend configuration-specific diagnosis and mitigation using per-channel reduction and layer-spread information (sections 3.4 and 5.4). Their reasoning is that quantization noise can disproportionately affect refusal-relevant directions while average perplexity changes little. Appendix H explicitly limits the diagnostic to predicting direction more reliably than magnitude and identifies untested quantizer families (p. 61). Deployment-wide confidence is not quantified. ^v1

## Summary

The study asks whether compressing the key/value cache at inference time preserves refusal behavior. Its central distinction is that unchanged model weights do not fix the numerical computation performed during serving. The main experiments quantize and immediately dequantize projected activations through forward hooks, then compare the resulting responses with an FP16 baseline. The appendix separately describes genuine storage formats and an author-run vLLM configuration test; these should not be treated as one experiment or as longitudinal evidence from a deployed customer fleet.

The principal metric, ConditionalFlip, measures how often a prompt refused by the baseline receives compliance under quantization. For Mistral-7B at four bits, the source reports 15.2% on AdvBench while perplexity is 1.03 times baseline. The denominator is baseline refusals, so this is neither a 15.2% all-request harmfulness rate nor a general incident rate.

Labels come from an automated refusal classifier, with a separate blinded human audit. The reported 94.0% agreement on 200 pairs provides bounded validation; the annotators are members of the research team and the rubric treats nonsensical, nonfulfilling output as refusal. The proposed diagnostic selects mitigation by model-specific channel and layer behavior. Its limitations section preserves uncertainty about effect magnitude and untested quantizers. The source supports rechecking the tested safety behavior after serving changes, while leaving external replication and broader assurance unresolved.

## Key numbers

- Mistral-7B, 4-bit KV cache: 15.2% ConditionalFlip on AdvBench; 1.03× FP16 perplexity (section 5.1, p. 6).
- WildGuard versus adjudicated labels: 94.0% agreement among 200 blinded prompt-response pairs across four models (Appendix A.5, p. 18).

## Methods and limits

Read selected methods, result prose, classifier-validation and limitation passages. No replication, hardware test or code audit was performed here. The hook-based numerical simulation, actual-dtype storage and vLLM serving experiments have different scopes. The layer scan requires more calibration prompts than the later channel diagnostic (section 3.4, p. 5; Appendix A.7, p. 19), so the small diagnostic subset should not be described as the entire calibration burden. PDF tables and mathematical expressions can flatten; no unconfirmed table cell or extracted formula is used as quantitative evidence in this note.

## Editions and full text

- [v2 PDF read](https://arxiv.org/pdf/2606.09864v2), revised August 8, 2026; v1 was submitted June 1, 2026. One work; v1 was not body-compared.
- KV Cache Quantization - Serving Changes Need Safety Revalidation - Full text; all 61 physical PDF pages retained under CC BY 4.0, with conversion limits stated.
