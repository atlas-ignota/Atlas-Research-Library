---
type: "source"
kind: "paper"
title: "Learning and Forgetting Unsafe Examples in Large Language Models"
author: ["Zhao, Jiachen","Deng, Zhun","Madras, David","Zou, James","Ren, Mengye"]
issued: "2023-12-20"
publisher: "arXiv"
link: "https://arxiv.org/abs/2312.12736"
arxiv: "2312.12736"
accessed: "2026-10-18"
license: "arXiv.org perpetual non-exclusive license"
tier: 3
areas: ["The field"]
topics: ["Developer funding for external AI safety research"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Learning and Forgetting Unsafe Examples in Large Language Models

**Provenance.** Read abstract, introduction, conclusions/limitations and funding acknowledgment of arXiv v2 (July 3, 2024), linked as an output by Microsoft's AFMR project page. Bibliography verified with bib; issued is the original submission date, not this revision. No full technical-results audit performed.

**Who is behind it.** Academic ML authors with partial Microsoft AFMR support. The acknowledgement prints DZ, whereas the author is Zhun Deng; retained exactly in the quote below.

## Facts

- Acknowledgments state "MR and DZ receive partial support" from Microsoft's AFMR programme (Acknowledgments, v2). Original funding acknowledgment, July 2024 edition; MR is Mengye Ren. It provides no amount or grant terms. ^f1
- The paper proposes "ForgetFilter" for screening unsafe fine-tuning data using forgetting signals (Abstract/Introduction). Original research output, not evidence of deployment or programme-wide impact. ^f2

## Views

- The authors argue post-training safety can be undermined by customized fine-tuning. They warn filtering may fail on new unsafe examples outside the safe training set (Limitations). ^v1
