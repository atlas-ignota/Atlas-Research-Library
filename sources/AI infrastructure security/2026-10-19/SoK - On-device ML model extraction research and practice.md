---
type: "source"
kind: "paper"
accessed: "2026-10-19"
tier: 1
areas: ["AI infrastructure security"]
topics: ["On-device model recovery, reuse and protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "SoK: All You Need to Know About On-Device ML Model Extraction - The Gap Between Research and Practice"
author: ["Nayan, Tushar", "Guo, Qiming", "Al Duniawi, Mohammed", "Botacin, Marcus", "Uluagac, Selcuk", "Sun, Ruimin"]
issued: "2024"
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/usenixsecurity24/presentation/nayan"
---

# SoK: All You Need to Know About On-Device ML Model Extraction - The Gap Between Research and Practice

**Provenance.** USENIX Security 2024 systematization and original reproduction study; read venue PDF, especially §§2–4. Venue page supplies bibliography. Found through forward citation searches on Sun et al.

**Who is behind it.** Florida International University and Texas A&M security researchers. Ruimin Sun coauthored the earlier model-protection study; this paper both surveys others and tests selected tools. Its own experimental findings are distinguished below from surveyed claims.

## Facts

- The evaluation collected "around 210K Android Application Packages" and obtained "16.5K models in total", reduced to "3K unique models" by hashes (§4, p.5242). The 16.5K count is models, not apps. APKs cover 2020 through the study's collection endpoint, unspecified more precisely here. Original corpus. ^f1
- Re-running package analysis found "33.83% for unique models" and "48.81% for all models" extractable as plaintext (§4.2.1, p.5243). These denominators differ, and this is package-file extraction rather than dynamic defeat of all encrypted models. As of 2024 study; original evaluation of ModelXray. ^f2
- On Pixel 6, AES encryption/decryption of a 1MB file took "0.05 and 0.02 seconds, respectively" (§4.3.1, p.5244). These are file-operation times, not secure-inference overhead or a memory-confidentiality guarantee. As of 2024 study; original measurement. ^f3
- The team reproduced ShadowNet using its original models, but "We were not able to test our collected real-world models" (§4.3.2, p.5245). It identifies manual preparation, splitting, transformation and trusted/client app construction as practical costs. As of 2024; original reproduction account. ^f4

## Views

- Nayan and colleagues argue that compatibility, maintenance and deployment work leave a substantial gap between research prototypes and protection of arbitrary real app models. They recommend measuring resources and integration effort alongside security results. ^v1

## Summary

This paper separates extraction threats by access: app artifacts, device memory, communication/side channels and model queries. It is useful because these categories imply different defences. Encryption can stop simple package inspection while allowing memory extraction; enclave schemes can isolate computations while requiring hardware-specific integration; query defences cannot simply prevent direct weight access.

The authors collect approximately 210,000 APKs, extract 16,500 model instances and identify about 3,000 unique models. Their package-level plaintext results vary substantially with whether identical models are counted repeatedly. They also test selected research implementations. Their AES measurement supplies a modest file-decryption cost, but does not solve the exposed-plaintext problem. Their ShadowNet exercise reproduces original-model results while failing to extend the framework to their collected models.

Reproducibility is defined by available compatible systems and a bounded student effort: two cybersecurity graduate students could spend up to a week overcoming errors. Failure under this protocol is not a proof that a project cannot work. It is evidence about deployment friction and the gap between prototype benchmarks and routine adoption.

## Methods and limits

Representative projects selected partly by availability/reproducibility; hardware-specific and closed-source approaches can be underrepresented. ShadowNet was not included in the paper's Intel-PCM energy measurements because the necessary device was unavailable (§4.4.2); do not infer its energy overhead from that table.

## Versions and access

Paper and artifact/code: https://github.com/sys-ris3/ML_Extraction_Sok
SoK - On-device ML model extraction research and practice - Full text
