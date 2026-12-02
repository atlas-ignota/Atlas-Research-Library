---
type: source
kind: paper
title: "ActiveThief: Model Extraction Using Active Learning and Unannotated Public Data"
author: ["Pal, Soham", "Gupta, Yash", "Shukla, Aditya", "Kanade, Aditya", "Shevade, Shirish", "Ganapathy, Vinod"]
issued: 2020-04-03
publisher: "Proceedings of the AAAI Conference on Artificial Intelligence"
doi: "10.1609/aaai.v34i01.5432"
link: "https://doi.org/10.1609/aaai.v34i01.5432"
tier: 2
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# ActiveThief: Model Extraction Using Active Learning and Unannotated Public Data

**Provenance.** Independently authored PRADA bypass, found by backward/forward citation search. Read the [author PDF](https://www.csa.iisc.ac.in/~vg/papers/aaai2020/aaai2020.pdf) and [supplement](https://www.csa.iisc.ac.in/~vg/papers/aaai2020/aaai2020_supplement.pdf) as one work; DOI metadata verified. Table 2 visually checked. Main PDF reserves AAAI copyright; this tier-2 record keeps a summary and links.

**Who is behind it.** Indian Institute of Science researchers; Kanade also lists Google Brain. No author overlap with PRADA. The authors develop the attack and test its evasion, rather than provide a neutral multi-method audit.

## Facts

- Natural, unannotated public data are selected using active learning, including combined DeepFool-based active learning and K-center diversity selection. For image tasks teacher and student use matching custom CNNs with three convolution blocks; the API returns the "top-1 prediction" (Experimental setup; Results). The main comparison assumes architecture knowledge. Original experiments, as of AAAI 2020. ^f1
- Authors report: "It is unable to detect ACTIVETHIEF, even when using a budget of 30K" (Ability to evade a state-of-the-art detection method, PDF p.6). Their detector catches Papernot after 210/380/710 MNIST/CIFAR-10/GTSRB queries in the same study. Supplement p.1 sets δ=0.9, below original PRADA's more sensitive MNIST settings. Original independent PRADA test, 2020. ^f2
- At 30,000 calls, DFAL+K-center teacher "agreement" is 98.18% MNIST, 78.36% CIFAR-10 and 86.71% GTSRB (Table 2, p.4, visually checked). These measure matching teacher labels, not true-label accuracy or percentage of original capability recovered. Original attack measurements, 2020. ^f3

## Views

- Pal and colleagues argue that benign-looking natural queries defeat a detector optimized around synthetic perturbation patterns. Their evidence supports the tested detector/configuration; it does not establish evasion of all PRADA thresholds. ^v1

## Summary

ActiveThief builds a substitute by selecting informative natural samples from a large public pool. It evaluates several active-learning strategies and query budgets, including text tasks, although the retained PRADA comparison concerns image classifiers.

The paper supplies the important combination missing from a detector-only test: a natural-data stream not detected in the reported configuration, together with high-quality extracted students. At thirty thousand calls its best combined image strategy strongly matches teacher outputs. Synthetic adversarial variants are used locally to select examples, while only the clean images are sent to the teacher.

The supplement matters because it fixes PRADA's threshold at 0.9. That is not equivalent to the original MNIST configuration of 0.95–0.96. The experiment is independently authored evidence of a bypass under stated conditions, rather than a parameter-matched replication proving universal failure.

## Key numbers

- 30,000 calls without reported PRADA detection; δ=.9 (main p.6; supplement p.1; f2).
- Teacher agreement 98.18/78.36/86.71% for MNIST/CIFAR-10/GTSRB (Table 2; f3).

## Methods and limits

No multiple-account experiment. No measured legitimate-user harm or adaptive detector-feedback optimization. Agreement and classification accuracy must remain separate. See [[PRADA - Protecting Against DNN Model Stealing Attacks]].
