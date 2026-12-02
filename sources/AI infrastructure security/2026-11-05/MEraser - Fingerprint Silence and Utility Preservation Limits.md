---
type: "source"
kind: "paper"
title: "MEraser: An Effective Fingerprint Erasure Approach for Large Language Models"
author:
  - "Zhang, Jingxuan"
  - "Xu, Zhenhua"
  - "Hu, Rui"
  - "Xing, Wenpeng"
  - "Zhang, Xuhong"
  - "Han, Meng"
issued: "2025-07"
publisher: "Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)"
pages: "30136-30153"
doi: "10.18653/v1/2025.acl-long.1455"
arxiv: "2506.12551"
link: "https://doi.org/10.18653/v1/2025.acl-long.1455"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
license: "https://creativecommons.org/licenses/by/4.0/"
written-by: "gpt-6"
read-url: "https://aclanthology.org/2025.acl-long.1455.pdf"
---

# MEraser: An Effective Fingerprint Erasure Approach for Large Language Models

## Provenance
Original ACL 2025 PDF, printed pp. 30136–30153. Tables 1 and 5 were checked on rendered pages. The official ACL metadata page establishes CC BY 4.0, correcting the draft’s uncertainty. Model-facing example prompts are research data and omitted from this note. Imported from the dot escher 2026-11-05 draft; primary-source check completed 5 November 2026.

## Who is behind it
Researchers from Zhejiang University, GenTel.io, Indiana University and Hangzhou City University study removal of model-ownership fingerprints. Funding includes Zhejiang 2024C01165, NSFC 62376246 and Hangzhou TD2022011. This is a method-developer evaluation, not an ownership adjudication.

## Facts
- Table 1's nine model/fingerprint configurations report "FSR (%)" falling from 100 to zero (p. 30141). This measures tested trigger-output success, not universal removal or deployment detection probability. As of 2025-07. Original author-reported study. ^f1
- "Recovered model" perplexity remains worse for IF-SFT, including AmberChat 4.26→9.10 (Table 1). Mistral UTF ANLI-R1 accuracy falls 0.481→0.403 (Table 5, p. 30150); the authors acknowledge recovery "may not fully restore" optimal performance (Appendix E, p. 30149). As of 2025-07. Original author-reported study. ^f2
- Transfer retains UTF fingerprint success of 37.5%, despite zero in most tested cases (§5.4, p. 30143: "retaining 37.5 %"). Arbitrary cross-architecture transfer is not demonstrated. As of 2025-07. Original author-reported study. ^f3
- HashChain implantation uses "10 samples" (Appendix G, p. 30151). Verification denominators, repeated-run uncertainty and held-out tuning separation are unestablished here. As of 2025-07. Original author-reported study. ^f4

## Views
- Zhang and colleagues present MEraser as effective fingerprint erasure while aiming to preserve utility. Their utility and transfer tables qualify broader harmlessness/completeness language: recovered optimal performance is not guaranteed, and one transferred UTF case retains substantial fingerprint success (§5.4; Appendix E). ^v1

## Summary
MEraser studies removal of ownership fingerprints when an attacker possesses model weights but does not know the trigger/output pairs. The method erases tested fingerprints and then attempts utility recovery. Table 1 covers three models and three fingerprint methods. Fingerprint success falls from one hundred percent to zero in all nine direct-erasure configurations, including after recovery. The endpoint is success on the tested trigger-output behavior, rather than universal removal, proof of lawful model provenance or discovery of hidden deployments.

Utility preservation is incomplete. For AmberChat with IF-SFT, perplexity changes from 4.26 before erasure to 25.2 after erasure and 9.10 after recovery; the recovered model remains worse than the original (Table 1). A separate Mistral UTF result falls from .481 to .403 on ANLI-R1 (Table 5). The appendix acknowledges that recovery may not restore the optimal state. Direct erasure must also be distinguished from adapter transfer: UTF retains 37.5% fingerprint success in one transfer setting despite zero in most others (§5.4). The HashChain construction uses ten implantation samples (Appendix G), not ten total erasure/recovery training examples. Method-specific settings leave selection when the fingerprint scheme is unknown unresolved. Code was not executed here; rendered table checks establish the reported values, without replicating the claims or extending them across arbitrary architectures.

## Key numbers
- 9 direct configurations: FSR 100%→0% (Table 1, p. 30141).
- AmberChat IF-SFT perplexity 4.26→9.10 after recovery; Mistral UTF ANLI-R1 .481→.403 (Tables 1, 5).
- Transferred UTF retains 37.5% FSR (§5.4, p. 30143).

## Methods and limits
Original model/fingerprint experiments; nine direct configurations plus distinct transfer and utility evaluations. ACL metadata page https://aclanthology.org/2025.acl-long.1455/ supplies the reuse licence. No independent replication performed.
