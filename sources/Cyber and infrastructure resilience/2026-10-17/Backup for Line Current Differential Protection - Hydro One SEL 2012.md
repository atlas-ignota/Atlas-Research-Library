---
type: "source"
kind: "paper"
title: "Backup considerations for line current differential protection"
author: ["Hodder, Steven","Kasztenny, Bogdan","Fischer, Normann"]
issued: "2012"
publisher: "2012 65th Annual Conference for Protective Relay Engineers"
link: "https://doi.org/10.1109/CPRE.2012.6201224"
doi: "10.1109/cpre.2012.6201224"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Backup Considerations for Line Current Differential Protection

## Provenance
IEEE 2012 conference paper; DOI helper verified title, authors and date. Read channel/relay unavailability, backup selection and Hydro One practice in the [author-hosted PDF](https://selinc.com/api/download/99434/?lang=en). Its history lists April 2012 conference presentation/revision, October 2012 WPRC and a 2014 collected volume as versions of this work. No full text made: cover requires permission for "redistribution to servers or lists".

## Who is behind it
Steven Hodder worked for Hydro One; Bogdan Kasztenny and Normann Fischer worked for SEL. Strong utility/vendor engineering expertise and product interest. This is a technical analysis of backup strategies and historical Ontario practice, not a current binding standard, new field failure dataset or attack experiment.

## Facts
- For line-current differential (87L), "a failure of a nonredundant channel makes the scheme unavailable" (p.1). Two-terminal hot standby can maintain 87L after one path fails; three-terminal master/slave configurations can return in-band direct-transfer-trip commands from the surviving master, adding the return-path delay (§II.A, p.2). Original 2012 engineering description. ^f1
- The described utility timed-backup path includes "A 400-millisecond timed trip" from overreaching Zone 2, or inverse-time zero-sequence protection with a one-second minimum (§III.C, p.4). Original historical Ontario practice, 2012; these are that scheme's settings, not universal NERC clearing limits. ^f2
- Backup logic waiting for total 87L failure can produce an "extremely delayed trip or failure to trip" during an intermittent channel problem (§VI.B, p.8). Original conditional engineering finding, 2012; no incident frequency reported. ^f3
- Hydro One's protection SONET routes are "static (pinned)"; it avoids switching them after failure because delay/asymmetry can change (§VII, pp.10–11). Shared add/drop multiplexers can affect A/B channels together; redundancy must cover that common component. Original utility practice reported in 2012. ^f4
- Intentional test modes, user-configured logic, diagnostic responses and settings changes can remove differential elements or all functions of a relay (§II.C–D, p.3). Exact source anchor: "user configuration". Original engineering description; no unauthorized access demonstrated. ^f5

## Views
- The authors favor backup strategies that consider partial/intermittent failure and the required speed/selectivity, rather than waiting only for a complete communication failure alarm (§§IV–VI). Earlier backup availability improves dependability but can expose less-selective functions. ^v1
- The paper reports that losing both A/B instantaneous paths on impactive circuits can require line removal even if time-delayed backup remains (§III.C, pp.4–5). This is historical utility operating policy, not a claim that slower backup is physically absent. ^v2

## Summary
The source distinguishes unavailable differential logic, unavailable communications and unavailable whole relays. A sound backup design must consider which functions survive each condition. Channel redundancy can preserve differential protection in a two-terminal installation, but multi-terminal master/slave arrangements and stub-bus modes have additional dependencies. A returned transfer-trip signal is part of some fallback configurations; it is not an independent guarantee when its return path also fails.

The authors describe several ways of enabling local distance or overcurrent backup. A significant edge case is a channel that repeatedly degrades without satisfying the logic for a complete failure. Waiting for that diagnosis before starting backup timing can make clearing much slower than expected or prevent it. Leaving suitable underreaching elements available, or earlier enabling backup, changes the tradeoff between dependability and unwanted operation.

Hydro One practice gives a concrete complete-system context. Separate A/B protection normally uses separated DC supplies, circuits and communication arrangements, yet shared network equipment can still affect both systems. The described SONET paths are pinned to avoid latency/asymmetry changes from rerouting. Historical timed backup includes 400-ms Zone 2 and a sequence-overcurrent path with at least a second of delay; a line may still need removal when its required high-speed protection is gone.

These details prevent treating slower backup as either universally adequate or universally absent. The appropriate outcome depends on relay state, remaining channels, fault location and system stability requirements. The source predates current packet migrations and establishes no contemporary installation share or malicious-control result.

## Key numbers
- 400-ms Zone 2 and minimum one-second sequence overcurrent in the described utility practice (§III.C, p.4; f2).

## Methods and limits
Engineering synthesis and utility practice. Apparent reversed available/unavailable wording in §III.B p.4 is inconsistent with the subsequent utility discussion; that paragraph is not used to state NERC requirements. The paper repeats the NERC phase-comparison channel-delay event; that is one event, separately recorded in [[Phase Comparison Channel Delay - NERC 2010]], not independent corroboration.
