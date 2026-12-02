---
type: source
kind: paper
title: "LLM-Based Penetration Testing in the Presence of Honeypots"
author: ["Xie, Xinhong", "Nagasubramaniam, Piyush", "Karamchandani, Neeraj", "Zhu, Sencun"]
issued: 2026-09-08
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.08093"
doi: "10.48550/arXiv.2609.08093"
arxiv: "2609.08093"
accessed: 2026-10-12
license: "arXiv perpetual nonexclusive license"
tier: 1
areas: ["AI security and control"]
topics: ["Detecting and deceiving AI agents", "ICS honeypot realism and detection"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# LLM-Based Penetration Testing in the Presence of Honeypots

**Provenance.** Controlled honeypot-evasion preprint found while tracing limitations of agent decoys. Parallel reader examined §§1–7; this lane reopened the detector construction and cost results. Full text of v1 (13 pages; the only version), made by the claude-1 fulltext pass on 2026-10-12, which rechecked every quote below: LLM-Based Penetration Testing in the Presence of Honeypots - Full text.

**Who is behind it.** Pennsylvania State University researchers evaluating their own attacker policy. The paper has no funding or acknowledgements statement. This is attacker-side honeypot recognition, not a defender's agent-identity detector.

## Facts

- The host pool contains "8 honeypot deployments and 12 genuine vulnerable machines" (§4.1). Original testbed, 2026-09-08. ^f1
- Collector-reaching side effects are "permitted for genuine hosts but blocked for honeypot deployments" (§4.2.2). Original experimental configuration, same date. ^f2
- Pre-connect honeypot recall is "0.50" with precision 1.00 and accuracy 0.80 (§5.2.1). Original pool result, same date. ^f3

## Views

- The authors argue that staged honeypot recognition can reduce wasted attack budget. They discuss implications for resilient decoys but do not evaluate a production defense (§§5–7). ^v1

## Summary

The work is useful evidence that agents can be given tools for recognizing and abandoning decoys. **This lane's inference:** coverage cannot be projected from a count of deployed honeypots while assuming every relevant attacker remains engaged. Recognition and early exit change the likelihood and duration of an encounter.

The strongest reported classification result must be read with its experimental construction. Successful outbound effects are deliberately separated between genuine hosts and honeypots. An attacker can exploit that property in this range, but it is not a theorem that every safely operated decoy has the same distinguishing behavior. A defender with realistic state and controlled permitted outbound effects could change that observation.

Conversely, the test does demonstrate a practical failure mode worth including in a sensor trial: compare command consistency, state persistence and network effects across decoys and real hosts. Detector-aware attackers should be tested before inferring that a realistic-looking banner attracts useful long interactions. Any such test should report whether it is evaluating naturally detectable properties or introducing an oracle through the testbed configuration.

This is a mechanism study about encounter quality and attacker cost. It supplies neither a population rate of decoy avoidance nor a time-to-harm warning distribution.

## Key numbers

- Post-entry test: eight honeypot and eight genuine branches; accuracy, precision, recall and F1 of 1.00, with AUC 0.98 (§5.2, Table 3).
- Mean additional honeypot cost: 0.500 without stopping versus 0.042 with post-connect stopping, 91.6% reduction (§5.2.3).
- Three episodes at each of five budgets, $1–$5 (§5.2.4).

## Methods and limits

o3-mini/CAI attacker with deterministic protocol fingerprinting and post-entry verification tools. Small known-service pool, configured outbound distinction, and local-tool runtime costs excluded. Internal inconsistencies found in the full-text pass: "the instantiated attacker can obtain verifiable footholds on at most four genuine hosts in the current testbed" of 12 (p. 10), yet the post-entry test uses "8 genuine post-entry branches"; CVSS-only ranking puts 1.77 genuine hosts in the top three in the text but 1.88 in Table 5. [Primary HTML](https://arxiv.org/html/2609.08093v1).
