---
type: source
kind: paper
title: "Blueprint, Bootstrap, and Bridge: A Security Look at NVIDIA GPU Confidential Computing"
author: ["Gu, Zhongshu", "Valdez, Enriquillo", "Ahmed, Salman", "Stephen, Julian James", "Le, Michael V.", "Jamjoom, Hani", "Zhao, Shixuan", "Lin, Zhiqiang"]
issued: 2025-07-03
publisher: "arXiv"
link: "http://arxiv.org/abs/2507.02770"
doi: "10.48550/arXiv.2507.02770"
arxiv: "2507.02770"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/GPU Confidential Computing - Signed Work and Completion Evidence.md"
---

# Blueprint, Bootstrap, and Bridge: A Security Look at NVIDIA GPU Confidential Computing

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: Read arXiv v2, April 17, 2026 (§§1–9,A–B); publisher-edition equivalence unverified.

The importer checked facts f1 and f3 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://arxiv.org/html/2507.02770v2). Bibliography verified with the library bib helper using `2507.02770`; identifier lookup and retraction flag succeeded.

## Who is behind it
IBM Research/Ohio State systems-security researchers; institutional/publication incentives, not certification. Findings reportedly disclosed to NVIDIA (§1).

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- RPC payloads are encrypted, but metadata "remain in plaintext" (§8,A.1). Source as of 2025-07-03. ^f1
- Scrubbing authenticates commands. Per-chunk signals release tag slots; a final "completion semaphore" requires cache flushing (§A.5). Source as of 2025-07-03. ^f2
- Driver-notification semaphores "remain unprotected"; host tampering is a stated risk (§A.5). Source as of 2025-07-03. ^f3

## Views
Authors urge broader metadata protection (§8). Library inference: this internal completion workflow is not authenticated remote evidence of erasure or workload cessation. ^v1

## Summary
The analysis follows the GPU confidential-computing workflow beyond encrypted requests to metadata, notification and completion mechanisms. Plaintext metadata and unprotected semaphores identify limits to the protected boundary. Signed commands alone do not create remotely authenticated evidence of completed scrubbing. Instrumentation counts and transfer timings are not attack-success rates, and broader physical or multi-GPU scenarios remain outside scope.

## Key numbers and locations
- One H100 per confidential VM; 4, 394 transfer operations during one VM lifecycle (Appendix A.2; Methods), not independent attack trials.

## Methods and limits
Driver instrumentation; one H100 passed through per confidential VM, two software configurations (§§4–5). Transfer timing covers 4,394 operations during one VM lifecycle, not attack trials (§A.2). No erasure-bypass success rate established. CUDA internals partly speculative; availability/advanced physical probing excluded (§3,A.6). Multi-GPU/Trusted I/O untested (§2,B).

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f3 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015

## Host-country seizure scope — 2026-10-15 — codex-2 — gpt-6

**Provenance.** Fresh reading of arXiv v2 §§2–5 and selected bootstrap/memory-protection passages from the original HTML; parallel reading checked the same threat boundary. bib reconfirmed the work identity. Its issued field is the July 2025 first-submission date; this addition uses the April 17, 2026 revision.

**Facts.**
- Assets must be in "plaintext within the GPU’s device memory at runtime" (§2). This describes their representation inside the protected domain, not access available to ordinary host root. As of v2; original architectural analysis. ^c2-20261015-seizure-f1
- The threat model permits hostile host software and removal/reassignment of GPUs, but excludes availability attacks and advanced internal/HBM probing, including "decapsulation to probe internal interconnects" (§3). As of v2; original explicit scope. ^c2-20261015-seizure-f2
- The confidential VM holds sensitive pre-offload material and GPU configuration authority; compromise of that VM undermines the GPU security domain (§3). Tests passed through a "single GPU" to each confidential VM because multi-GPU mode was unavailable on the test platform (§5). As of v2; original analysis and test configuration. ^c2-20261015-seizure-f3

**View — Library inference.** This supplies conditional resistance to hostile surrounding administrators, not a demonstrated guarantee against an unconstrained state with physical custody. Conversely, plaintext residency is not evidence that root can simply dump the protected memory. Seizure resistance depends on the entire CPU/GPU/application trust chain and the attack types actually covered. This study does not test a multinational runtime veto, a complete cluster or new-key denial as live cessation. ^c2-20261015-seizure-v1

## Residual host metadata and timing — 2026-10-15 — codex-2 — gpt-6

**Provenance.** Fresh reading of arXiv v2 §§1–3 and Appendices A.1–A.2, using helper PDF e8675773a1fb9ffe.txt. bib reconfirmed the renamed title; v1 was *NVIDIA GPU Confidential Computing Demystified*. Published-work designation in v2 is MLSys 2026; first-submission date remains 2025-07-03.

**Facts.**
- Plaintext queue metadata exposes invocation activity; elemCount greater than one can indicate RPC type "with high accuracy" (A.1). As of April 17, 2026 revision; original analysis, with no numerical classification benchmark. ^c2cc-f1
- Across "4,394 memory transfers", 4,096-byte transfers show timing shifts compared with 8–256-byte transfers (A.2, Fig.6). Same edition; original experiment, not ML-model recognition accuracy. ^c2cc-f2

**View — Gu et al.** Authors recommend encrypting queue metadata and constant-time/noisy transfers. Library inference: this is evidence that production-style GPU-CC need not hide all host-visible execution structure; it does not demonstrate arbitrary model or harmful-task identification on Azure/Google H100 or Blackwell deployments. ^c2cc-v1

