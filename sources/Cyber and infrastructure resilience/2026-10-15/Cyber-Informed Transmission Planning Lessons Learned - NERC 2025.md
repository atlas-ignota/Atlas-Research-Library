---
type: source
kind: report
title: "Cyber-Informed Transmission Planning: Lessons Learned"
author: ["North American Electric Reliability Corporation","ERO Enterprise"]
issued: 2025
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/our-work/reports/special-reports/cyber-informed-transmission-planning-lessons-learned-122026.pdf"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Critical grid asset selection and restoration targets"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Cyber-Informed Transmission Planning: Lessons Learned

**Provenance.** Official final PDF cover says December 2025; NERC's current reports index gives April 20, 2026 modified/public listing date. Filename ends 122026, which is not used as an issue date. Read executive summary, all seven pilot summaries, conclusions/recommendations and selected submitted methods, including SCE/CAISO and AES. The complete appendices were not all independently read.

**Who is behind it.** NERC and Regional Entities with voluntary utility/industry pilot participants. Primary synthesis and reproduced submissions; cybersecurity feasibility often comes from the participating operator's own security team, without an independent red-team test.

## Facts

- “Seven entities” completed pilot submissions (p.1); some were framework reviews or paper exercises rather than numerical planning studies (pp.iv,5). Original pilot record, studies conducted in 2024. ^f1
- The VELCO-area scenario assumed endpoint access and malicious reversal of DER settings, with normal transmission protection intact. Its most severe contingency tripped “195 MW”, or “87.2%” of modeled DER (pp.3–4). Original simulated outcome, not a measured takeover or outage. ^f2
- VELCO found “No instances of cascading, uncontrolled separation, or instability” in tested cases (p.4). Frequency behavior raised a possible UFLS issue, qualified by simulation artifacts during faults. Original result, not proof that all DER attack scenarios are safe. ^f3
- SCE/CAISO stopped after scenario assessment because SCE stated “Remote routable connectivity does not exist” in its BES transmission substations (pp.6–7,34). Original operator architecture/feasibility judgment, not a successful adversarial isolation test. ^f4

## Views

- NERC considers CITP useful for diagnosing stress and improving cross-functional planning. Although no pilot triggered a required TPL corrective-action plan, NSP found thermal/voltage violations in beyond-required stress cases; that must not be summarized as all studies showing no violations (pp.v,3,8–9). ^v1
- Multiple participants favored stronger low-impact CIP controls as potentially more effective or economical than adding complex planning workloads (p.9). This is a participant judgment without a comparative cost-effectiveness trial. ^v2
- NERC recommends better DER/provider data, scenario validation, segmentation, monitoring/MFA and integrating cyber response with restoration; these are recommendations rather than new mandates (pp.11–12). ^v3

## Summary

The pilots materially qualify blanket claims that coordinated low-impact or distributed attacks necessarily collapse a large grid. Results depend on credible access, topology, operating conditions and what the model can represent.

VELCO provides a useful quantitative counterweight: almost nine tenths of local modeled DER tripped, yet the tested system did not cascade or violate ISO-NE/VELCO planning criteria. The study assumed all relevant DER endpoints had already been compromised, so it measures consequence under an access assumption rather than attack feasibility. Its possible frequency/protection concern also depends partly on a known modeling artifact.

Duke Energy Florida studied common-OEM generator outages and distribution-control-center consequences without significant resulting issues in the selected scenarios. An anonymous participant's common-relay firmware-compromise scenario also remained stable. AES's selected study was coordinated physical transformer loss potentially informed by cyber access, not a pure remote compromise of lows. SCE/CAISO did not run power-flow/dynamic analysis after rejecting the selected remote-propagation scenario on architectural grounds.

NSP's beyond-standard stress cases did produce extensive voltage/thermal violations and some dynamic concerns. The overall absence of required corrective-action plans therefore does not mean absence of any adverse modeled behavior.

The programme establishes feasibility of a planning workflow and exposes missing DER data, model limitations and cross-team coordination costs. It neither bounds worst-case national consequences nor verifies the security controls participants used to dismiss particular scenarios.

## Key numbers

- Seven heterogeneous submissions, not seven equivalent full simulations (pp.iv,1).
- VELCO 195 MW = 87.2% of its modeled DER tripped in the worst tested contingency (p.4).
- No required TPL corrective-action plan across these pilots (pp.v,8); NSP stress violations remain explicit.

## Methods and limits

Voluntary 2024 pilots with different model horizons, tools and threat assumptions; framework synthesis issued December 2025 and publicly listed April 2026. Common-vendor/DER data were incomplete, and some scenarios were dropped. Does not supply a current national MW share by CIP category or a calibrated coordinated-attack loss distribution.
