---
type: source
kind: paper
title: "Detecting Censor Detection"
author: ["Fifield, David", "Tsai, Lynn", "Zhong, Qi"]
issued: 2017-09-25
publisher: "arXiv"
link: "https://arxiv.org/abs/1709.08718"
arxiv: "1709.08718"
accessed: 2026-10-17
license: "CC0 1.0 (license linked from arXiv record)"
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

# Detecting Censor Detection

**Provenance.** Read arXiv v1, especially §§3–5 and limits/discussion; DOI/arXiv metadata verified with `bib`. The arXiv record links CC0. Found through the authors' [project page](https://www.bamsoftware.com/proxy-probe/), which also links the earlier FOCI 2016 paper *Censors’ Delay in Blocking Circumvention Proxies*; that shorter predecessor is a separate work, not an additional version reproduced here.

**Who is behind it.** UC Berkeley researchers collaborating with Tor developers, OONI and ICLab. They want more realistic censor threat models. They disclose sparse country coverage and distinguish measured behavior from hypotheses about manual work and source-code monitoring.

## Facts
- They tested default obfs4 bridge TCP reachability “every 20 minutes” from sites in the US, China, Iran and Kazakhstan for roughly a year (§4). Coverage was incomplete outside the US; some later OONI/ICLab tests were daily. They collected over 5.9 million probe results overall (§5). Original test series, mainly 2015–2016 with later extensions; no national user-weighted sample. ^f1
- During the first six release batches, blocking lag after the first public release was “7, 2, 18, 10, 35, and 6 days” (§5, p.5), and up to 57 days after the first public ticket. Original observed batch timings; address exposure, software release and block are separate clocks. No delay is a guaranteed future survival window. ^f2
- By October 2016, new default bridges were blocked before public release, after code/ticket publication (§5.3). Whole-address blocking ultimately defeated port rotation: “all our bridges” were blocked on their full IPs by the end of December 2016 (§5, p.8). Original observations of the monitored set; not all private Tor bridges. ^f3
- Whole-address blocks also reached SSH and Orbot-only bridge ports on the same hosts (§5.5 and §5, p.8). On 27 March 2016, normally blocked monitored bridges were reachable around 10:00–18:00 UTC (§5.8); its overlap with reported Google restoration is a correlation with separate reporting. Original bridge tests; no quantified count of unrelated tenants harmed. ^f4
- The source explicitly warns that TCP success does not ensure a usable Tor circuit (§4). In its Iranian test site, bridges stayed TCP-reachable (§5), whereas limited Kazakh bootstrap tests could stall after the handshake (§6). Original measurements; these are not claims about Iran's later 2018 Telegram ban. ^f5

## Views
- Fifield, Tsai and Zhong argue that censor behavior can lag obvious discovery opportunities, then improve abruptly; defensive designs should be grounded in measured operational behavior, while preserving strong threat models. Their explanation that a censor switched from black-box testing to reading source is an inference from release/ticket timing and a commented-out bridge experiment, not access to its workflow. ^v1

## Summary
This study follows public default bridges built into Tor Browser, rather than assuming that all addresses must remain secret. Initially, censors left newly released obfs4 endpoints working for days or weeks, blocked batches together, and generally filtered individual ports. Rotating ports on the same address could therefore restore access. In late 2016 the monitored behavior changed: bridges could be blocked before release and entire addresses were filtered, including unrelated ports and Orbot endpoints sharing those machines.

The source is strong evidence about adaptation, discovery delay and collateral scope at a host. It does not measure the proportion of national users disconnected. Even a full set of monitored default bridges becoming unreachable does not imply all secret bridges failed. Differences between two addresses in the same Chinese AS, temporary outages in filtering, and the discrepancy between TCP success and complete Tor bootstrap all limit simple extrapolation. The authors also cross-check some observations with bridge-side traffic counts, noting a disagreement that could reflect regional differences.

## Key numbers
- First six release-to-block delays: 7, 2, 18, 10, 35, 6 days; §5 prose, not inferred from a flattened table.
- 20-minute custom probe spacing and over 5.9 million total probes; §§4–5.

## Methods and limits
Probe coverage varies by site and time; US controls distinguish host outages. The source is a preprint and includes tentative explanations. Full-IP suppression, port-specific suppression, TCP acceptance and full circuit bootstrap must remain separate endpoints.
