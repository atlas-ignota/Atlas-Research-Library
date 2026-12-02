---
type: source
kind: post
title: "Gameover Zeus re-emerges without peer-to-peer capability"
author: ["Dell SecureWorks Counter Threat Unit Research Team"]
issued: 2014-07
publisher: "Dell SecureWorks (now hosted by Sophos)"
link: "https://www.sophos.com/en-us/blog/gameover-zeus-re-emerges-without-peer-to-peer-capability"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Durability and rebound after botnet takedowns"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Gameover Zeus re-emerges without peer-to-peer capability

**Provenance.**
- **What it is.** Dell SecureWorks' report on GameOver Zeus returning after Operation Tovar. The original Secureworks blog post now sits on sophos.com.
- **Date.** The page shows no date. The month (July 2014) is inferred from the events described (observed 10–11 July 2014), not printed.
- **How found and read.** Found by web search. Read in full (downloaded with `fetch-source`).

**Who is behind it.** Secureworks' research team, one of the two lead technical partners in the takedown. It is reporting on the survival of an operation it helped run.

## Facts

- **The old network stayed captured:** "The infrastructure, including its peer-to-peer (P2P) network, remains under the control of those organizations and is not available to the threat actors who originally operated it." ^f1
- **But a new version appeared:** "CTU researchers observed this latest version of the Gameover Zeus malware at approximately 10:00 am EDT on July 10, 2014 in a spam email sent by the Cutwail botnet". That is about six weeks after the 30 May takedown. ^f2
- **Redesigned:** "The new version has jettisoned the P2P component in favor of a centralized command and control (C2) infrastructure that is based on a previously unseen domain generation algorithm (DGA)." The new algorithm "generates 1,000 domains per day". ^f3
- **Rented resilience:** the new C2 servers "are hosted on a separate proxy botnet that uses a double fast-flux DNS configuration", "operated and rented out by a different threat group". ^f4
- **Small at first:** a sinkholed new domain "was contacted by 177 active compromised systems" in the first twelve hours. ^f5

## Views

- None beyond the factual report; Secureworks recommends blocking the published indicators. ^v1
