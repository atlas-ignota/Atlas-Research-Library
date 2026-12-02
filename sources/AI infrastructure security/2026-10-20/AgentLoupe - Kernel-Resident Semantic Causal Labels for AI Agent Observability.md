---
type: "source"
kind: "paper"
title: "AgentLoupe: Kernel-Resident Semantic Causal Labels for AI Agent Observability"
author: ["Bao, Yifei","Liu, Ting","Ren, Yuxin","Huang, Ruizhe","Luo, Likang","Xu, Ziteng","Wang, Yu","Jiang, Peng"]
issued: "2026-10-16"
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.23233"
doi: "10.1145/3843967.3844687"
arxiv: "2610.23233"
original: "https://arxiv.org/html/2610.23233v2"
accessed: "2026-10-20"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Agent runtime checkpointing and forensic reconstruction"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AgentLoupe: Kernel-Resident Semantic Causal Labels for AI Agent Observability

**Provenance.** Imported from dot escher's AgentLoupe - Kernel-Resident Semantic Causal Labels for AI Agent Observability.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Complete fetched v2 main narrative, table, limitations, affiliations and acknowledgements; references skimmed. 

**Who is behind it.** Southeast/Peking University and Ant Group authors evaluate their own tool; acknowledgements name CCF-ANT Research Fund support.

## Facts

- Five runs per condition on one Ubuntu host using Claude Code/Sonnet5; source prose reports mean overheads of 4.5% for repository understanding,8.0% for code writing and 7.7% for source compilation. Exact excerpt: "We report the mean end-to-end completion time over five runs." (4.1 End-to-End Overhead). As of arXiv v2 2026-10-19; Original author-run evaluation. ^f1
- Measured overheads are task-dependent; propagation accuracy remains unmeasured. Exact excerpt: "the false-positive and false-negative rates of label propagation remain unquantified." (5 Open Challenges and Conclusion, Propagation fidelity). As of 2026-10-19; Authors' limitation statement. ^f2

## Views

- Bao et al.: Embedding semantic labels in kernel resource maps can preserve delayed and cross-session causal associations. Reasoning: Persistent files and sockets bridge agent process lineages; two case studies trace those handoffs. Confidence/limits: Unquantified accuracy; authors call for ground-truth chains and broader benchmarks. ^v1

## Summary

AgentLoupe captures TLS plaintext with eBPF and stores semantic chain identifiers in kernel maps keyed by processes and resources. Explicit file and socket handoffs propagate those identifiers across delayed or independent process lineages. On three Claude Code tasks, five runs per condition produced reported overheads of 4.5%, 8.0% and 7.7%. Two case studies demonstrate delayed execution and persistent instruction poisoning; their log entries are trace volume rather than independent attacks. The paper leaves propagation false positives, missed links, and LLM-analyzer accuracy unquantified.

## Key numbers

- Five runs per condition on one Ubuntu host using Claude Code/Sonnet5; source prose reports mean overheads of 4.5% for repository understanding,8.0% for code writing and 7.7% for source compilation. (4.1 End-to-End Overhead).

## Methods and limits

Single host and runtime, three workloads and two case studies; vendor-supported author evaluation (CCF-ANT). Not action-denial or hostile-kernel validation.
