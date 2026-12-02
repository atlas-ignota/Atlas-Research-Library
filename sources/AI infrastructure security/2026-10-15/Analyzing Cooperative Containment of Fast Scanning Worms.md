---
type: "source"
kind: "paper"
title: "Analyzing Cooperative Containment of Fast Scanning Worms"
author: ["Kannan, Jayanthkumar","Subramanian, Lakshminarayanan","Stoica, Ion","Katz, Randy H."]
issued: "2005"
publisher: "USENIX Association, SRUTI '05"
link: "https://www.usenix.org/legacy/publications/library/proceedings/sruti05/tech/kannan.html"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Analyzing Cooperative Containment of Fast Scanning Worms

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Read complete seven-page [author copy](https://cs.nyu.edu/~lakshmi/sruti.pdf); PDF pagination. USENIX supplies 2005 metadata.

**Who is behind it.** University of California, Berkeley. Berkeley researchers evaluating their framework, not independent deployment evidence.

## Facts

- Detection delay is an exponential variable ; uniform vulnerability distribution and instantaneous within-network infection also simplify the model. Original assumptions; 2005. Source text: "exponential variable" (§3.1, Worm and Network Model, PDF p.4). source edition 2005; original documented statement; checked 2026-10-15. ^c2i-20261015-112-f1
- Raising the alert threshold from 100 to 1000 reduces containment: drops by as much as 30% . Original simulation result; 2005. Source text: "drops by as much as 30%" (§4.3, Varying Cooperation Parameters, PDF p.6). source edition 2005; original documented statement; checked 2026-10-15. ^c2i-20261015-112-f2

## Views

- Kannan and colleagues conclude cooperation tolerates small malicious minorities, not large collusion (§4.3). Useful conditional trade-off; weak evidence for real-world reliability. ^c2i-20261015-112-v1

## Summary

Alert sharing trades faster protection against false-alarm resistance. Not eradication.

## Key numbers

- Raising the alert threshold from 100 to 1000 reduces containment: drops by as much as 30% . Original simulation result; 2005. (§4.3, Varying Cooperation Parameters, PDF p.6).

## Methods and limits

Differential equations and matching simulations, not field trials; detection/filter evasion excluded (§2.2).

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

## Versions and access

- https://www.usenix.org/legacy/publications/library/proceedings/sruti05/tech/kannan.html
- https://cs.nyu.edu/~lakshmi/sruti.pdf
