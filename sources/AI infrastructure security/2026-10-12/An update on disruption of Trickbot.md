---
type: source
kind: post
title: "An update on disruption of Trickbot"
author: ["Burt, Tom", "Microsoft"]
issued: 2020-10-20
publisher: "Microsoft On the Issues"
link: "https://blogs.microsoft.com/on-the-issues/2020/10/20/trickbot-ransomware-disruption-update/"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns","Takedown and sinkhole infrastructure custodians","Abuse reporting and provider response","Malicious-site takedown latency and service coverage"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# An update on disruption of Trickbot

**Provenance.** Microsoft's eight-day follow-up on the Trickbot action. Found by web search. Read in full (downloaded with `fetch-source`).

**Who is behind it.** Tom Burt, Microsoft. A self-report written partly to rebut doubts about the operation ("potentially misleading simplified snapshots"). Independent research (Intel 471, November 2020, not read here) reported Trickbot operators continuing ransomware attacks through another loader.

## Facts

- **Infrastructure counts:** "We initially identified 69 servers around the world that were core to Trickbot's operations, and we disabled 62 of them." Seven of those were IoT devices used as servers. ^f1
- **The operators rebuilt immediately:** "the criminals operating Trickbot scrambled to replace the infrastructure we initially disabled. We tracked this activity closely and identified 59 new servers they attempted to add to their infrastructure. We've now disabled all but one of these new servers." In total, "we have taken down 120 of the 128 servers we identified". ^f2
- **Repeated court orders:** "Since the initial court order we obtained, we've gone back to court and secured subsequent orders to take down the newly activated infrastructure." ^f3
- **Response time:** "We have identified new Trickbot servers, located their respective hosting provider, determined the proper legal methodology to take action, and completely disabled those servers in less than three hours." A provider acted "in one case, in less than six minutes". ^f4
- **Displacement:** the operators were seen "attempting to use a competing criminal syndicate to drop what were previously Trickbot payloads". ^f5
- **Hard nodes:** compromised routers used as command servers "pose a unique challenge for the internet service providers (ISPs) as they must simultaneously work to remediate devices while keeping legitimate traffic uninterrupted". ^f6

## Views

- Microsoft: "Anytime a botnet's server infrastructure is eliminated, the attempt to rebuild is not as simple as setting up new servers. New servers need to be provisioned to begin talking with the botnet's infected devices and issuing commands, all of which takes time." It reads the operators' focus on "setting up new infrastructure, rather than initiating fresh attacks" as success. ^v1
- The goal was time-bounded: "this work has always been about disrupting Trickbot's operations during peak election activity". ^v2
