---
type: "source"
kind: "paper"
title: "Rippler: Delay injection for service dependency detection"
author: ["Zand, Ali", "Vigna, Giovanni", "Kemmerer, Richard", "Kruegel, Christopher"]
issued: "2014-04"
publisher: "IEEE INFOCOM 2014 - IEEE Conference on Computer Communications"
link: "https://doi.org/10.1109/INFOCOM.2014.6848158"
doi: "10.1109/INFOCOM.2014.6848158"
bib: "verified"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Rippler: Delay injection for service dependency detection

**Provenance.** Original INFOCOM 2014 paper, followed from citations comparing Sherlock, Orion and NSDMiner. Read the final [UCSB author PDF](https://seclab.cs.ucsb.edu/files/publications/Zand2014Rippler_Delay.pdf), especially §§VI–VII. Bibliography verified by helper. [Longer 2013 UCSB technical report](https://cs.ucsb.edu/sites/default/files/documents/2013-07_0.pdf) is another version; final conference edition controls this note.

**Who is behind it.** UC Santa Barbara security researchers evaluating their own active measurement system in a student laboratory. Their own comparison warns that network placement favors remote-remote dependencies, whereas NSDMiner is designed for local-remote ones (§VII-C). Results are not a general ranking across enterprise environments.

## Facts

- Deployment ran for "four months" (abstract) and selected the 54 most frequently used services; 133 GB of NetFlow represented 12.5 billion connections (§VI). Host delayers introduced 500 ms delay after a central delay-injection location was unavailable. Original 2014 study; exact capture calendar not stated. ^f1
- Ground truth labels were assigned to the union of outputs from four tools: "68 of these 156 dependencies were true dependencies" (§VII, printed p.2162). Seventy were false and 18 unresolved. Administrators and homogeneous host configurations were used to check candidates. This is a discovered-candidate reference set, not an independent census of every true dependency. Original evaluation. ^f2
- For selected services with at least 1,000 requests during collection, "all false positives disappeared" at p≤10^-6 (§VII-E, p.2163). Figure 4 (p.2162), checked by rendering, plots a nonempty zero-FP point at approximately 14 TP: derived precision 100% and approximately 21% recall against the 68 labeled positive candidates. Its exact p-value is not labeled; this cannot be assigned to every p≤10^-6 cutoff. The denominator is not an independently exhaustive graph. Original evaluation. ^f3
- Reintroducing low-activity services caused "seven false positives appeared" (§VII-E). Long-lag delay propagation could be attributed to the wrong injected service; the authors propose longer service periods. Original negative result; no measured guarantee for rarely exercised or dormant paths. ^f4

## Views

- Zand and coauthors favor causal delay perturbation over passive correlation to reduce accidental matches. They argue that sufficiently long experiments permit low statistical error, while acknowledging that real delayed effects can violate the simple attribution assumptions (§VII-E). These are analytical/experimental arguments, not proof of universal discovery completeness. ^v1

## Summary

Rippler imposes timing watermarks on selected service requests and searches for their propagation in other traffic. It distinguishes some genuine operational effects from ordinary co-occurrence. The experiment is valuable as an intervention-based comparison and as a direct demonstration that low activity degrades even this active method.

The four-month deployment should not be mistaken for a measured minimum time to discover a complete dependency map. The abstract's 38 detected dependencies is not explicitly matched to one ROC threshold in the text, so this note does not divide 38 by 68 and call it recall at p≤10^-6. Labels are confined to the union of tool outputs; all four could miss the same real dependency. Eighteen candidates could not be adjudicated. Traffic between back-end servers often did not pass the probes, materially disadvantaging a local-remote method in the comparison.

## Key numbers

- Four months, 54 frequent selected services, 500 ms perturbations (^f1).
- Reference union: 68 true, 70 false and 18 unresolved candidates (^f2).
- Figure 4's approximately 14-TP/0-FP point: 100% precision and about 21% candidate-union recall, with cutoff unlabeled; seven false positives after low-activity services were included (^f3–^f4).

## Methods and limits

Privileged intervention and monitoring are required; ordinary traffic must exercise the relevant behavior. No dormant backup/failover recall, adversarial-telemetry trial or independently established all-system edge denominator is supplied. The experiment's precision is activity-conditioned, and the recorded observation period is long. Full-text reproduction basis has not been established; the author PDF is linked.
