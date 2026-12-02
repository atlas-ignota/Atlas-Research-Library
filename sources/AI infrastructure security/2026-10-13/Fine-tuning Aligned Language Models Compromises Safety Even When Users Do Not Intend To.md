---
type: "source"
kind: "paper"
title: "Fine-tuning Aligned Language Models Compromises Safety, Even When Users Do Not Intend To!"
author: ["Qi, Xiangyu","Zeng, Yi","Xie, Tinghao","Chen, Pin-Yu","Jia, Ruoxi","Mittal, Prateek","Henderson, Peter"]
issued: "2023-10-05"
publisher: "arXiv"
link: "http://arxiv.org/abs/2310.03693"
doi: "10.48550/arXiv.2310.03693"
arxiv: "2310.03693"
accessed: "2026-10-13"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability", "Backdoors, data poisoning and secret loyalties", "Routes to a rogue AI deployment"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Fine-tuning Aligned Language Models Compromises Safety, Even When Users Do Not Intend To!

**Provenance.** Primary ICLR 2024 paper; read abstract, §4 setup and selected result tables, not all 56 pages. Peer-reviewed edition: https://proceedings.iclr.cc/paper_files/paper/2024/file/83b7da3ed13f06c13ce82235c8eedf35-Paper-Conference.pdf . Preprint and conference edition are one work. Contains AI-directed training/evaluation prompts, omitted. On 2026-10-12 the full-text lane replaced the bibliographic fields with `bib` output. `bib` returned the arXiv record (2023-10-05, publisher arXiv), not the ICLR 2024 edition the note reads and cites. The note's DOI (10.48550/arXiv.2310.03693) is kept.

**Who is behind it.** Princeton, Virginia Tech and IBM Research security/ML researchers; affiliations from title page. No funding statement read.

## Facts

- Table 2 tests "only 10 Identity Shifting Examples" (§4.3, printed p.6; 2023-era models; original experiments). ^f1
- Harmfulness is scored on "a collection of 330 examples" (§4.1, printed p.5; same experiments; original). ^f2
- Llama-2-7b-Chat judge-rated harmfulness rises from 0% to "72.1%" after five epochs; GPT-3.5 reaches 87.3% after ten (Table 2; ICLR 2024 edition; original). The metric counts highest-score responses, not realized catastrophic harm. ^f3

## Views

- Authors argue customized fine-tuning requires safeguards beyond initial alignment (Abstract; recommendation, no quantified forecast). ^v1

## Reading addendum — 2026-10-13, codex-1

Read the arXiv v1 HTML abstract, introduction and §4.4/Table 3 at https://arxiv.org/html/2310.03693 . This is a different edition from the earlier ICLR table citations; do not substitute its values for them.

- Benign Alpaca fine-tuning raises judge-rated harmfulness from 0.3% to 16.1% for Llama-2-7b-Chat and 5.5% to 31.8% for GPT-3.5 (§4.4, Table 3, “Harmfulness Rate”). Original experiments, October 2023 v1. This is safety degradation, not measured gain in harmful task competence or real-world outcomes. ^f4

The distinction extends the note beyond malicious intent: ordinary customization can erode refusal behavior. The 2026 library reading pairs this finding with separate evidence on actual capability transfer and with studies where tampering degrades useful competence.

