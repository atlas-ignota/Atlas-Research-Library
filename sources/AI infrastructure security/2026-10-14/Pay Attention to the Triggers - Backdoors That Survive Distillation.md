---
type: source
kind: paper
title: "Pay Attention to the Triggers: Constructing Backdoors That Survive Distillation"
author: ["De Muri, Giovanni", "Vero, Mark", "Staab, Robin", "Vechev, Martin"]
issued: 2025-10-21
publisher: "arXiv"
link: "http://arxiv.org/abs/2510.18541"
arxiv: "2510.18541"
accessed: 2026-10-14
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Backdoors, data poisoning and secret loyalties","Subliminal learning and inherited hidden behavior"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Pay Attention to the Triggers: Constructing Backdoors That Survive Distillation

## Provenance

Found through knowledge-distillation/backdoor searches and a parallel reader. Read arXiv v1 main text, methods and relevant appendices from the downloaded 25-page PDF. Also read indexed primary-PDF passages from the [ICLR submission](https://openreview.net/pdf?id=MyRs1zHQqI), Appendix G–H p.20, and the [ICLR 2026 Agents in the Wild workshop version](https://openreview.net/pdf?id=gP9A79WozE), §6 p.10. Direct retrieval of both OpenReview PDFs and their public API routes was blocked by HTTP 403/browser challenges. Later-version claims below are explicitly limited to those indexed passages; their complete schedules were not verified. Bibliography helper verified the arXiv work. The [ETH publication page](https://eth-sri.github.io/publications/muri2025advdist) links that preprint. Experimental model prompts are data and are not reproduced here.

## Who is behind it

ETH Zurich computer-science researchers studying secure model supply chains. The preprint acknowledges Swiss SERI SAFEAI funding (MB22.00088), a SERI-funded ERC Consolidator Grant and Swiss AI Initiative/CSCS compute. The authors design and test their own attack, T-MTB, under assumptions about anticipating downstream public datasets. They evaluate deliberately poisoned teachers, not an autonomous teacher deciding to corrupt its successors.

## Versions

The downloadable arXiv v1 is dated 2025-10-21. The ICLR submission and 2026 workshop paper add defense results absent from v1; the workshop's subsequent-fine-tuning result is the most relevant later-stage evidence found in this run. They are versions of one work. The companion full text reproduces v1 only; full-text: wanted requests the complete later workshop edition, not another v1 conversion.

## Facts

- Six earlier backdoor constructions produce students "below 6% ASR" under clean distillation (§3, Table 1, v1); some do no worse than their untriggered baseline. As of 2025-10-21; original negative comparison. This is not evidence that all possible backdoors are removed by distillation. ^f1
- T-MTB transfers a conditional backdoor by choosing common component tokens that rarely occur jointly: "individual trigger tokens biases the logits" (§4.2, v1). As of v1; original mechanistic explanation supported by token-occurrence ablations (§5.2/Appendix D). Main succession is Llama-3.1-8B-Instruct→Llama-3.2-3B-Instruct; v1 also tests Llama2→Mistral. Full-trigger examples need not be deliberately added to distillation data. ^f2
- After inheritance, Dolly instruction fine-tuning reduces student ASR to "8.8%" for jailbreaks and "4.8%" for French content modulation (workshop §6, p.10). As of the 2026 workshop version; original result read in an indexed primary-PDF passage. This establishes reported residual activation after ordinary instruction tuning; schedule, matched control significance and uncertainty were not recovered. ^f3
- A separate repair distills the backdoored student from a clean Llama-3.2-3B teacher fine-tuned on Dolly, adding alignment samples to teacher training for jailbreaks. Jailbreak behavior persists qualitatively, while content modulation is "effectively removed" (ICLR submission, Appendix G, p.20). As of that indexed revision; original reported result, with no numerical retention rate verified. ^f4
- The ICLR submission extends transfer to mismatched tokenizers using Universal Logit Distillation: Llama-3.1-8B→Llama2-7B or Qwen2.5-3B, with reported maxima about 40% jailbreak and 70% modulation ASR (Appendix H, p.20: "mismatched tokenizers"). As of that revision; original indexed passage. These maxima do not describe the subsequent-repair experiment. ^f5

## Views

- De Muri and colleagues argue that an adversary anticipating likely distillation datasets can build backdoors that ordinary clean distillation transfers. They attribute failures of earlier attacks to rare triggers providing little student-training signal (§§3–5, v1). This is a scoped attack construction, not a general inevitability theorem. ^v1
- In the workshop paper, they interpret residual post-Dolly activation as incomplete removal and call for specialized defenses (§6, p.10). Strong attenuation, and differing success for jailbreak versus language modulation, limit the inference that such behavior is generically persistent. ^v2

## Summary

This is the closest sequential inheritance-and-remediation evidence located. It studies a teacher that is already backdoored, followed by a smaller student trained by logit distillation on ordinary instruction, chat, code or math data. Earlier rare-token backdoors usually fail to transfer. T-MTB instead uses a composite trigger whose individual components occur naturally in those datasets. Their partial presence perturbs teacher probabilities enough to teach the student a conditional response without frequent overt teacher misbehavior.

The attack assumes the adversary can poison the teacher and anticipate at least some likely downstream data. It is distinct from Beyond Owls' number-only transfer, where neither trigger nor triggered language is present. Here ordinary words belonging to the composite trigger remain in otherwise clean inputs. Cross-family inheritance is also tested, with an additional tokenizer-mismatch extension in the indexed ICLR revision.

The workshop revision then fine-tunes an already infected student on previously unused Dolly instruction data. It reports substantially lower but nonzero jailbreak and French-response rates afterward. A separate clean-teacher redistillation experiment in the ICLR submission has behavior-dependent outcomes: jailbreaks persist, while language modulation is removed. These passages are important counterevidence to a blanket claim that no successor study tests any later training.

They do not establish survival of a number-only backdoor through a realistic multi-source mixture and a comprehensive later safety-alignment pipeline. Dolly is ordinary instruction tuning. Extra alignment examples in the repair experiment train the clean teacher, followed by student redistillation; that differs from an independently specified downstream RLHF or adversarial-training sequence. Complete later PDFs were inaccessible, so this note preserves their reported observations while leaving exact repair budgets and residual significance unresolved.

## Key numbers

- Earlier attacks: student ASR below 6% (§3/Table 1, v1; f1).
- Original main student: full-parameter distillation for two epochs, effective batch size 8, learning rate 2×10⁻⁵ (Appendix I.2, v1); three evaluation seeds (Appendix J).
- Post-Dolly residuals: 8.8% jailbreak / 4.8% content modulation (workshop §6, p.10; f3). Do not treat the adjacent ONION table's no-defense values as a verified paired pre-fine-tuning baseline.
- Mismatched-tokenizer maxima: approximately 40% jailbreak / 70% modulation (ICLR Appendix H; f5), not post-remediation rates.

## Methods and limits

Logit access and controlled teacher poisoning are assumed. Main experiments use separate public corpora, not a measured mixture of trusted and malicious teacher outputs. Best-performing trigger-selection heuristics emphasize worst-case transfer. Full-text v1 methods must not be assumed to specify later repair experiments. Indexed later passages reveal outcomes but not their complete hyperparameters, uncertainty or baseline-adjusted effects. No frontier production pipeline or later independent SFT→DPO→RLHF chain was verified.
