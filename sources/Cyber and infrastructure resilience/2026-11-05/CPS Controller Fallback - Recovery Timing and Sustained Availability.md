---
type: "source"
kind: "paper"
title: "Integrated moving target defense and control reconfiguration for securing Cyber-Physical systems"
author: ["Potteiger, Bradley","Zhang, Zhenkai","Koutsoukos, Xenofon"]
issued: "2020-03"
publisher: "Microprocessors and Microsystems"
doi: "10.1016/j.micpro.2019.102954"
link: "http://dx.doi.org/10.1016/j.micpro.2019.102954"
accessed: "2026-11-05"
bib: "verified"
retracted: false
license: "https://www.elsevier.com/tdm/userlicense/1.0/"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "dot escher; codex-1 importer"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# Integrated moving target defense and control reconfiguration for securing Cyber-Physical systems

**Provenance.** Imported from dot escher 2026-11-04/CPS Controller Fallback - Recovery Timing and Sustained Availability.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://cs.vuse.vanderbilt.edu/koutsoxd/www/Publications/1-s2.0-S0141933119302364-main.pdf). Identifier metadata verified with the prescribed bib helper (10.1016/j.micpro.2019.102954). Read PDF separately states available online December 17, 2019; the journal record is March 2020.

**Who is behind it.** Bradley Potteiger and Xenofon Koutsoukos are at Vanderbilt; Zhenkai Zhang is at Texas Tech. Their research evaluates a proposed moving-target and fallback-control design in hardware-in-loop vehicle experiments, not an operator deployment.

## Facts

- Measured actuation-to-backup-actuation recovery averaged "approximately 1.158 ms", observed maximum "1.230 ms" (§5.5, printed p.8). Original HIL experiments. Recovery iteration count not stated here;1000 iterations explicitly belongs to controller overhead measurement (§5.4). Read against the 2020-03 edition on 2026-11-05. ^f1
- §4.3 defines recovery from attack occurrence to backup actuation; §5.5 measures last actuation to backup actuation instead. Worst-case reasoning says "miss at most one deadline" (§5.5, p.9), with a50-ms controller period (§5.4). Definitions differ and observations do not prove absolute worst-case bound. Read against the 2020-03 edition on 2026-11-05. ^f2

## Views

The authors warn that rapidly repeated compromises can force a constant recovery state and denial of service (§6); non-control-data attacks remain outside the demonstrated scope. ^v1

## Summary

The paper combines moving-target defense with controller reconfiguration so a trusted backup can maintain control after compromise. Its experimental timing is fast, but the meaning of recovery differs between the architecture discussion and the measurement section: one starts at attack occurrence and the other at the last actuation. A controller deadline is another time scale, distinct from the measured switching interval. The reported overhead trial count does not establish the number of recovery trials. The authors also acknowledge that repeated rapid compromise can keep the system continuously recovering and ultimately deny service. Trusted fallback components, management software, sensors and actuators remain assumptions of the model. The work is useful evidence about switching performance and the limits of that performance under repeated attack. It does not demonstrate physical rollback, removal of an attacker, fleet-wide availability or a worst-case end-to-end incident recovery guarantee. The original article’s all-rights-reserved notice prevents a library full-text copy under the standing rule.

Trusted fallback components, sensors/actuators, operating system and manager bound the model; non-control-data attacks are excluded. Library inference: measured fallback availability is neither physical rollback nor eradication. Two scenarios with three conditions each do not establish fleetwide safety or an end-to-end incident-recovery guarantee.

## Key numbers

- Average 1.158 ms, observed maximum 1.230 ms recovery under the experimental definition (§5.5); 50-ms controller period (§5.4).

## Methods and limits

Read abstract, §4.3, experimental setup/context, §§5.4–5.6 and §6 limitations; plots not independently reproduced. Hardware-in-loop vehicle study. Printed folios visible around read passages; no isolated-table inference.

## Full-text handling

Full-text unavailable: plain "All rights reserved" and no reuse licence: the read article states "© 2019 Elsevier B.V. All rights reserved."
