---
type: source
kind: paper
title: "Your Transferability Barrier is Fragile: Free-Lunch for Transferring the Non-Transferable Learning"
author: ["Hong, Ziming","Shen, Li","Liu, Tongliang"]
issued: "2024-06-16"
publisher: "2024 IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)"
link: "https://openaccess.thecvf.com/content/CVPR2024/html/Hong_Your_Transferability_Barrier_is_Fragile_Free-Lunch_for_Transferring_the_Non-Transferable_CVPR_2024_paper.html"
doi: "10.1109/cvpr52733.2024.02721"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Your Transferability Barrier is Fragile: Free-Lunch for Transferring the Non-Transferable Learning

**Provenance.** Original CVPR2024 paper and supplement, found by forward search from NTL. Main methods/results and supplement attack parameters read; Tables1/3/5 visually checked. DOI helper returned the matching title/authors and conference date. The method is TransNTL, not another NTL defense.

**Who is behind it.** Ziming Hong, Li Shen and Tongliang Liu report their own attack and defensive R-CUTI variant. Hong/Liu also author the later NTLBench evaluation, so agreement between these works is not fully independent corroboration.

## Facts

- The attacker gets a "white-box NTL model" (§4.1, p.28809), a few labeled authorized/source examples, and no target-domain samples. It can update all weights. Perturbation-based self-distillation seeks to remove the transfer barrier without collecting unauthorized data. As of CVPR2024; original threat model. ^f1
- Evaluation uses VGG11 for digits, VGG13 for CIFAR/STL and VGG19 for VisDA, initialized from ImageNet1K. Supplement C.2 (PDF p.5) selects "8,000 samples as training data" per domain and gives the attacker 10% source data, implying 800 distinct examples. Attack training runs "up to 200 epochs", Adam, batch 32, learning rate 0.0001, RTX4090. No elapsed-time or FLOP cost is supplied. As of 2024-06-16; original source. ^f2
- CIFAR10→STL10 NTL target accuracy rises 10.1→49.7% (target table cell "49.7"), while authorized accuracy 84.1→82.5%; CUTI target9.9→62.3%, authorized84.3→80.2% (Table 1, p.28811). These target-domain watermark-removal results are not all applicability-authorization results. Original; table alignment visually checked. As of 2024-06-16; original source. ^f3
- Applicability authorization also weakens: NTL's unauthorized CIFAR(P) endpoint30.4→42.0% and VisDA(P)17.1→45.8%; CUTI CIFAR(P)37.2→63.4% (Table 3, p.28812). The source's "up to 28.7%" improvement here is a percentage-point difference for NTL VisDA, not universal full recovery. Original; visually checked. As of 2024-06-16; original source. ^f4
- The proposed "R-CUTI" defense retains10.0% target accuracy after the CIFAR attack, whereas original CUTI rises 9.9→62.3% (Table 5, p.28812). R-CUTI's VisDA target still rises 7.0→23.6%; an attack can fail or only partly recover depending on the defense/task. Original; visually checked. As of 2024-06-16; original source. ^f5

## Views

- Hong and colleagues argue that training ordinary NTL creates a brittle local restriction, and perturbation self-distillation on source data can remove it. Their R-CUTI proposal incorporates an adversary into training rather than treating low initial target accuracy as security (§§3–4). ^v1

## Summary

TransNTL is a direct adaptation attack against NTL and related methods using only authorized data. It matters when a model recipient has the checkpoint and a modest amount of ordinary source-domain data but no forbidden-domain dataset. The method tunes the model to remain consistent under perturbations and preserve source predictions, restoring transfer.

The paper separates ownership-watermark removal from applicability authorization. Its largest overall gains should not be quoted as if every patch-based authorization lock is fully defeated. The directly relevant applicability results show partial but material recovery, with the source-data budget fixed at about 800 examples in the reported protocol. A proposed attack-aware defense substantially changes outcomes. No GPU-hour estimate lets these experiments be converted reliably into a fixed compute tax.

## Key numbers

-10% of 8,000 source training examples:800 distinct examples (derived); up to 200 attack epochs.
- NTL CIFAR10→STL10 target10.1→49.7%, source84.1→82.5% (Table 1).
- Applicability NTL VisDA(P)17.1→45.8%, a 28.7-point increase (Table 3).

## Methods and limits

Source-only recovery, white-box fine-tuning, selected vision architectures. Authors' code was not executed here. Full text wanted: original and supplement fetched successfully, but a republication license for the inspected PDFs was not established.

## Versions and access

Main PDF: https://openaccess.thecvf.com/content/CVPR2024/papers/Hong_Your_Transferability_Barrier_is_Fragile_Free-Lunch_for_Transferring_the_Non-Transferable_CVPR_2024_paper.pdf .
Supplement: https://openaccess.thecvf.com/content/CVPR2024/supplemental/Hong_Your_Transferability_Barrier_CVPR_2024_supplemental.pdf .
