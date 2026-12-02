---
type: source
kind: paper
title: "Lost in the Dream? Measuring the effects of Operation Bayonet on vendors migrating to Dream Market"
author: ["van Wegberg, Rolf", "Verburgh, Thijmen"]
issued: 2018
publisher: "Evolution of the Darknet Workshop at WebSci 2018, ACM"
link: "https://resolver.tudelft.nl/uuid:8c080055-37fb-4f53-a949-099110f91659"
accessed: 2026-10-12
license: "CC BY 4.0, as labelled by TU Delft Research Portal"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Darknet market takedowns and migration"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Lost in the Dream? Measuring the effects of Operation Bayonet on vendors migrating to Dream Market

**Provenance.** Primary five-page workshop paper found following Bayonet migration references. Read the [TU Delft repository PDF](https://repository.tudelft.nl/file/File_d40dfa86-f8ae-45b0-b7e3-589fe5d88f90), including methods and discussion. The research-portal PDF route returned 403; its metadata page labels the file CC BY. Earlier 2017 TNO/news accounts are preliminary versions, not this final sample.

**Who is behind it.** Van Wegberg was at TU Delft/TNO; Verburgh at TNO, the Dutch applied-research organization. The intervention-evaluation framing favors evidence useful to law enforcement. No funding or conflict statement was identified in the paper read. Direct measurement of vendor identifiers, rather than interviews about motives.

## Facts

- The final cohort contains "n=220" newly registered Dream vendors between July 1 and September 1, 2017 (§§3–4, p. 3). Grams searches linked prior usernames and PGP keys; original analysis, published 2018. ^f1
- Dream forum registrations rose from about 20 per day to "more than 60" from July 2017, with peaks of 180 (§3, p. 3/Fig. 1). Forum membership proxies the community; registrations do not establish completed sales. Original, 2017 observations. ^f2
- The text assigns 40% of new vendors to AlphaBay and describes the identifiable Hansa-only flow as "near absent" at 2% (§4, p. 4). This is a share of new Dream vendors, not a share of all old Hansa vendors; see denominator inconsistency below. Original, July–August 2017. ^f3
- In the stated 131-vendor migrant cohort, "two-thirds" made no noticeable identifier change; 20% changed a key, 8% a username and 6% both (§5/Fig. 4, p. 4). Original, same window; both-change cases were linked through residual clues. ^f4

## Views

- Van Wegberg and Verburgh interpret the post-Hansa rise of previously unlinked identities as possible reputation abandonment after a covert police takeover. They explicitly admit these could also be genuinely new vendors. Their claim of stronger disruption than a simple closure is preliminary, with long-run persistence left unresolved (§§4, 6–7). ^v1

## Summary

Bayonet combined a straightforward AlphaBay takedown with a covert takeover and subsequent closure of Hansa. This paper asks whether those interventions produced different vendor behavior in the surviving Dream market. It follows forum membership from daily snapshots and identifies a short cohort of new vendors, then uses the Grams search engine to trace past usernames and encryption keys. The registration surge begins during the July operation. It establishes that the community did not simply disappear when its largest sites were removed.

The more distinctive observation concerns linkability. Identifiable AlphaBay migrants initially arrive rapidly. After Hansa's closure, identifiable Hansa arrivals stagnate while unlinked new identities keep arriving. Some linked migrants change a username or key. The authors interpret that pattern as fear of police identification and an incentive to discard a valuable reputation. Such a response imposes rebuilding costs even when sellers continue working elsewhere.

That interpretation is not a count of criminals deterred. Successful identity resets are deliberately hard for this method to detect; actual newcomers and old sellers with new identifiers occupy the same residual category. Nor does the design provide a denominator containing every Hansa seller or track all alternative destinations. A small Hansa-to-Dream share therefore cannot show that the rest quit trading. The paper itself calls for longer follow-up and better comparison with earlier operations.

The covert takeover potentially affected relationships and identities beyond the seized servers. That mechanism is relevant to human clandestine markets, but it cannot be assumed to affect software replicas that can copy state and credentials cheaply. The final 2018 paper also differs from preliminary 2017 coverage: it uses 220 new vendors, rather than the earlier 195-vendor cohort, and reports different identifier-change shares.

## Key numbers

- 220 new vendors, July 1–September 1, 2017 (§§3–4; ^f1).
- Approximately 20 → over 60 daily forum registrations; some days 180 (§3/Fig. 1; ^f2).
- Stated linked cohort 131; reported identifier changes 20% key, 8% username, 6% both, 66% neither (§5/Fig. 4; ^f4).

## Methods and limits

- Forum participation is voluntary. The authors call it a lower bound on the market community and have only a short period after Bayonet. Grams later closed, preventing exact replication (§7).
- Internal numerical inconsistency: §4's 40% AlphaBay and 2% Hansa, together with Fig. 3's 8% both, imply about 110 migrants, while the text specifies 131. Figure screenshots could not be rendered in this tool session; the discrepancy is left unresolved. Do not infer a precise fraction that reset both identifiers.
- Event dates also differ within the paper: §1 says July 5/21, while §3 says July 4/20. Use official records for arrest dates and the July 20 Hansa announcement.
