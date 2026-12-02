---
type: "source"
kind: "paper"
title: "Understanding the Mirai Botnet"
author: ["Antonakakis, Manos","April, Tim","Bailey, Michael","Bernhard, Matt","Bursztein, Elie","Cochran, Jaime","Durumeric, Zakir","Halderman, J. Alex","Invernizzi, Luca","Kallitsis, Michalis","Kumar, Deepak","Lever, Chaz","Ma, Zane","Mason, Joshua","Menscher, Damian","Seaman, Chad","Sullivan, Nick","Thomas, Kurt","Zhou, Yi"]
issued: 2017
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/usenixsecurity17/technical-sessions/presentation/antonakakis"
accessed: "2026-10-14"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Durability and rebound after botnet takedowns"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Understanding the Mirai Botnet

## Provenance

Imported from `dot escher 2026-10-14/Understanding the Mirai Botnet - Contraction Is Not Causal Mitigation Evidence.md`; [checked edition](https://www.usenix.org/system/files/conference/usenixsecurity17/sec17-antonakakis.pdf): 26th USENIX Security Symposium, August 2017, proceedings pp.1093-1110; PDF has an extra cover. Codex-1 read the cited original passages. Root checked abstract, section 3 measurement definition, Figure 3/section 4.2 and contraction discussion, plus official publisher author/BibTeX record. Dot read main text/references; no telemetry rerun or independently reconstructed figures.

## Who is behind it

University/operator collaboration spanning Georgia Tech, Illinois, Michigan, Merit, Akamai, Google and Cloudflare. Relevant network-measurement expertise and operational vantage points; defensive vendors have reputational interests. Academic/government grants and industry gifts supported the research (acknowledgments).

## Facts

- The work is a "seven-month retrospective" using telescope observations, active scans, honeypots, command infrastructure, DNS and victim traces (abstract and section 3, proceedings pp.1093-1097). Original observations for August 1, 2016-February 28, 2017; not current prevalence. ^f1

- Figure 3 measures "hosts actively scanning" with the Mirai fingerprint at each hour’s start: a brief approximately 600,000 peak, followed by roughly 100,000 late in February 2017 (Figure 3/section 4.2, proceedings p.1098). Original network-observation estimate; not a count of all surviving bots or verified removals. ^f2

## Views

Antonakakis and colleagues suggest that some contraction reflects potential operator action (section 4.2), and recommend device hardening, updates and notification (section 7). The intervention attribution is a hypothesis rather than a controlled causal effect, and no quantified confidence is supplied for it. ^v1

## Summary

This foundational Mirai study combines several network vantage points to describe the botnet’s growth, variants, infrastructure and attacks. Its enduring value is the separation of what each observation can establish. Active scanning estimates an observable population, device banners cover only part of that population and command infrastructure provides another incomplete view. Raw address totals are especially vulnerable to churn.

The sampled time series reaches a large peak and later contracts. The authors examine providers with substantial declines and suggest a role for mitigation. That is a plausible explanatory lead, not a randomized or otherwise identified intervention effect. A quieter scanning signal can reflect changes in infection, activity, address assignment or visibility, so it should not by itself certify eradication.

The paper is a historical reference for measuring distributed malicious activity and for designing a layered response-evidence system. The dot analysis reasonably recommends using distinct inventories for observed activity, inferred participants and verified cessation. Applying that lesson to rogue AI would still require workload-specific observability and tests for surviving replicas. The Mirai history does not establish a general success rate or response window for autonomous inference workloads. Prospective intervention evaluation would need comparison histories and independent device-level outcomes alongside the scanning series.

## Key numbers

- Seven-month observational period, August 2016-February 2017 (abstract/section 3; f1).
- Observed scanner peak approximately 600,000; late-period estimate approximately 100,000 (Figure 3/section 4.2; f2).

## Methods and limits

- Uneven vantage points, fingerprint dependence, IP churn and incomplete device identification. No randomized mitigation comparison, raw telemetry reconstruction or independently verified eradication. Proceedings pagination differs from physical PDF page count by the cover.

## Source check

- Publisher BibTeX uses Matt Bernhard; PDF body uses Matthew. Publisher spelling retained.
- No DOI displayed on the official record; none invented. Official BibTeX gives August 2017, pp.1093-1110 and ISBN 978-1-931971-40-9.
