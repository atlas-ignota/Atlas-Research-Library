---
type: source
kind: report
title: "Beyond Full Implementation: Next Steps in Positive Train Control"
author: ["National Transportation Safety Board"]
issued: 2023-09-28
publisher: "National Transportation Safety Board"
link: "https://www.ntsb.gov/safety/safety-studies/Documents/RIR2312.pdf"
report-number: "NTSB/RIR-23-12; PB2023-100111"
accessed: 2026-10-19
tier: 1
areas: ["AI security and control"]
topics: ["Positive train control implementation and operating reliability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Beyond Full Implementation: Next Steps in Positive Train Control

**Provenance.** NTSB's first cross-case PTC review after statutory full implementation. Read summary, system limitations, restricted-speed cases, switching-mode section pp. 19-21 and findings/recommendations pp. 26-28. The searchable official safety-studies PDF supplies the text; another official URL returned an image-only copy.

**Who is behind it.** Independent federal accident investigator drawing on seven prior investigations, interviews and public sources. It advocates additional protection based on identified cases. The case set is not a representative sampling frame for national failure rates.

## Facts

- The review states: "Currently deployed PTC systems enforce signals, and their efficacy depends on signals being set correctly" (p. 6, section 2.3.1). As of September 2023; system-description assessment explaining a scope limitation. ^f1
- A later I-ETMS switching-mode safeguard prompts after five miles; if the engineer does not respond within 30 seconds, "the PTC applies the brakes and brings the train to a stop" (p. 19). This is the 2023-described software behavior, not proof of current 2026 configuration or arbitrary override authority. ^f2
- The review describes the August 12, 2019 Carey collision after a crew left switching mode engaged, suppressing signal enforcement (pp. 19-20). It repeats [NTSB/RAR-20/03](https://www.ntsb.gov/investigations/AccidentReports/Reports/RAR2003.pdf), not a new accident investigation; the original report was not separately read this run. ^f3

## Views

- NTSB concludes the later five-mile safeguard "would not have prevented the Carey collision," which occurred about three miles after switching ended (p. 21). Human restoration of active protection remains necessary before the threshold. ^v1
- Recommendation R-23-10 asks FRA to require engineering controls that "automatically return positive train control to the active mode following switching operations" (p. 27). Recommendation status as implemented is not established by this report. ^v2
- NTSB identifies restricted-speed collision protection, terminal end-of-track protection, switching-mode restoration and active-track work-zone protection as four improvement areas (Executive Summary pp. 1-2; conclusions pp. 26-28). ^v3

## Summary

The report evaluates what remains outside or weakly protected by PTC after the 2020 implementation milestone. It revisits seven selected accidents in light of current technology and rules. The central distinction is between statutory implementation and protection against every plausible train movement hazard.

Existing systems depend heavily on signal state and train-location information. Within an occupied signaling block, enforcing a restricted-speed ceiling does not necessarily detect the rear of another train or prevent a collision at a lower speed. The Kingman case involved operative compliant I-ETMS; a separate Red Oak counterfactual indicates later I-ETMS likely would not have prevented that earlier collision either (pp. 11-12). These accounts repeat earlier investigations rather than supplying new measured failure rates.

Switching mode presents a different problem: some signal enforcement is intentionally suppressed to permit switching movements, and restoration depends on an engineer's action. A later prompt after five miles, with braking after nonresponse, still left the shorter Carey accident sequence unprotected. NTSB therefore recommends automatic return to active protection.

The report also examines terminal exceptions and work-zone communications. Its recommendations seek stronger engineered information and restoration mechanisms. Restricted speed is an operating rule; switching/restricted mode is a system state. They must not be conflated. The source is a post-implementation map of limitations and proposed remedies, not a current rollout census or quantified national PTC effectiveness study.

## Key numbers

- Seven prior accidents re-evaluated; four improvement areas (Executive Summary).
- Switching safeguard: five-mile prompt, 30-second response period; Carey collision about three miles after switching ended (pp. 19-21).

## Methods and limits

Regulatory/technical review, interviews and selected accident re-analysis. Dated September 2023. No denominator supports turning seven cases into a failure or false-stop rate.
