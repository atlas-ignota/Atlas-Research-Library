---
type: "source"
kind: "paper"
title: "Connection Escrow: Holding AI-Agent Pod Egress in the Kernel Until an Isolated Verifier Rules"
author: ["Gopalakrishna, Ashok Subbabhatta"]
issued: "2026-10-19"
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.26501"
doi: "10.48550/arXiv.2610.26501"
arxiv: "2610.26501"
original: "https://arxiv.org/html/2610.26501v1"
accessed: "2026-10-20"
license: "arXiv.org perpetual non-exclusive license"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Connection Escrow: Holding AI-Agent Pod Egress in the Kernel Until an Isolated Verifier Rules

**Provenance.** Imported from dot escher's Connection Escrow - Socket-Bound Egress Approval.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected v1 introduction/threat model, mechanism limitations, evaluation prose, content-gate limits and conclusion. Tables/figures not independently checked. Import qualifications: Use checked prose rounded4.3ms if needed; omit draft's table-only4.29ms vs abstract4.5ms critique. Kubernetes600 are held-and-released permitted connections, not attacks prevented.

**Who is behind it.** An independent researcher evaluates his own networking prototype and publishes code links; no funding statement independently checked.

## Facts

- Author reports36 adversarial checks pass on eBPF and 33 applicable checks pass on iptables. Exact excerpt: "All checks pass on both hold points: 36 on the eBPF path, 33 on iptables" (VI-A Adversarial suite, prose before TableII). As of 2026-10-19; Original author-run prototype suite. ^f1
- Kubernetes scale test gates and releases600 connections from 6 pods on 2 sharedvCPUs; these are allowed connections, not blocked attacks. Exact excerpt: "were all held and released (600/600)" (VI-D On a Kubernetes cluster, Scale). As of 2026-10-19; Original author-run experiment. ^f2

## Views

- Ashok Subbabhatta Gopalakrishna: Bind isolated-verifier verdicts to connection identity and hold egress at the kernel until a decision. Reasoning: Application proxy paths can be bypassed; missing/invalid verdicts should fail closed. Confidence/limits: Single prototype, bounded protocol scope; policy correctness is out of scope. ^v1

## Summary

Connection Escrow gates agent-pod connections in the kernel until an isolated verifier returns a verdict bound to socket identity and destination. The author reports36 passing adversarial eBPF checks,33 applicable iptables checks, and a six-pod run in which all600 permitted connections were held and released. The latter tests throughput/latency, not prevention of 600 attacks. The kernel, interceptor, verifier and cluster control plane are trusted. IPv6 and broad UDP escrow remain future work; allowed-resolver leakage persists. A TLS plaintext demonstration uses a placeholder classifier and explicitly targets hostile input to honest agents rather than hostile code.

## Key numbers

- Author reports36 adversarial checks pass on eBPF and 33 applicable checks pass on iptables. (VI-A Adversarial suite, prose before TableII).
- Kubernetes scale test gates and releases600 connections from 6 pods on 2 sharedvCPUs; these are allowed connections, not blocked attacks. (VI-D On a Kubernetes cluster, Scale).

## Methods and limits

Independent researcher's own prototype; no code/log replication or hostile-kernel testing. Partial TLS captures and missing attachment-before-first-egress limit completeness.
