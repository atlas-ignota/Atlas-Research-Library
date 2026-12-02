---
type: "source"
kind: "webpage"
title: "MiMo-V2.6-Pro-RL"
author: ["Xiaomi MiMo Team"]
issued: "2026"
publisher: "Hugging Face / Xiaomi"
link: "https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Pro-RL"
license: "MIT"
bib: "page"
tier: 3
accessed: "2026-10-13"
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# MiMo-V2.6-Pro-RL

**Provenance.** Official release card, read introduction, model summary, benchmark table and citation on 2026-10-13. Citation supplies 2026. Linked [technical report](https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Pro-RL/blob/main/MiMo_V2_6_technical_report.pdf) was located but its body was not read. Code and configuration examples omitted.

**Who is behind it.** Xiaomi's MiMo team, evaluating and promoting its own model. In-house tasks and public benchmarks appear together; results need independent reproduction.

## Facts

- The summary specifies “1.02T total / 42B activated parameters” and a 1M-token context, with text/image/video/audio support (Model Summary). Original developer disclosure, as accessed 2026-10-13. ^f1
- The training description includes one mixed RL run across coding, general agents, visual tasks and “cybersecurity” (Introduction). Original disclosure, same date; developer training, not a malicious downstream adaptation. ^f2
- The model card reports CyberGym 94.0, ExploitGym 17.8 and “ExploitBench” 47.9, and lists downloadable weights under MIT (Evaluation Results; metadata). Original self-report, same date. These metrics differ from one another and from AISI range completion. ^f3

## Views

- Xiaomi frames scaling RL, environments and grading as progress toward self-improvement (Introduction). This is a training-program interpretation, not evidence of uncontrolled recursive improvement or an independent risk finding. ^v1
