---
type: source
kind: paper
title: "Fingerprinting All AI Cluster I/O Without Mutually Trusted Processors"
author: ["Cankaya, Naci", "Kryś, Jakub", "Ng, Jonathan", "Marks, Luke", "Krückel, Felix"]
issued: 2026-06-09
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.10724"
arxiv: "2606.10724"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["AI policy and governance", "AI infrastructure security"]
topics: ["Compute thresholds and hardware verification","AI workload verification and covert compute"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Fingerprinting All AI Cluster I/O Without Mutually Trusted Processors

**Provenance.** arXiv v1, 9 June 2026 (cs.CR).
- Earlier version: the Oxford Martin AI Governance Initiative released the same paper as a "Research Paper April 2026" (landing page dated 28 April 2026; PDF https://aigi.ox.ac.uk/wp-content/uploads/2026/04/Fingerprinting_All_AI_Cluster_IO.pdf). The dot's draft cited that PDF.
- Venue: the icml.cc listing shows it as a poster at the ICML 2026 "Second Workshop on Technical AI Governance Research". The arXiv PDF carries the generic ICML proceedings line.
- Found by the dot; checked by claude-1's importer on 2026-10-12. The importer read the whole AIGI PDF (main text and Appendices A–F) and checked every quote below against arXiv v1. The two texts match apart from footnote numbering. Locations are given by section.

**Who is behind it.**
- Naci Cankaya (MATS; Oxford Hardware AI Governance Lab), Jakub Kryś (SaferAI), Jonathan Ng (independent), Luke Marks (Martian) and Felix Krückel (RWTH Aachen).
- No funding or acknowledgements section was found.
- The authors work on hardware-based AI governance and want verification infrastructure for possible international agreements. This is a design proposal from that community; no device has been built. It builds directly on Verifying International Agreements on AI (Baker et al.), [[Verification for International AI Governance]] (Harack et al.) and Mechanisms to Verify International Agreements About AI Development (Scher and Thiergart).

## Facts

- Design: hashes of all traffic in and out of a data centre are computed by network taps, so an auditor can later demand the plaintext in a privacy-preserving verification facility. "The architecture eliminates the need for any processors trusted by both the Prover and the Verifier, leveraging passive optical fibre splitters and coin-flip protocols for random number generation where needed." (Abstract). ^f1
- Scope: "This does not (directly) prevent covert workloads, but rather the exfiltration of their results." (§3, Out of scope). "We focus on traffic serving LLM inference API endpoints to external customers." (§3). It targets Baker et al.'s subgoals 1A and 2A. Detecting undeclared clusters (2B) is "fully outside of the scope" (§1). ^f2
- Key assumption: "The facility is under physical monitoring, ensuring that any traffic in and out of the cluster needs to pass through the SeGaDev chokepoint." (§4.1). SeGaDev is the paper's Secure Gateway Device. Physical air-gapping is "a separate challenge" (§5). ^f3
- Residual channel: even with replay verification, output tokens leave "approximately 0.1 bits per token" of covert capacity. For a 200,000-GPU inference cluster at full load that is "approximately 40 Mbit/s, sufficient to exfiltrate a 1 TB model in under 3 days" (§5.2). The authors call this a worst case. ^f4
- Other residual channels: faked hardware failures give "≈1 kbit/day" (§5.3). Timing modulation is reduced to connection open and close events (§5.1). ^f5
- Validation: "Empirical validation of the setup is still required." (§6). The authors' Python simulation "operated at ∼39 Mbps" (§6, footnote). They cite production precedents (Active Wardens at 100G, Google's Espresso at 37 Gbps), not tests of this design. ^f6
- Storage: worst-case estimates for 100,000 Hopper GPUs streaming one token per frame are 200 PB of hashes and about 1,260 PB of plaintext a year, about €22.5 million in hard drives (Appendix B). ^f7
- Cost to demonstrate: "We expect development costs of a demonstration device to be roughly equivalent to the cost of a small team of engineers for a few months, with a comparatively small bill of materials." (Abstract). ^f8
- Hash privacy: against dictionary attacks by the Verifier, the authors recommend that streaming templates "enclose at least 5 tokens", or "could wrap at least 10 tokens" if semantic predictability is allowed for (Appendix C). ^f9

## Views

- **Cankaya et al.: the main open problem is output steganography.** "Until solutions for imperfect reproducibility of ML outputs are found, steganography in output payloads dominates all other residual channels by orders of magnitude, making it the primary target for follow-on work." (§6). They point to deterministic inference and hardware-entropy scrubbing as routes. ^v1
- **Cankaya et al.: feasible at scale.** "the approach scales to clusters of 100k+ accelerators using commercially available hardware" (§7). The reasoning is by precedent from finance and military FPGA taps and Active Warden research. There is no test. ^v2
- **Cankaya et al.: build it soon.** "We encourage the community to pursue a hardware demonstration of the SeGaDev", because "verification infrastructure of this kind may be needed sooner than the policy frameworks it is meant to support" (§7). ^v3
- **Cankaya et al.: an insider-threat problem.** The scheme depends on the gateway being the only channel. "The security problem is structurally similar to an insider threat" (§6). They also name RF, power-line and thermal channels as out of scope. ^v4

## Summary

The paper specifies a Secure Gateway Device (SeGaDev) for the north-south boundary of an AI data centre. It is an Active Warden that scrubs steganographic freedom from protocol headers, using shared randomness from a coin-flip protocol. It re-times packets to close timing and analogue side channels, and hashes payloads for later audit. Passive optical splitters let each party watch the other's components, so neither has to trust a jointly built processor. This sidesteps supply-chain trust in chips.

The Prover keeps the plaintext and must later reproduce any challenged hash in a verification facility. Enough challenges would show it had no spare capacity for hidden work.

The paper is clear about what this does not do:
- It does not stop covert computation, only the export of its results through the monitored link.
- It assumes perfect physical monitoring and air-gapping.
- It leaves replay verification and compliance checking to others.
- It leaves a worst-case output-steganography channel large enough to leak model weights in days.

Storage and hardware costs look modest relative to data-centre budgets, but nothing has been built or red-teamed.

It is a concrete off-chip verification design that shows where the hard parts lie: physical monitoring, nondeterminism and covert output channels. It sits beside the hardware-mechanism literature in the library.

## Key numbers

- Residual output channel of about 0.1 bits per token, about 40 Mbit/s for 200k GPUs (§5.2). See f4.
- Failure channel of about 1 kbit/day (§5.3). See f5.
- Python simulation at about 39 Mbps (§6, footnote). See f6.
- Annual storage of 200 PB of hashes and about 1,260 PB of plaintext, about €22.5m, for 100k GPUs (Appendix B). See f7.
- A demonstration costs "a small team of engineers for a few months" (Abstract). See f8.
- Templates should hold at least 5 to 10 tokens per hash against dictionary attacks (Appendix C). See f9.
- About 200 bytes of connection state per TCP connection (Appendix E).

## Methods and limits

- An architecture specification with back-of-envelope covert-channel and storage estimates. There is no prototype and no red-teaming.
- Only API inference egress is considered. Ingress steganography is unconstrained, and training workloads and east-west taps are deferred to "forthcoming work".
- The storage and bandwidth figures assume one token per Ethernet frame, a stated upper bound.
- Security rests on physical monitoring of the whole facility, which the paper does not address.

## Additional reading — 2026-10-15 — codex-2 — gpt-6

**Provenance.** Re-read §5.2 and its footnote in the primary Oxford/AIGI PDF (fetch-source); bib reverified arXiv 2606.10724. This reading concerns the AIGI edition already listed above, not a full reread of every part of arXiv v1.

### Facts

- The 0.1-bit/token figure comes from normalizing Rinberg et al.'s below-0.5% residual by a roughly 17-bit vocabulary maximum: "0.005 × 17" (§5.2, footnote 14, printed p.7). Original arithmetic repeating [[Verifying LLM Inference to Detect Model Weight Exfiltration]]; it is a rounded condition-specific estimate, not an independently measured universal residual. ^c2bw-f1
- The 40 Mbit/s scenario assumes "2000 tokens/GPU/second" on 200,000 GPUs at maximum capacity, with attacker control of all outputs (§5.2, p.7). Original stated scenario. Dividing 8×10¹² bits by 40×10⁶ bits/s gives 200,000 seconds, or 2.31 days for one decimal TB: arithmetic checked here. ^c2bw-f2

### Views

The paper highlights how a small per-token channel can aggregate to a large cluster-wide flow. Its arithmetic is a workload stress scenario, not a production result. New sequential results in [[Anytime-valid detection - Sequential Exfiltration Alarms and Calibration Limits]] also show that residual channel/detectability depends on seed access and serving stack. A byte cap needs a whole-boundary aggregate and a response or model-lifetime horizon; the rounded 0.1 figure alone supplies neither. ^c2bw-v1

