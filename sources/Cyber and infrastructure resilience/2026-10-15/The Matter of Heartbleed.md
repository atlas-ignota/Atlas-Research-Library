---
type: "source"
kind: "paper"
title: "The Matter of Heartbleed"
author: ["Durumeric, Zakir","Li, Frank","Kasten, James","Amann, Johanna","Beekman, Jethro","Payer, Mathias","Weaver, Nicolas","Adrian, David","Paxson, Vern","Bailey, Michael","Halderman, J. Alex"]
issued: "2014-11-05"
publisher: "Proceedings of the 2014 Conference on Internet Measurement Conference"
container-title: "IMC '14"
doi: "10.1145/2663716.2663755"
link: "http://dx.doi.org/10.1145/2663716.2663755"
edition: "14-page proceedings-form author copy"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience","AI infrastructure security"]
topics: ["Malware cleanup tests and recurrence evidence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
read-edition-link: "https://faculty.cc.gatech.edu/~mbailey/publications/imc14-heartbleed.pdf"
---

# The Matter of Heartbleed

## Provenance

Dot Escher draft sampled against the 14-page proceedings-form author PDF, §§3.2, 3.5 and 5.1; the notification result in §7.2 was also read as context. Registry author order differs from the PDF byline, but no byline authors are omitted.

## Who is behind it

University and ICSI researchers measure internet exposure and evaluate their own notification effort. These are original scans and an intervention comparison, with scanner and outcome-definition limitations.

## Facts

- Their scans began "48 hours" after disclosure; estimated scanner false negatives were "6.5% and 10.5%" bounds (§§3.2, 3.5, pp.3, 5). Original source; as of 2014-11-05. ^f1

- Among Alexa sites vulnerable April 9, 10.1% replaced certificates during the month following disclosure; 14% of replacers reused the "same private key" (§5.1, p.7). Original source; as of 2014-11-05. ^f2

## Views

- Library assessment: measure patching, key replacement and full affected-estate repair separately. A positive notification effect is compatible with incomplete remediation. ^v1

## Summary

The study shows why response should be measured beyond public disclosure or a software patch. Initial scanning begins after some rapid operators have already repaired their systems. Scanner false negatives complicate single-scan vulnerability counts. Among sites still vulnerable in that first scan, certificate replacement is uncommon, and some replacements retain the same potentially exposed key. These are separate stages of remediation. The paper’s notification comparison also finds a larger share of contacted operators starting to patch, but at-least-one-host repair is not full fleet cleanup.

## Key numbers

First scans 48 h after disclosure; false-negative estimate 6.5%–10.5% (§§3.2,3.5; f1). 10.1% of April 9 vulnerable Alexa sites replaced certificates; 14% of replacers reused keys (§5.1; f2).

## Methods and limits

Repeated internet scans and certificate observations in 2014; no new probing performed here. Sites already repaired before the first scan are absent from its vulnerable cohort. Certificate replacement does not guarantee key replacement.

## Reproduction limit

The author PDF limits copying to personal/classroom use and says “For all other uses, contact the owner/author(s).” No full text was made.

## 2026-10-16 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Re-read the original 14-page PDF in this session, especially §§3.4,4,6–7; full-text remains unavailable under the previously recorded notice. New focus: protection before disclosure and the first days afterward.

### Facts added
- Passive TLS records from seven research/university networks (~314K users) show Google disabling Heartbeat "at least 12 days" before disclosure, Akamai at least four; completion was observed April 15 and April 18 respectively (§3.4, printed pp.4–5). As of November 2014; original passive measurement. Disabling this extension is observable, but the authors explicitly say servers retaining it might already have been patched. Thus this is not an exact pre-disclosure protection fraction. ^f20261016c2a
- At 48 hours after disclosure, random scans estimated "2.0 million HTTPS hosts" still vulnerable (§3.5, p.5), or 5.9% of HTTPS hosts in that scan. Same date; original population estimate, not an exact initial-vulnerable denominator. ^f20261016c2b
- First observed post-disclosure probing in the monitored networks began "21 hours 29 minutes" afterward (§6.2, p.9). Same date; original observation. The 5,948 observed exploit attempts include online checking/research services; they are not 5,948 attributable criminal intrusions. ^f20261016c2c
- Randomly phased notifications increased contacts beginning repair: after eight days, 39.5% of notified versus 26.8% of not-yet-notified contacts had patched. Endpoint was "at least one host" patched (§§7.1–7.2, p.10). Same date; original intervention. This is an operator-response outcome, not fraction of all vulnerable systems repaired. ^f20261016c2d
- Figure 3, "HTTPS Patch Rate", reports vulnerable public HTTPS-host share declining 6.0% to 1.9% from April 9 to June 4; the authors describe the patch rate slowing markedly after two weeks (§4, p.6). Same date; original scans, beginning after fast initial repair. ^f20261016c2e

### Summary and limits for this question
The study contains actual work during the private window, observed through Heartbeat configuration changes, and actual post-disclosure vulnerability testing. It cannot turn the private-window observations into the share of the exposed internet protected by April 7. Its first broad vulnerability scans began two days later, and extension support is not synonymous with exploitability. Treat the timeline's reports of early Google/Akamai/Cloudflare repairs separately from the authors' direct passive observations.

The randomized notification comparison is more informative about induced action, but occurred three weeks after disclosure and measures at-least-one repair per contact. The displayed 47% improvement is a relative change in that contact-level outcome, not 47% more internet hosts protected. Certificate/key repair remains a separate requirement. See the new [[Cloudflare Heartbleed early patching and corrected key-risk assessment - 2014]] for a named operator's account.
