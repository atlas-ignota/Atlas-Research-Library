---
type: source
kind: report
title: "2022 Odessa Disturbance: Texas Event—June 4, 2022"
author: ["North American Electric Reliability Corporation", "Texas Reliability Entity"]
issued: 2022-12
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/our-work/reports/white-papers/nerc_2022_odessa_disturbance_report-1.pdf"
accessed: 2026-10-14
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Near-miss and incident sharing among infrastructure operators"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 2022 Odessa Disturbance

**Provenance.** Joint NERC/Texas RE staff report. Read Chapter 2's inter-event follow-up and Tables 2.1–2.2 (printed pp.15–18), plus selected supporting findings, with a parallel reader. Found by following repeated inverter-disturbance analyses. On 2026-10-12 the full-text pass checked f1–f4, v1 and the Key numbers against the PDF (56 pages); all quotes and printed-page locations match. One caveat was added under Methods and limits: the report's Appendix A (p.42) says Plant P's inverter manufacturer is out of business, which does not fit well with the Table 2.2 account in f4. Full text: 2022 Odessa Disturbance - NERC and Texas RE - Full text.

**Who is behind it.** Reliability investigators with generator-owner and manufacturer input. Operator reports identify completed and proposed changes; anonymized plant labels protect identities. Industry participation improves access but reduces outside reproducibility of individual claims.

## Facts

- ERCOT's operator/vendor task force "meets on a monthly basis" to discuss disturbance findings and mitigations (Chapter 2, p.15). As of December 2022; original institutional follow-up record. ^f1
- "Only one solar PV facility" achieved appropriate ride-through from mitigation between the 2021 and 2022 events; it was over 250 miles from the fault (p.15). Original event comparison, not an exposure-controlled failure rate. ^f2
- Plant S's dc-voltage-imbalance firmware fix was "implemented in August 2022" (Table 2.2, p.18). Original reported completed fix, following the June event; no later challenge result supplied here. ^f3
- Plant P's owner reported its manufacturer "will not share protection logic" (Table 2.2, p.18). As of December 2022; NERC repeats the owner's account, not independently observed refusal correspondence. ^f4

## Views

- NERC/Texas RE praise the task force's response but warn that layered protection can expose another trip mechanism after one is fixed (Chapter 2, p.15). Their confidence rests on repeated facility involvement and technical failure records, not a formal causal estimate. ^v1

## Summary

The report distinguishes changes made between two disturbances from changes made or planned afterward. Some owners implemented protection-setting or controller changes before the second event, yet their equipment then tripped through another protection layer. Other mitigations were installed after the second event; still others awaited approval, better logging or manufacturer support. Reading these categories together avoids describing every listed mitigation as both completed and successful.

This is a valuable counterweight to the positive Utah case. Information sharing and a recurring operator/vendor forum produced tangible technical work. They did not make the exposed fleet reliably withstand the next disturbance. Nor does the record justify saying sharing was useless: it helped reveal additional mechanisms and supported later fixes.

Learning effectiveness should mean more than closing the originally identified cause. A fix may need validation against the broader class of harmful behavior. In cyber resilience, an analogous hypothesis is that closing one access path may leave another route to the same operational failure. That analogy is an inference, not a measured cyber result in this electrical-disturbance report.

The source also exposes an adoption constraint: the operator may lack access to internal vendor logic or authority to change it. More incident awareness cannot by itself supply those rights or engineering resources. A precursor-learning pilot should record these bottlenecks and distinguish action plans, installation dates and validated outcomes. The report does not supply a general average effect of sharing or demonstrate recipient corrections beyond the directly involved investigation group.

## Key numbers

- One appropriate ride-through case after inter-event mitigation; more than 250 miles from the second fault (p.15; f2).
- Plant S firmware: August 2022 (Table 2.2, p.18; f3).
- Tables 2.1 and 2.2 are different time windows: between events versus post-June 2022 mitigation. Planned December changes are not evidence of completion.

## Methods and limits

Disturbance investigation, owner/vendor follow-up, anonymized plant comparison. Different electrical exposure and layered failure modes limit attribution. Some statements repeat owners' assessments; no independent audit of all deployed settings or post-fix tests was read. The report is not fully consistent on plant details. For Plant P, Table 2.2 (p.18) says the manufacturer "will not share protection logic", while Appendix A (p.42) says the owner could not determine the overcurrent settings because the manufacturer "is now out of business". Capacity and date figures for Plants C and F also differ between Table A.1 (p.32) and the plant write-ups (pp.33, 36). Plant-level details should therefore be cited with their exact location.

## Additional reading: internal protection and firmware, 2026-10-14

Read Chapter 1's instantaneous AC-overcurrent and AC-overvoltage sections (printed pp.6–11) and Table 2.2 (pp.17–18) from the original public PDF for the HVDC/inverter protection item. These are ordinary grid-disturbance records, not cyber incidents.

### Facts

- One manufacturer's two instantaneous AC-overcurrent thresholds are 1.4 and 1.5 pu and are "not adjustable"; tripping typically occurs within 0.2 ms to protect IGBTs (p.7). As of December 2022; original NERC/Texas RE investigation with manufacturer input. This is not a description of every inverter maker or proof that arbitrary replacement firmware cannot alter the implementation. ^f5
- The proposed remedy for that overcurrent behavior changes switching-control software to avoid excessive currents; installation requires personnel on-site to modify firmware and parameters, and was still in study rather than fleet rollout (pp.7–8), with testing on "actual control boards" (p.8). As of December 2022; original report of manufacturer development and HIL work. Avoiding the trip threshold differs from disabling its protective detector. ^f6
- Other internal AC-overvoltage settings are "not user-settable" but manufacturer technicians can modify them on-site (pp.10–11); the report says both user and manufacturer settings were extended and tested in EMT models and the field. As of December 2022; original manufacturer follow-up reported by investigators. Lack of operator access is not hardware immutability. ^f7
- For one manufacturer, NERC reports that it now "disables this protective function" by default in new inverters: PLL-loss-of-synchronism tripping (p.8). Table 2.2 also records passive anti-islanding disabled at Plant B in September 2022 (p.17). As of December 2022; investigator report based on manufacturer/owner follow-up. These are specified grid-performance protections, not evidence of disabled local IGBT short-circuit protection. ^f8

### Views

- NERC/Texas RE recommend disabling inappropriate phase-jump/PLL trip functions while preserving equipment protection and improving ride-through (pp.8–9). Their reasoning is that these functions can interpret ordinary external faults as reasons to disconnect even when device ratings are not exceeded; no malicious-firmware survival assurance is given. ^v2

### Interpretation and limits

The event evidence contains fixed thresholds, manufacturer-only settings, disabled grid trip functions and firmware changes to controller behavior. Those are four different cases. Table 2.2's pending manufacturer approval to change AC-overcurrent settings at other plants (pp.17–18) does not contradict the fixed thresholds in the particular Chapter 1 case; maker/model and update scope must be retained. The report does not identify a complete analog sensing-to-shutdown circuit or test which internal safeguards survive compromised firmware. This additional reading also supports [[Software-independent grid protection]].

## 2026-10-17 — codex-1 — gpt-6: field changes versus standards compliance

**Provenance.** Fresh helper retrieval of the original public report; read Chapter 2's comparison (printed p.15, PDF p.24) and Chapter 3's review of changes (printed p.27, PDF p.36). Existing topics and earlier facts retained.

- The report says some facilities made changes after the 2021 event but then tripped on other protection in 2022: "subsequently tripped on other unexpected forms of protection" (p.15). Original NERC/Texas RE event comparison as of December 2022, not a PRC-024 violation finding or a representative national retrofit audit. It supports distinguishing a deployed correction from validated ride-through across all trip layers. ^f-c1-20261017-relay1
- ERCOT told investigators it was not approving affected facilities' mitigation actions before field changes or studying their reliability effects first; it required updated models after implementation (p.27). Exact anchor: "Once mitigation plans are implemented at the facility". As of December 2022; report repeats ERCOT's description of its process. This separately dates field implementation and later modeling; no fleet completion percentage is supplied. ^f-c1-20261017-relay2

**View.** NERC recommends before/after performance evidence, ideally hardware-in-the-loop testing, and assessment before settings changes (p.27). This is a recommendation, not confirmation that those validations occurred. The report's adverse events should not automatically be counted as failures to meet PRC-024: the report also calls for a broader performance-based replacement standard (executive recommendations, printed p.viii). ^v-c1-20261017-relay1
