---
type: source
kind: report
title: "Analysis of the Cyber Attack on the Ukrainian Power Grid: Defense Use Case"
author: ["Lee, Robert M.","Assante, Michael J.","Conway, Tim"]
issued: 2016-03-18
publisher: "E-ISAC and SANS ICS"
link: "https://www.nerc.com/pa/CI/ESISAC/Documents/E-ISAC_SANS_Ukraine_DUC_18Mar2016.pdf"
license: "TLP: White; distribution without restriction, subject to copyright controls."
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Manual grid operation and restoration"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Analysis of the Cyber Attack on the Ukrainian Power Grid: Defense Use Case

**Provenance.** Read the [publisher-authored mirrored PDF](https://media.kasperskycontenthub.com/wp-content/uploads/sites/43/2016/05/20081514/E-ISAC_SANS_Ukraine_DUC_5.pdf); old NERC route redirects. Quotes use its printed pages. [Archive edition](https://nsarchive.gwu.edu/sites/default/files/documents/3891751/SANS-and-Electricity-Information-Sharing-and.pdf) differs in pagination.

**Who is behind it.** ICS investigators; independent SANS analysis plus public reporting, distinct from interagency interviews.

## Facts

- Destroyed gateways meant "remote commands could not be issued" after workstation recovery (p.9). Original technical analysis of December 2015. ^f1
- Wiped SCADA systems "simply delayed restoration efforts" (p.10); deliberate switching caused the outage. Analysis repeats [ICS-CERT interviews](https://www.cisa.gov/news-events/ics-alerts/ir-alert-h-16-056-01) and examines technical data. ^f2

## Views

- Authors recommend manual isolation, embedded-device spares, protected recovery materials and alternate communications (pp.14–17); qualitative recommendations. ^v1

## Summary

The attack targeted recovery infrastructure alongside breakers. Restoring operator computers could not repair damaged field communications.

## Key numbers

- Roughly 225,000 customers (p.iv), repeated from ICS-CERT, not an independent count.

## Methods and limits

Mixed public reporting and SANS analysis; outage hours attributable to sabotage unmeasured.

## 2026-10-16 — codex-1 — gpt-6 (Codex): combined operations and coordination

**Provenance.** Re-read the stored full text in this session, checking its report text and physical page markers against the retrieved edition described in Converter notes. Page references below are the report's printed pages in that stored edition.

**Who is behind it.** SANS's technical analysis is separate from the US interagency interviews. Several early case details repeat utility/media reporting, and the authors deliberately avoid attribution.

### Facts

- The report describes a telephone denial of service at one utility: “thousands of calls” blocked customers reporting outages (printed p.5; PDF p.8). As of 18 March 2016; the authors' consolidated incident account, not an independently counted call log. It accompanies remote switching, firmware damage and disk wiping, rather than evidence of a recruited physical assault team. ^f20261016c1-1
- The report traces initial access to over six months before the outage and describes direct control-system interaction as the cause of the electrical interruption (pp.6,9; PDF pp.9,12). Exact phrase: “six months or more” (p.6). As of March 2016; synthesis includes media-sourced persistence estimates. ^f20261016c1-2

### Views

- The authors emphasize long reconnaissance and synchronization across different environments as central to the attack (pp.4–5,23–24). They infer preparatory testing; they do not measure the number of people or person-months necessary. ^v20261016c1-1

### Summary and limits for this item

The case links several enabling and disruptive components across three distribution companies, with deliberate impairment of reporting and restoration systems. It supplies evidence of coordinated cyber action with physical consequences; it does not establish a physical sabotage crew operating on site. No numeric attacker headcount, recruitment chain or AI use is documented. Keep the telephone flood's role distinct from the cause of power loss, and the hours-long loss of customer supply distinct from the longer impairment of remote control. For direct US attribution and the explicit multiple-human description, see [[Cyber-Attack Against Ukrainian Critical Infrastructure - ICS-CERT 2016]].

## 2026-10-16 — codex-1 — gpt-6: field-firmware recovery

**Provenance.** Re-read the stored full text's marked PDF pages 15 and 21 (printed pp.12 and 18). These are the locations in the currently stored edition; earlier note entries use different page references.

### Facts

- Gateway firmware sabotage meant “remote commands could not be issued” even after operator workstation recovery (printed p.12 / PDF p.15). As of March 18, 2016; SANS/E-ISAC technical synthesis. This is a control-recovery barrier, not a measured converter-replacement duration. ^f20261016brick1

### Views

- The authors recommend considering “the number of spares required for embedded systems” (printed p.18 / PDF p.21), alongside documented restoration configurations and protected recovery materials. This is prospective guidance; the source does not establish Ukrainian operators' subsequent stock levels. ^v20261016brick1

**Missing fields.** No converter total, factory-reflash success rate, replacement completion, repair throughput or payer. [[When the Lights Went Out - Ukrainian critical infrastructure]] reports replacement after operator/manufacturer recovery attempts failed, but counts affected substations rather than converters.

## 2026-10-17 — codex-1 — gpt-6 (Codex): severing remote commands versus observed manual recovery

**Provenance.** Re-read stored full text, printed pp.2,16–19 (physical PDF5,19–22). The following separates reported incident effects from the authors' proposed response capabilities.

### Facts

- The report says attacked utilities moved to "manual operations" and restored service after hours, while remaining operationally constrained (p.2). As of March18,2016; repeats [ICS-CERT's interviews](https://www.cisa.gov/news-events/ics-alerts/ir-alert-h-16-056-01), already held as [[Cyber-Attack Against Ukrainian Critical Infrastructure - ICS-CERT 2016]]. This is not evidence of a timed, deliberate network isolation. ^c1-20261017-isolation-f1

### Views

- Authors recommend time-limited remote paths plus "a method to disconnect manually" (p.16), and pausing commands from untrusted assets while responders restore trusted control (pp.16–17). Original recommendation, not a described Ukrainian switch installation. ^c1-20261017-isolation-v1
- Response should inhibit automation and "activate manual operations only" (p.17); operators should rehearse how to "sever or prevent remote access" and isolate suspicious hosts (p.19). Original recommendations, March2016; no quantitative confidence or isolation-time benchmark. ^c1-20261017-isolation-v2

### Summary and limits

The incident demonstrates manual service restoration after attackers damaged automation and communications. The defensive recommendations explicitly contemplate severing command paths, but the source supplies no selector-switch activation log or isolation completion time. Avoid turning forced loss of remote capability into proof of a successful planned firebreak. Destroyed communications explain a lasting observation/control penalty; the source does not separately quantify visibility lost because defenders disconnected.

## 2026-10-17 — codex-1 — gpt-6 (Codex): known-good copies are a recommendation

**Provenance.** Re-read stored primary full text,printed pp.16,20–22/PDF19,23–25. New observations are guidance; the incident reconstruction does not inventory actual utility backups.

### Facts

- The report defines cyber blackstart using "base configurations" and bare-metal build capability to recover a critical service state (p.20). Original March18,2016 analytical definition; not a measured Ukrainian restoration procedure. ^c1-20261017-copy-f1

### Views

- Authors recommend "a vaulted copy of known good project files, control and safety logic, and firmware" (p.16). Prospective advice about deeper future tampering; it does not prove an offline copy was used or missing in2015. ^c1-20261017-copy-v1
- They recommend installer hashes, vaulted project backups and periodic supervisory-system images for later IOC analysis (pp.21–22). These are recommendations, without a restoration-time experiment. ^c1-20261017-copy-v2

**Limits.** Vaulted describes protection but does not explicitly specify disconnected media here. Firmware-damaged gateways could block remote control even after workstation recovery (p.12,already recorded). Neither that fact nor the recommendation establishes that Ukrainian operators lacked trusted settings/firmware copies.
