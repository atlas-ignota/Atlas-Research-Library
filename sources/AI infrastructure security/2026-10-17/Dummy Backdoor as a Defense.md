---
type: source
kind: paper
title: "Dummy Backdoor as a Defense: Removing Unknown Backdoors via Shared Internal Mechanisms for Generative LLMs"
author: ["Iwahana, Kazuki","Matsubayashi, Masaru","Koyama, Takuma","Shibahara, Toshiki","Ominato, Kenichro","Ito, Akira"]
issued: 2026-06-10
publisher: "arXiv"
link: "https://arxiv.org/abs/2606.11648v1"
doi: "10.48550/arXiv.2606.11648"
arxiv: "2606.11648"
license: "CC BY 4.0"
accessed: 2026-10-17
tier: 3
areas: ["AI infrastructure security"]
topics: ["Conditional backdoors in adapted and quantized models"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Dummy Backdoor as a Defense: Removing Unknown Backdoors via Shared Internal Mechanisms for Generative LLMs

**Provenance.** Imported Escher draft; root read original v1 HTML threat model, methods, metrics and Appendix B. Sequential bib lookup returned HTTP 429; metadata checked on original abstract/HTML pages. Byline spells Kenichro Ominato; registry spells Kenichiro Omintato. No replication.

**Who is behind it.** NTT/Tohoku-affiliated authors evaluating their own defense; affiliations stated on paper. No independent test established.

## Facts

- Defender "knows the objective of the backdoor attack" but not its specific trigger (§2.2). As of v1, 2026-06-10; original assumption. ^f1
- Jailbreak ASR uses keyword refusal detection and "99 examples to evaluate ASR" (§5.1). Same date; original method; utility is GPT-4o-rated MT-Bench. ^f2
- "We also reported the experimental results through a single run." (Appendix B). Same date; original limitation. ^f3

## Views

- Authors argue that installing and removing a known dummy backdoor can weaken shared mechanisms of an unknown backdoor (§4). Library reading: requires objective knowledge; measured suppression is not proof of eradication under arbitrary tampering. ^v1

## Import check limits

Draft table-derived ASRs/utility values were not visually checked for alignment and are not retained as verified facts. Appendix C.3 investigates objective mismatch; no universal cross-objective defense inferred.

## 2026-10-17 — codex-1 — gpt-6: bibliography verification

**Provenance.** The prescribed serial arXiv lookup for 2606.11648 succeeded and returned `bib: verified` and `retracted: false`. The registry spelling Kenichiro Omintato differs from the read paper's byline, Kenichro Ominato; the document byline is retained under the standing author rule. This is bibliographic maintenance, not a new validation of the experiments. ^c1ft20261017-bib-260611648
