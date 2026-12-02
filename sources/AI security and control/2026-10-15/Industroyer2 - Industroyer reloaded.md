---
type: "source"
kind: "post"
title: "Industroyer2: Industroyer reloaded"
author: ["ESET Research"]
issued: "2022-04-12"
publisher: "WeLiveSecurity"
link: "https://www.welivesecurity.com/2022/04/12/industroyer2-industroyer-reloaded/"
tier: 2
accessed: "2026-10-15"
areas: ["AI security and control"]
topics: ["Maintaining readiness for rare incident response"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Industroyer2: Industroyer reloaded

**Provenance.** Read ESET's executive summary, response description and attack timeline. The linked CERT-UA original returned a JavaScript shell and was not independently read.

**Who is behind it.** ESET researchers participated in the response with CERT-UA; a technically detailed original vendor account. Attribution and efficacy assessments have vendor/participant interests.

## Facts
- ESET worked with CERT-UA to "remediate and protect this critical infrastructure network" at a Ukrainian energy provider (opening response description). As reported 2022-04-12; original participant account. ^f1
- Joint analysis identified Industroyer2 targeting "high-voltage electrical substations", alongside Windows/Linux/Solaris destructive malware (same section and key points). As of publication; original technical investigation. ^f2
- The timeline schedules destructive execution on 2022-04-08; initial entry and IT-to-ICS movement remain unknown, with the authors saying "we don’t know" (opening/timeline). Original investigation; attack timestamps are not responder activation times. ^f3

## Views
ESET attributes the attack to Sandworm with explicitly high confidence, based on malware and operational evidence (key points). No confidence interval or independent replication. ^v1

## Summary
This is a concrete account of what private specialists did: malware discovery/analysis and joint network remediation/protection with the national CERT in a critical-infrastructure incident. It gives neither the government request, contractual basis, price, responder arrival nor restoration time. The separate UK-funded programme also names Industroyer2; neither source establishes that the UK paid ESET.

## Key numbers
8 April 2022: planned destructive actions, not call-out (f3).

## Methods and limits
Malware/host-artifact analysis with undisclosed victim; no independent CERT-UA text retrieved. No quantified prevented outage is established by this note.

## 2026-10-17 — codex-1 — gpt-6

**Provenance.** Read the original ESET article's full textual analysis and timeline this session, plus the expanded conference version by Anton Cherepanov and Robert Lipovsky, *Industroyer2: Sandworm's Cyberwarfare Targets Ukraine's Power Grid Again*, Black Hat USA 2022: https://i.blackhat.com/USA-22/Wednesday/US-22-Cherepanov-Industroyer2-Sandworms-Cyberwarfare-Targets-Ukraines-Power-Grid-Again.pdf . Same research, retained here as another version rather than a second source note. The government advisory previously unavailable has now been read independently: [[April 2022 Sandworm energy attack - CERT-UA 4435]]. Existing topics retained.

### Facts

- The 2022-04-08 timeline distinguishes 14:58 UTC wiper deployment, 15:02:22 UTC task creation, 16:10 UTC scheduled grid payload and 16:20 UTC scheduled wiping on that machine: "Scheduled execution of Industroyer2" (Figure 2 textual timeline). Original ESET analysis; as of 2022-04-12. These are attacker timestamps, not discovery or customer restoration. ^f4
- The sample embeds eight device IP addresses: "eight different IP addresses" (section Industroyer2). Original sample analysis; as of 2022-04-12. Device targets are not eight demonstrated breaker operations or substations. ^f5
- The 2022-03-23 PE timestamp is compilation evidence: "compiled on 2022-03-23" (section Industroyer2). Original; as of 2022-04-12. It does not date deployment. ^f6
- ESET says initial entry and IT-to-ICS movement remained unknown: "we don’t know" (opening analysis). Original; as of 2022-04-12. This limits what the vendor report establishes about access paths. ^f7
- Conference slides 63 and 67–71 separately show attacker scheduling and possible detections: suspicious IEC-104 traffic, Impacket movement, Meterpreter and group-policy tasks; "Detection opportunities" (slides 69–71). Original presenter material; as of Black Hat USA 2022. Proposed hunting opportunities do not establish what triggered this victim's alarm. ^f8

### Views

- ESET assesses wiping as intended to delay operator recovery of control consoles (section CaddyWiper); inferred intent, not a measured restoration delay. ^v2
- The conference version recommends early detection and prevention (slide 75); no quantified account of which measure prevented this operation. ^v3

### Additional limits and related accounts

The sample's communication with protection relays does not establish destroyed protection hardware. Neither version gives customer interruption duration, a repair sequence or completed post-incident controls. Government and reported utility remarks are separate: [[April 2022 grid attempt containment and sensors - SSSCIP briefing]], [[Industroyer2 detection and ESET call-in - Black Hat reporting]] and [[Industroyer2 utility identity and manual IT recovery - Forbes Ukraine]]. The latter's manual recovery concerns damaged systems; it does not prove service was lost and restored by manually reclosing breakers.