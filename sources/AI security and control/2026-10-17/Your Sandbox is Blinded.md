---
type: source
kind: paper
title: "Your Sandbox is Blinded: Impact of Decoy Injection to Public Malware Analysis Systems"
author: ["Yoshioka, Katsunari","Hosobuchi, Yoshihiko","Orii, Tatsunori","Matsumoto, Tsutomu"]
issued: 2011
publisher: "Journal of Information Processing"
link: "http://dx.doi.org/10.2197/ipsjjip.19.153"
doi: "10.2197/ipsjjip.19.153"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Compromised incident-response channels and identity trust"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Your Sandbox is Blinded: Impact of Decoy Injection to Public Malware Analysis Systems

**Provenance.** Primary paper; read its same-work IMT reprint, 6(2):633–648, explicitly credited to JIP 19:153–168. [Reprint](https://www.jstage.jst.go.jp/article/imt/6/2/6_2_633/_pdf).

**Who is behind it.** Yokohama National University researchers.

## Facts
- Researchers tested "15 representative existing public MSASs" (abstract, reprint p.633). Original controlled study: nine services in July 2009, six in September 2010 (§5.2). ^f1
- "NSDI was successful against all evaluated public MSASs" (§5.3, reprint p.641). Original experimental result, 2011; harmless test behavior was concealed. ^f2

## Views
- Authors propose address rotation/sharing and anonymity routes, while discussing their weaknesses (§6); no effective end-to-end defence demonstrated. ^v1

## Summary
Submitted decoys reveal a sandbox's network address through callbacks. A cooperating server then withholds behavior from that address. Sample forwarding can expose otherwise hidden analysis infrastructure. This attacks the analyst's observation process without escaping its host.

## Key numbers
- Fifteen services; researcher-controlled cases, not fifteen criminal incidents.

## Methods and limits
- Laboratory attack on real public services. A cited Kaspersky incident is separate evidence, not this experiment's provenance.
