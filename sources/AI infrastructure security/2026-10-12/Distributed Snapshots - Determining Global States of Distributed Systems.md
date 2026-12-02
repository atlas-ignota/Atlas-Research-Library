---
type: source
kind: paper
title: "Distributed Snapshots: Determining Global States of Distributed Systems"
author: ["Chandy, K. Mani","Lamport, Leslie"]
issued: 1985-02
publisher: "ACM Transactions on Computer Systems"
link: "http://dx.doi.org/10.1145/214451.214456"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
doi: "10.1145/214451.214456"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Revoking and stopping AI agent workloads", "Forensic preservation of GPU clusters and agent runtimes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Distributed Snapshots: Determining Global States of Distributed Systems

**Provenance.** Followed the quiescence paper's citation; read the author-hosted [13-page journal PDF](https://lamport.azurewebsites.net/pubs/chandy.pdf), especially §§1–3 and 5. DOI cross-checked against [DBLP](https://dblp.org/rec/journals/tocs/ChandyL85.html). No full text: p.63 says "To copy otherwise, or to republish, requires a fee and/or specific permission." `bib` (run 2026-10-12) gives ACM Transactions on Computer Systems, February 1985, and found no retraction. Its title is only "Distributed snapshots"; the note keeps the full title printed on the paper (Crossref omits the subtitle).

**Who is behind it.** Chandy at UT Austin; Lamport at SRI. AFOSR/NSF support acknowledged (p.63). Algorithmic research.

## Facts

- The model assumes reliable channels delivering "messages in the order sent" (§2, p.65). As of February 1985; original model premise. ^f1
- Global-state collection addresses stable predicates including "computation has terminated" (§1, pp.63–64), recording processes and channels (§3). As of February 1985; original algorithm and conditional correctness result. ^f2

## Views

- Chandy and Lamport emphasize that terminating a computational phase differs from ceasing all activity (§1, p.65). This is a definitional caution, without a deployment confidence estimate. ^v1

## Summary

A distributed observer cannot simply concatenate local observations taken at unrelated moments. The algorithm records process states and messages crossing the snapshot boundary. For stable predicates, its correctness argument makes a positive result meaningful despite the lack of a shared clock. Its assumptions are a finite process/channel graph, reliable ordered delivery and arbitrary but finite message delay.

**Library interpretation and original example.** A responder queries queue A, gets zero, and later queries worker B, also getting zero. Between the queries, B could have forwarded work into A after A's observation. The two empty readings therefore need not describe any single empty system state.

For a stop audit, require observations to share a declared cut, reconcile transfers crossing it, or freeze the creation paths sufficiently to make the resulting state stable. Include delayed triggers and callbacks as possible reactivation paths. A few quiet minutes can increase practical confidence, but cannot replace a bound on those paths. A consistent snapshot also cannot discover a machine or provider omitted from its graph. Treat scope discovery, coordinated observation and enforcement as separately testable obligations. Compare the modern root-quiescence paper's explicit manifests and sink fences.

## Key numbers

- No stop latency or success-rate measurement; the result is algorithmic (§§3–5).

## Methods and limits

Formal cooperative-channel model; no malicious provider, unknown host, credential inventory or AI-inference measurement. Bibliography/retraction check pending.
