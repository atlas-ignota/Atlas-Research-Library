---
type: "source"
kind: "paper"
title: "Implement Kubernetes Pod-Level Remote Attestation for Confidential Workloads on dstack"
author: ["Yang, Yang","Wang, Kevin","Luo, Yuanhai","Yin, Hang","Cai, Jie","Zhou, Shunfan","Wang, Wenfeng"]
issued: "2026-06-02"
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.03323"
doi: "10.48550/arXiv.2606.03323"
arxiv: "2606.03323"
accessed: "2026-11-04"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Implement Kubernetes Pod-Level Remote Attestation for Confidential Workloads on dstack

**Provenance.** Imported from dot escher 2026-11-04/Implement Kubernetes Pod-Level Remote Attestation on dstack.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2606.03323v2).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "burden of trustworthiness on dstack-agent" (8.1 Limitations). Dynamic Pod identity outside RTMR shifts trust to guest agent; §3.3.5 binds caller via SO_PEERCRED/cgroup. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "approximately 1.2 seconds" (6.3 Post-fuse rejection). hostNetwork request rejected; internal decision below5ms versus user latency dominated by kubelet/CRI-O events. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: These checks support specified attestation behavior, without establishing continuous model integrity, general escape resistance or shutdown. ^v1

## Summary

The dstack report separates static platform measurements from dynamic Pod identity inside a shared confidential VM. The hardware-attested environment supports a trusted guest agent, which maps Unix peer credentials and cgroups to the calling Pod. This identity is therefore not established by the hardware signature alone. The selected functional checks include rejecting a post-fuse host-network request, with a sub-five-millisecond internal decision but approximately 1.2 seconds before the user sees the result because of orchestration-event propagation. The design shifts identity-binding trust to dstack-agent and the guest kernel. These checks support specified attestation behavior, without establishing continuous model integrity, general escape resistance or shutdown.

## Methods and limits

Main-text functional checks, not independent kernel/agent assurance. No artifacts or replication.
