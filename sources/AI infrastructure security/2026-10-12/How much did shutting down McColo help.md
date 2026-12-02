---
type: "source"
kind: "paper"
title: "How much did shutting down McColo help?"
author: ["Clayton, Richard"]
issued: "2009"
publisher: "Sixth Conference on Email and Anti-Spam (CEAS 2009)"
link: "https://www.cl.cam.ac.uk/~rnc1/mccolo.pdf"
accessed: "2026-10-12"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Bulletproof hosting and enforcement durability","Malicious-site takedown latency and service coverage"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# How much did shutting down McColo help?

**Provenance.** Complete three-page author-hosted paper, found through historical hosting-enforcement searches and read directly. Bibliography checked against the author's publication list.

**Who is behind it.** University of Cambridge Computer Laboratory security researcher. Original incoming-mail measurement at one unnamed UK ISP; its description of the upstream disconnection repeats journalism and security reports listed in its references.

## Facts

- Before disconnection, "complaints were proving to be ineffective" (p. 1, Introduction). McColo's two upstreams withdrew connectivity on November 11, 2008 after a Washington Post investigation. Repeats contemporaneous reporting, rather than the author's direct observation of the decision. ^f1
- The dataset covers a "seven week period" and an ISP with about 150,000 customers (p. 1, What the data shows). October 6–November 24, 2008; original measurement of incoming mail and filtering outcomes. ^f2

## Views

- Clayton calls the spam reduction "substantial, albeit temporary" (p. 2, Discussion). The immediate drop is supported by his data; longer-term recovery is attributed to Google's March 2009 report, read separately here as [[Spam data and trends - Q1 2009]]. ^v1

## Summary

McColo is a case where pressure on cooperating upstream networks succeeded after direct complaints to the host did not. Withdrawing connectivity disconnected botnet controllers and produced a visible reduction in spam received by the measured ISP.

Clayton's main contribution is to qualify how that success is measured. Spam passed through several rejection and content-filtering stages. The disconnection changed both overall volume and which defenses caught the remaining messages. A headline reduction therefore did not represent every recipient or filtering system equally.

The analogue is a response that removes a major infrastructure dependency while leaving the wider ecosystem able to recover. Immediate loss of connectivity can be substantial and still temporary at the aggregate level. A later return of spam does not demonstrate that McColo itself restarted, just as recovered malicious activity would not necessarily show the same AI deployment survived.

The observation window extends only through late November. The paper's longer-term claim follows a separate Google measurement, which should retain its own population and dates. Combining them into a single uninterrupted global time series would overstate the evidence.

This historical case also does not establish accelerator availability. Botnet controllers used general hosting, and the study measures mail effects rather than inference. Its useful lesson is the power of an upstream intervention and the need to distinguish host removal, workload interruption and system-wide recovery.

## Key numbers

- About 150,000 customers; October 6–November 24, 2008 observation (p. 1; ^f2).
- Invalid-address rejection dropped from some days around 900,000 emails to roughly 50,000 per day (p. 2, Figure 3 discussion); this filter covered only some customers.
- The paper does not measure McColo's total operating lifetime or an individual customer's longest uninterrupted hosting period.

## Methods and limits

One ISP, nonuniform filtering policies, short follow-up and changing blacklist settings. Worldwide headline estimates are repeated sources, not this paper's own global measurement.

## Related original action account

[Spamhaus's contemporaneous account](https://www.spamhaus.org/resource-hub/service-providers/another-one-bytes-the-dust/) identifies upstream cooperation; not used as an independent estimate of global recovery.
