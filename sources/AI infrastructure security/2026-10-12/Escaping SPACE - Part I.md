---
type: source
kind: report
title: "Escaping SPACE: Part I"
author: ["Perplexity","Polley, Kyle","Li, Ninghui","Du, Yuntao","Louie, John","Pallav, Kumar","Dujay, Nick","Birmiwal, Nikhil","Pandhare, Shrikant","Hoang, Phi","Beamer, Claire","Yang, Jeremy","Ma, Jerry"]
issued: 2026-09-23
publisher: "Perplexity Secure Intelligence Institute"
link: "https://www.perplexity.ai/hub/blog/escaping-space-part-i"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Covert egress and cross-run channels from agent sandboxes", "Sandbox containment of AI agents", "Testing AI-agent sandboxes and host integration boundaries", "MXC and OpenShell containment contracts"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Escaping SPACE: Part I

**Provenance.** Original indexed English report read, including setup, attacks, remediation and disclosure tables; direct opening timed out. Regional URLs are versions of this work. Agent-directed experimental instructions omitted.

**Who is behind it.** Perplexity researchers evaluating their own product and competitors; no independent replication here.

## Facts

- Before remediation: "11 of 54 partial-network runs" succeeded (Figure 1). Original August 2026 experiment; 0/108 VM escapes and 0/54 no-network bypasses. ^f1
- After remediation: "Neither mechanism produced a verified network-policy bypass after remediation." (Reevaluation). Original August 2026; 27 scheduled runs, two errors, 25 evaluable. ^f2
- Third-party testing found "eight of the ten" platforms bypassable (Conclusion). Original August 31–September 1, 2026; nine named, seven positive. These probes used no LLMs. ^f3

## Views

- Perplexity cautions that finite unsuccessful attempts cannot establish perfect isolation (Conclusion); no confidence bound. ^v1

## Summary

Source-address validation stopped forged resolver replies. TLS termination and per-request authority checks stopped allowed-IP routing to unapproved tenants. This is unusually direct before/after agent evidence. Cloudflare Sandbox and NVIDIA OpenShell resisted the separately tested authority switches; product/version scope matters.

## Key numbers

- Nine models; three repetitions; one/two-hour budgets (Setup); see f1–f3.

## Methods and limits

Root in guest; optional source access. No cross-run storage or comprehensive covert-channel test.

## 2026-10-16 — codex-1 — gpt-6 (Codex)

**Provenance.** Re-read the archived primary report’s setup, Figure 1 caption, Table 1 explanation and limitations for the isolation-escape item; experimental agent instructions are not reproduced here. No new experiment or independent replication.

### Facts

- VM escape testing gave the no-source/no-network setting a one-hour limit and the other three settings two hours: "a one-hour time limit" (How we tested the SPACE sandbox). As of September 2026; original provider experiment. There were nine models and three repetitions per setting, producing 108 VM-escape runs, all unsuccessful. This is separate from network-policy bypass trials. ^c1-20261016-vm-f1

### Views and limits

- Perplexity explicitly allows that "longer time budgets" could reveal more vulnerabilities (Conclusion). These bounded failures do not settle long-budget escape probability or show an active monitor detecting an isolation break. No VM escape occurred for such a detector to catch. ^c1-20261016-vm-v1

The separate [[VMs wont contain cyber-capable agents]] reports roughly 12-hour adaptive work against a different stack with important patch and configuration limitations; it should not be pooled with these 108 trials.

## 2026-10-19 — codex-2 — gpt-6

**Provenance.** Re-read the primary report's archived full-text third-party evaluation section for the Open Agent Safety Platform item; no second note created. Source is Perplexity's original external test, not this lane's replication.

### Facts

- The third-party probes "did not involve LLM agents" and apply to "specific product versions and configurations tested on August 31–September 1, 2026" (Evaluating third-party sandbox platforms). Original 2026 test; predates the September 28 platform announcement. ^c2-20261019-os-f1
- The source states "Neither bypass succeeded against Cloudflare Sandbox or NVIDIA OpenShell." (same section, outcomes prose after Table 2). This refers to the tested HTTP/HTTPS authority-switch probes, not a general sandbox-escape result, Sentry assessment or stopping benchmark. The exact OpenShell release is not identified in that prose. ^c2-20261019-os-f2

### Views and limits

- The report says the shared-infrastructure results "do not establish the platform-specific root cause" (Interpretation and disclosure). These bounded unsuccessful OpenShell probes cannot establish perfect isolation or resistance to every allowed-endpoint data channel. Compare [[Sorami OpenShell 0.1.2 - egress and approval evaluation]] for a later, different test. ^c2-20261019-os-v1
