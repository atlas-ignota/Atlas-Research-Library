---
type: source
kind: paper
title: "Examining How the Great Firewall Discovers Hidden Circumvention Servers"
author: ["Ensafi, Roya", "Fifield, David", "Winter, Philipp", "Feamster, Nick", "Weaver, Nicholas", "Paxson, Vern"]
issued: 2015-10-28
publisher: "Proceedings of the 2015 Internet Measurement Conference"
link: "https://doi.org/10.1145/2815675.2815690"
doi: "10.1145/2815675.2815690"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Internet shutdown execution and residual connectivity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Examining How the Great Firewall Discovers Hidden Circumvention Servers

**Provenance.** Read the IMC 2015 PDF via [CensorBib](https://censorbib.nymity.ch/pdf/Ensafi2015b.pdf), particularly §§3–5.2 and protocol-level countermeasures. Table 3 (printed p.450/PDF p.6) and its row/column alignment were visually checked. DOI verified. No full-text reproduction: the PDF says “To copy otherwise, or republish” requires permission, and explicitly includes posting on servers/redistributing; this retrieved edition does not carry an open-reuse license.

**Who is behind it.** Researchers at Princeton, Berkeley/ICSI and Karlstad, including Tor/circumvention specialists. Original private test infrastructure avoids real-user traffic; logs from one author-operated multipurpose server provide a longer history. These are selected experimental networks, not a representative Chinese user panel.

## Facts
- In the Shadow experiment (December 2014–February 2015, Table 1), six Chinese clients in CERNET and Unicom each contacted an assigned EC2 bridge. Success meant “TCP handshake succeeded” (§5.1). Table 3 reports the following counts; **these are repeated attempt shares, not national user or traffic shares**. Original experiment; visual table check completed. ^f1

| Client network / transport | Successful attempts | Failed attempts | Total |
| --- | ---: | ---: | ---: |
| CERNET / vanilla Tor | 639 (12%) | 4,490 (88%) | 5,129 |
| Unicom / vanilla Tor | 90 (2%) | 3,864 (98%) | 3,954 |
| CERNET / obfs2 | 4,584 (98%) | 81 (2%) | 4,665 |
| Unicom / obfs2 | 4,153 (89%) | 515 (11%) | 4,668 |
| CERNET / obfs3 | 5,015 (98%) | 95 (2%) | 5,110 |
| Unicom / obfs3 | 3,402 (86%) | 552 (14%) | 3,954 |

- Mostly blocked vanilla bridges briefly accepted connections “roughly every 25 hours” (§5.1/Figure 4). Original time series; the authors infer a possible fail-open/update artifact, not an intentional grace period or lasting restoration. ^f2
- In the separate January 2015 Sybil experiment, 56% of confirming probes arrived within one second, with “median 552 ms” (§5.2). This is time to probe, **not time to effective blocking**. Subsequent probing reappeared around 12 hours later; operation had become much faster than the 15-minute batches described in 2011. Original controlled measurements. ^f3
- Their controlled 2015 clients often retained obfs2/obfs3 access despite the observed ability to probe those protocols (§5.1). Later protocols obfs4/ScrambleSuit required a “server-speciﬁc secret” in the initial client message (§3.4), making an address alone insufficient for a confirming probe. Original experiment for older transports; protocol-design description for successors. ^f4

## Views
- Ensafi and colleagues argue that opaque traffic can trigger a second, active test that resolves the censor's uncertainty without blocking all ordinary TLS. Access control and differences between probe and genuine-client implementations can resist this; their modified bridge ignored obsolete Tor protocol versions and escaped blocking during a short test (§5.5), at the cost of excluding older clients. ^v1

## Summary
The paper joins controlled bridges and clients, induced probing at many ports, retrospective application logs, and counterprobes of the probing system. It finds fast reactive discovery of conventional Tor endpoints, but substantially higher reachability for the tested obfuscation transports. Connection success remained network- and protocol-dependent, and even blocked vanilla bridges had periodic brief openings.

The six-row table is particularly useful because it puts failures over an explicit attempt denominator. It does not show that 88–98% of Chinese Tor users lost all access: a user could switch transport or endpoint, and the experiment follows a small fixed set of client/bridge pairs. The subsecond result measures the censor's diagnostic probe arrival. The paper also discovers attempts to identify Google App Engine fronting and SoftEther endpoints, broadening the target beyond Tor. It does not quantify damage to unrelated hosted services.

## Key numbers
- Vanilla failed attempts: 88% CERNET / 98% Unicom; obfs2/obfs3 failures 2–14% depending on network/transport: Table 3.
- 56% of probes under one second; median 552 ms: §5.2, separate from blocking latency.

## Methods and limits
Shadow clients tested initially every 15 minutes, then every five minutes; an outside control removed bridge-side outages (§4.1). Tables 1 and 3 were inspected as rendered pages, including dataset dates and success/failure column alignment. Logs have truncation and conservative classification limits; no representative national outage estimate.
