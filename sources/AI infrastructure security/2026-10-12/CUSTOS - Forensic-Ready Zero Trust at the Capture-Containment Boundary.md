---
type: source
kind: paper
title: "CUSTOS: Toward Forensic-Ready Zero Trust at the Capture-Containment Boundary"
author: ["Srinivasan, Avinash", "Paramadilok, John"]
issued: 2026-08-17
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.17068"
arxiv: "2608.17068"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Forensic preservation of GPU clusters and agent runtimes"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# CUSTOS: Toward Forensic-Ready Zero Trust at the Capture–Containment Boundary

**Provenance.** Read [v1](https://arxiv.org/html/2608.17068v1) and updated [v3](https://arxiv.org/html/2608.17068v3), particularly §§II-B, VI-D, VI-G–H. V3 dated September 1, 2026; IEEE submission, not verified journal publication. Bib pending. On 2026-10-12 the full-text pass checked f1–f3 and v1 against arXiv v3 (PDF, 20 pages, checked against the v3 HTML; bib now verified). All quotes and numbers match. Page numbers were added (f1 and f2 p.13; f3 p.2). v1 was made more precise: the decision-record-plus-bounded-capture recommendation is stated in §I (p.1), and §VII names in-kernel enforcement as well as self-destruction as bypassing the barrier. Full text: CUSTOS - Forensic-Ready Zero Trust at the Capture-Containment Boundary - Full text.

**Who is behind it.** US Naval Academy/Space Command researchers evaluating their design; not official policy.

## Facts

- Concurrent Docker capture/kill recovered the secret "0/1000" times; sequencing recovered "1000/1000" (§VI-G, p.13, v3). September 2026; original experiment. ^f1
- Matched comparison recovered the transient socket "200/200" with sequencing, versus "0/200" for the periodic baseline; sequencing added 0.140 s (Table V, p.13, v3). Same date; original experiment. ^f2
- "durable evidence-store commit lies outside that interval" (§II-A, p.2, v3), referring to capture completion. Same date; original measurement boundary. ^f3

## Views

- Authors recommend external decision records plus bounded capture (§I, p.1); in-kernel enforcement and self-destruction can bypass sequencing (§VII, pp.13–14). Confidence is experimentally scoped. ^v1

## Summary

Capture order matters, but preparedness and a trusted evidence root are assumptions. Periodic history and incident-triggered capture serve different evidence lifetimes.

CUSTOS is a reference architecture for building forensic readiness into Zero Trust (ZT) access control. The authors start from what they call the "forensic shredder effect": automated ZT responses, such as killing a session or evicting a container, can destroy memory and other volatile evidence before anyone captures it. Their proposed Forensic Management Point (FMP) sits beside the policy decision and enforcement points. It keeps a small, hash-chained, always-on record of every access decision. When a risk signal fires, it escalates to targeted session or flow capture or, within a rate cap, to full capture of the workload's memory. When defenders trigger a destructive containment action, the FMP holds it until capture completes or a capture window expires.

The prototype is tested mostly on one workstation-class host with synthetic workloads, plus k3s and a small managed Kubernetes cluster. The central finding is about timing. A direct SIGKILL ends a 256 MiB process in about 9 ms, while a CRIU memory checkpoint takes about 65 ms. Capture started at the same moment as the kill therefore always loses (0/1000), and holding the kill until capture finishes always succeeds (1000/1000). Kubernetes eviction takes about 2.1 s and leaves enough margin. The authors also compare against a periodic checkpointing policy modelled on FSC (the container snapshot-chain paper). Periodic snapshots kept long-lived evidence but never caught a short-lived C2 socket; sequenced capture did. The trade-off is in cost: sequencing adds 0.14 s of containment delay per event, while the periodic chain suspends the workload for about 5% of wall-clock time at a 2 s cadence.

The authors are candid about what sequencing cannot fix. In-kernel (eBPF) enforcement, and malware that wipes or kills itself, both act faster than capture and outside the hold. Other limits are single-host timing, a comparison that recreates only FSC's sampling policy rather than FSC itself, modelled rather than measured storage figures (about 46–96 TB at their reference point), detector sensitivity analysed on paper rather than measured, and untested failures of the coordinator and evidence store. The paper is a preprint submitted to the IEEE and has not been peer-reviewed.

## Key numbers

- 1,000 trials per ordering arm (^f1); matched arms: 200, 0.140 s added hold (^f2).
- Direct SIGKILL ≈9 ms vs. CRIU checkpoint of a 256 MiB workload ≈65 ms median (≈75 ms p95) (§VI-D3–4, p.9); forced Kubernetes eviction ≈2.1 s (§VI-D5, p.10).
- Self-destruction: self-exit ≈7 ms, memset scrub ≈3 ms, both inside capture time (§VI-F1, p.11).
- Matched comparison: Sequenced retains 9.99 MB per event and freezes the workload 121.7 ms; Chain retains a 9.35 MB root plus 59.2 KB/s at 2 s cadence and suspends the workload 4.9% of wall-clock (9.8% at 1 s) (§VI-G and Table V, p.13).
- Always-on decision record: 1.9–3.0% in-process throughput cost; ≈7.1 µs p50 inline (§VI-D1 and Table III, pp.8–9).
- Modelled steady-state storage: ≈46 TB (measured sizes) to ≈96 TB (conservative sizes) at 500 decisions/s (§VI-D2, p.9).
- Schema coverage: identity sources 64–75% vs. network sources 18–30% (§VI-E1, p.11).
- Detector-driven loop: first-attempt C2 socket recovery 1000/1000 (Falco) vs. 763/1000 (Suricata) (Table IV, p.11).

## Methods and limits

Synthetic single-host workloads; the comparison recreates FSC's sampling policy, not FSC's full system. No GPU-cluster validation; durable-store and coordinator failures remain unevaluated (§VI-H).

The main timing results come from a single AMD Zen 5 host. Some were repeated on an EPYC 7702/A100 host, and eviction was measured on k3s and a three-node DigitalOcean cluster where node-level checkpointing was unavailable (§VI-D, pp.9–10; Appendix F, pp.17–19). Repeated trials are empirical rates on one host, not independent incidents (§VI-H, p.13). Storage figures exclude replication and other backend overhead (§VI-H, p.13). The prototype co-locates its capture hook with the PEP and trusts the FMP capture path and evidence root (§II-B, p.3; §VI-H, p.13). The paper is a preprint (v3); v1 and v2 differ.
