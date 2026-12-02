---
type: source
kind: report
title: "Final Report on the August 14, 2003 Blackout in the United States and Canada: Causes and Recommendations"
author: ["U.S.-Canada Power System Outage Task Force"]
issued: 2004
publisher: "U.S. Department of Energy and Natural Resources Canada"
link: "https://www.energy.gov/sites/prod/files/oeprod/DocumentsandMedia/BlackoutFinal-Web.pdf"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Planned islanding and microgrid resilience"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Final Report on the August 14, 2003 Blackout in the United States and Canada: Causes and Recommendations

**Provenance.** Read relevant cascade, island and restoration passages, especially pp.73–74, 91–102 and 163; April 2004 edition.

**Who is behind it.** Binational official investigation, drawing on operator records and simulation. Not an attack experiment.

## Facts

- Protection "leaves the generator in good condition" for restoration (p.91). Original mechanism explanation from August 2003 investigation. ^f1
- New England/Maritimes island was "able to remain operational" (pp.97–98), though southwestern Connecticut lost power. Original event reconstruction, 2003. ^f2
- A surviving western New York island served "about 5,700 MW" and supported restoration in New York/Ontario (p.100). Original reconstruction, 2003. ^f3

## Views

- Task force judged proposed cascade-detect/separate schemes ineffective for this event (p.92); this does not test advance threat-warning separation. ^v1

## Summary

Surviving islands supplied loads and restart resources. Protection preserved assets but some impedance-relay trips propagated the cascade. Island stabilization required generation/load balance and operational intervention.

## Key numbers

5,700 MW above; fast-start generation and manual load cuts supported New England stabilization (p.102 note 7).

## Methods and limits

Reconstructed event plus simulations; automatic/event-driven separation, not Stockton's preplanned nationwide strategy. Recovery benefited from external energized systems (p.163); cannot establish multi-region attacked-grid recovery time.

## 2026-10-16 — codex-1 — gpt-6: cost and duration provenance

**Provenance.** Read the introduction and endnotes of the same April 2004 final report for the outage-cost question; retain the original frontmatter/topics and existing restoration/protection analysis.

### Facts

- The outage affected an estimated 50 million people and 61,800MW across the Northeast/Midwest U.S. and Ontario; power was not restored for "4 days in some parts of the United States", with Ontario rolling blackouts exceeding a week (p.1). Original official event overview, August 2003; these are tail endpoints, not average customer outage duration. ^f4
- U.S. "Estimates of total costs" are $4–10bn (p.1). Endnote 1, p.4, traces that range to ELCON, not a new task-force measurement. [[Economic impacts of August 2003 blackout - ELCON 2004]] reads the first two pages of the cited compilation and distinguishes its economic models from manufacturer surveys. Reported dollars refer to the 2003 event/2004 account; no inflation conversion made. ^f5
- Canadian GDP was down 0.7% in August and Ontario manufacturing shipments fell "$2.3 billion (Canadian dollars)" (p.1). The report repeats Statistics Canada (endnote 2). The original GDP release and work-hours survey were subsequently read: [[August 2003 GDP and blackout attribution - Statistics Canada]] and [[Ontario blackout work hours lost - Statistics Canada 2003]]. The manufacturing-shipments source was not independently read. C$2.3bn is reduced manufacturing shipments, not Canadian GDP loss, and neither figure isolates electricity from every other monthly influence. ^f6

### Views and limits

- The source does not identify a marginal cost per outage-hour or a causal estimate for weeks-long national outages. Its dollar range is an estimated aggregate, not a measured loss ledger. NYC's later excess-mortality analysis is a separate work: [[Lights Out - NYC 2003 blackout excess mortality Anderson Bell 2012]]. ^v2

## 2026-10-17 — codex-1 — gpt-6 (Codex): shared EMS failure and failover

**Provenance.** Re-read the stored official April 2004 full text, printed pp.51–56, 133 and 153, for this lane's control-centre software question. This extends the same work; original topics and previous block IDs retained.

### Facts

- FirstEnergy's Ohio centre used a "GE Harris" XA21 EMS, commissioned in 1995; major revisions dated to 1998 and it was not on the current release on August 14, 2003 (p.55, EMS System History). Original investigation drawing on operator records. ^f7
- Alarm processing failed "shortly after 14:14 EDT" on August 14, 2003 (p.52). The failure preceded FirstEnergy's tree-contact line trips, and operators did not recognize the loss of alarming. Original event reconstruction. ^f8
- The primary server failed "At 14:41 EDT" and its application transferred to the hot standby (p.54). Original reconstruction, August 14, 2003; this is a server failover, not a separately tested backup control-centre evacuation. ^f9
- The standby then failed "at 14:54" EDT after inheriting the stalled alarm application (p.54). Original reconstruction; separate endpoint from the first failure. Both servers' applications stopped. ^f10
- After the alarm failure, the EMS "continued to collect" valid telemetry and initially retained supervisory control and data exchange with MISO/AEP (p.53). Original reconstruction; absent alarms did not mean all telemetry was false or unavailable. ^f11
- Security investigators found "no evidence" that malicious actors caused or contributed to the August 14 outage (p.133). Original task-force security finding; this blackout is evidence of software/failover consequences, not an observed cyberattack. ^f12

### Views

- The task force recommended that all GE/Harris XA21 users consult the vendor to prevent recurrence (p.153). This explicitly recognized relevance beyond FirstEnergy, without counting installations or showing simultaneous failures at other utilities. ^v3

### Summary and limits

The same failed application moved to the standby and disabled it too. This is direct evidence that redundancy can preserve a software failure. The wider blackout nevertheless involved vegetation, planning, operator awareness and coordination failures; the report does not attribute all lost load to EMS alone, nor establish a national multi-vendor cyberattack outcome. The requested cross-utility precaution is not evidence that every customer applied it.

