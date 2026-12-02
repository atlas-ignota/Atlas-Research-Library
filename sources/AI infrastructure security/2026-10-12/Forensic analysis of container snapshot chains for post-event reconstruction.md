---
type: source
kind: paper
title: "Forensic analysis of container snapshot chains for post-event reconstruction"
author: ["Stoyanov, Radostin", "Goldoni, Lorena", "Reber, Adrian", "Hargreaves, Christopher", "Bruno, Rodrigo"]
issued: 2026-06
publisher: "Forensic Science International: Digital Investigation"
link: "http://dx.doi.org/10.1016/j.fsidi.2026.302114"
doi: "10.1016/j.fsidi.2026.302114"
accessed: 2026-10-12
license: "CC BY-NC-ND 4.0"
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

# Forensic analysis of container snapshot chains for post-event reconstruction

**Provenance.** Read [author PDF](https://radostin.io/files/stoyanov-dfrws-usa-2026.pdf), methods, experiments, Table 1 and limitations. [Oxford record](https://ora.ox.ac.uk/objects/uuid%3A81e79412-fd8f-4ed6-9fd6-d52f9a084e71) verifies peer review; June issue and July 22 repository publication dates differ. Bib pending. On 2026-10-12 the full-text pass checked f1, f2 and v1 against the version of record (ORA deposit, 9 pages, CC BY-NC-ND 4.0; bib now verified). All quotes and numbers match. The page references had followed the authors' pre-typeset PDF and now give version-of-record pages: f1 p.8 became §3.5/Table 1, p.7; f2 p.9 became §5, p.8; v1 pp.1–2, 9–10 became §1, p.2 and §§4–5, pp.7–8; the Key numbers and Methods references were changed the same way. Full text: Forensic analysis of container snapshot chains for post-event reconstruction - Full text.

**Who is behind it.** Oxford, Modena, Red Hat and Lisbon researchers; Oxford lists EU, Portuguese and EPSRC funding. Authors evaluate their own framework.

## Facts

- Capture pauses execution: "container processes remain paused"; NGINX frozen time falls 1,271.6→1,194.9 ms and storage 217→15 MB with FSC (§3.5, Table 1, p.7). 2026; original experiments. ^f1
- Cross-container scope is limited: "does not natively correlate events across multiple pods, nodes, or clusters" (§5, p.8). Same version; original limitation. ^f2

## Views

- Authors favor successive snapshots over one snapshot for temporal reconstruction; no general accuracy guarantee (§1, p.2; §§4–5, pp.7–8). ^v1

## Summary

FSC incrementally captures changed memory pages and extends checkpointctl to compare snapshot chains. Controlled fileless-attack cases show the value of preserving history before termination.

The paper presents Forensic Snapshot Chains (FSC), a framework that repeatedly checkpoints a running Kubernetes container with CRIU and links the checkpoints into a chain. Each snapshot is hashed with SHA-256 together with the previous snapshot's hash, so later tampering can be detected. After the first full snapshot, Linux soft-dirty page tracking means only the memory pages changed since the last snapshot are saved, which keeps frequent capture cheap. The authors also extend their checkpointctl tool to compare snapshots along a chain: process trees, open files, sockets, memory contents and metadata. Noting what appears or disappears between snapshots gives a partial ordering of events. Gaps are treated as bounded intervals of uncertainty, not as evidence that nothing happened.

The argument is that a single snapshot is a static picture taken after the event, while a chain preserves how the container's state changed. That matters when attacks run only in memory and vanish when the container is killed. Three controlled case studies on a two-node CRI-O cluster illustrate it. In an SQL injection against a deliberately vulnerable web app, the injected query was recovered from process memory. In a command-injection remote code execution, successive process trees showed the attacker's reverse-shell processes appearing. In a fileless persistence attack using the `at` scheduler against NGINX, 19 snapshots over 43 seconds recovered the decoded payload and the exfiltration connection, none of which appeared in logs or on disk.

Overheads are modest on these small workloads. Incremental capture cut NGINX snapshot storage from 217 MB to 15 MB and frozen time by about 6%. Even so, chains taken every 3 seconds still build up about 18 GB an hour for NGINX. The authors state the limits plainly: one container at a time, with no correlation across pods or nodes; reliance on an uncompromised host kernel, CRIU and container runtime; actions that fall between snapshots can be missed; failed checkpoints (for example with GPU drivers) leave gaps; and no tests on memory-heavy workloads such as ML training. They present FSC as an addition to detection and logging, not a replacement.

## Key numbers

- NGINX frozen time: 1,271.6 ms baseline versus 1,194.9 ms FSC; snapshot storage 217 MB versus 15 MB (Table 1, p.7; ^f1).
- DSVW: frozen time 255.7 ms baseline vs. 240.3 ms FSC; storage 8.6 MB vs. 553 KB; freezing under 0.5 ms (DSVW) and under 9 ms (NGINX) (Table 1 and §3.5, p.7).
- Approximately 6% reduction in frozen time versus full checkpoints (§3.5, p.7).
- At 3-s intervals, chains accumulate approximately 663 MB per hour (DSVW) and 18 GB per hour (NGINX) (§3.5, p.7).
- Fileless-persistence case: 19 incremental snapshots over a 43-s window, approximately 2.4-s intervals (§3.4, p.7).
- Testbed: two nodes, each 52 CPU cores, 62 GB memory, 3 TB disk; CRI-O v1.32.12, CRIU v4.2, Ubuntu 22.04; experiments repeated ten times (§3 and §3.1, pp.5–6).

## Methods and limits

Two-node CPU testbed; lightweight workloads, 2–3-second intervals. No native runtime deserialization or ML-training validation (§5, p.8).

The host kernel, CRIU and container runtime are trusted; if they are compromised, chain integrity cannot be guaranteed (§2.3, p.4; §4.1, p.7). Actions carried out entirely between checkpoints can be missed, and memory spraying can add noise to the diffs (§4.1, p.7). Checkpoint failures, including those caused by device drivers such as GPU drivers, leave gaps (§4.2, p.8). Results are given as "representative values observed across independent runs", with no variance reported (§3.1, p.6). The case studies use deliberately vulnerable demo applications, and the ground-truth timelines were recorded by the authors (§3.1, p.6).
