---
type: source
kind: paper
title: "A multi-perspective view of Internet censorship in Myanmar"
author: ["Padmanabhan, Ramakrishna","Filastò, Arturo","Xynou, Maria","Raman, Ram Sundara","Middleton, Kennedy","Zhang, Mingwei","Madory, Doug","Roberts, Molly","Dainotti, Alberto"]
issued: 2021-08-23
publisher: "Proceedings of the ACM SIGCOMM 2021 Workshop on Free and Open Communications on the Internet"
link: "http://dx.doi.org/10.1145/3473604.3474562"
doi: "10.1145/3473604.3474562"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Internet shutdown execution and residual connectivity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# A multi-perspective view of Internet censorship in Myanmar

**Provenance.** Read [author-hosted paper](https://ramakrishnansr.com/assets/myanmar.pdf), methods and appendix, found through IODA/OONI searches. Helper verified bibliography. Related versions: [OONI March 2021 preliminary report](https://ooni.org/post/2021-myanmar-internet-blocks-and-outages/) and [November paper summary](https://ooni.org/post/2021-multiperspective-view-internet-censorship-myanmar/); same investigation, not separate notes.

**Who is behind it.** CAIDA/UC San Diego, OONI, Michigan and Kentik researchers. Original measurements; main paper peer reviewed, appendix explicitly not peer reviewed. Commercial Kentik data is not a public national census.

## Facts
- Coup-day visible /24s fell 695 to 376, "a decrease of 46%" (§3.2, p.29). Initial loss January 31 21:00 UTC affected Ooredoo AS132167/Telenor AS133385; MPT AS9988/Mytel AS136255 followed after midnight. Original 2021 IODA measurements, not a traffic percentage. ^f1
- Frontiir AS58952 and YTP AS18399 "did not face a significant outage" during that initial event (§3.2, p.29). Original provider comparison; does not apply to later curfews. ^f2
- February 6's 28-hour outage retained some BGP/probe responses, but "negligible traffic was sent" in Kentik (§3.2, pp.29–30). Original sampled traffic; residual router responses need not imply users online. ^f3
- Curfews ran "for 72 nights", February 14–April 28, usually eight hours beginning 18:30 UTC/01:00 local (§3.2, p.30). Original multi-signal measurements. ^f4
- Cellular restrictions from March 15 persisted into mid-May and were "not visible in IODA’s datasets", but were visible in Kentik (§3.2, p.30). Original measurements; IODA has cellular/CGNAT blind spots. ^f5

## Views
- Authors infer increasing coordination from uneven initial enforcement followed by synchronized curfews, without claiming a single national kill switch. ^v1

## Summary
Different sensors reveal different layers of the shutdown. Routing/probes captured extensive curfews but missed prolonged cellular restrictions that sampled flow data exposed.

## Key numbers
- 46% is visible /24 loss; 28 hours is the final paper's weekend-event duration (f1,f3).
- Earlier OONI reporting's roughly 30-hour window uses different onset/end estimates.

## Methods and limits
IODA, OONI and sampled Kentik flows through May 2021; no national user fraction or private order timestamp. No full text: author PDF restricts uses beyond personal/classroom copying. Bibliographic metadata supplies CC BY 4.0 for the publisher version, but publisher landing/PDF returned HTTP 403, leaving the edition/licence conflict unresolved.
