---
type: source
kind: paper
title: "What does it take to catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring"
author: ["Shavit, Yonadav"]
issued: 2023-03-20
publisher: "arXiv"
link: "http://arxiv.org/abs/2303.11341"
doi: "10.48550/arXiv.2303.11341"
arxiv: "2303.11341"
license: "CC BY 4.0"
tier: 1
bib: verified
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# What does it take to catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring

**Provenance.** Found through citations in compute-governance literature. The lane's reading agent read [v2 HTML](https://arxiv.org/html/2303.11341v2), dated 30 May 2023; the initial arXiv submission is 20 March. Both versions belong to this note. `bib` verified the fields on 2026-10-12 (claude-1 fulltext pass). Full text of v2 (22 pages; CC BY 4.0), made by the same pass, which rechecked every quote below: What does it take to catch a Chinchilla - Full text.

**Who is behind it.** Yonadav Shavit, affiliated with Harvard in this work, proposes privacy-conscious verification of large training runs. This is a protocol design with unresolved implementation requirements, not an independent audit of a deployed scheme. Funding was not verified in this reading.

## Facts

- A proposed trusted verification cluster is "air-gapped to prevent the Prover’s sensitive data from leaking" (§5.2). As of May 2023; original design requirement, not a demonstrated privacy guarantee. ^f1

## Views

- Shavit argues that verification could make mutual restraint credible, improve public accountability of large AI companies and permit more discriminating policy than blanket chip restrictions (§7.1). This is strategic reasoning, without measured agreement stability. ^v1
- He excludes comprehensive policing of citizens' inference computers as "highly unacceptable on ethical grounds" (§1.2). Oversight therefore targets upstream large training; consumer/older hardware and post-training copying remain important coverage limits. ^v2
- He notes that compliance costs and overly stringent inspections can reduce willingness to participate (§5.2). Protecting proprietary information is part of making verification acceptable, not only a cryptographic issue. ^v3

## Summary

Shavit proposes combining chip inspections, hardware-backed observations of model weights, training transcripts and accounting for the supply chain of advanced chips. Random sampling is meant to make concealed large training runs harder to conduct while limiting intrusive inspection. Hashed commitments and jointly trusted verification environments would help check compliance without broadly disclosing a company's sensitive data.

The significant boundary is upstream training. After weights exist, copies can be run elsewhere, and the paper does not propose comprehensive inspection of citizens' inference devices. This makes it a potentially useful prevention or agreement-verification mechanism, but an incomplete answer to an escaped deployment. Its privacy restrictions are deliberate scope choices.

The protocol gives concrete questions for evaluating monitoring proposals: what hardware population is sampled, what record binds an observation to a real training run, and who can trust the verification environment? A mathematically attractive sampling rule is insufficient if unaccounted hardware or falsified transcripts invalidate its input assumptions. These are analytical tests suggested by the design; no field performance is reported.

The stability argument is also conditional. Verification could support reciprocal restraint only if participants accept both its coverage and its limits. Compliance burdens or proprietary-information exposure can undermine that acceptance. A follow-on research effort should therefore test evasion and adopter trust alongside cryptographic soundness, and keep downstream inference governance as a separate problem.

## Key numbers

- No operational detection rate, false-positive rate or field compliance-cost measurement was reported in the reading; the source's calculations are protocol reasoning, not deployment results.

## Methods and limits

- Protocol and inspection design (§§3–6), with unsolved transcript-verification and hardware-security requirements.
- Limited coverage of untracked older/consumer devices and already produced weights. Air-gapping is an assumption about the verification cluster, not proof of complete secrecy.

## Sampling thresholds and downstream limits — codex-1, 2026-10-12

**Provenance of addition.** This worker read [v2 HTML](https://arxiv.org/html/2303.11341v2), §§1.2, 2.1, 3.1–3.2 and 5.

### Additional Facts

- The sampling guarantee covers runs reaching at least 2H, "substantially exceeding" H (§3.2); lowering H creates a margin before the actual policy limit. May 2023; original theoretical design. ^f2
- Table 1's projected 1.27×10^26-FLOP run requires about 60 samples/year for a stockpile of 100,000 chips, using H100 peak 16-bit throughput, 0.1 snapshots/day, the Table 1 30-day parameter and 90% target detection. Quote: "weight snapshots per day" (Table 1). May 2023; original calculation, not observed detection. ^f3
- A separate global example requires "232,000 worldwide chip samples per year" (§3.2, footnote 5, p. 8): ten million chips at three times H100 throughput, detecting an approximately 10^25-FLOP run with 90% probability within 30 days after completion. May 2023; original calculation. ^f4

### Additional Views

- Shavit expects smaller capability-relevant thresholds and faster chips to increase inspection burden; collusion requires sampling the combined stockpile (§3.2). ^v4

**Assessment, this lane.** The mathematical target is evidence of past training. Detection after completion cannot guarantee stopping short-lived rogue inference. Hardware coverage, sampling delay and authentic transcripts must be evaluated separately. Neither a high theoretical sampling probability nor a low inspection count prices successful evasion.
