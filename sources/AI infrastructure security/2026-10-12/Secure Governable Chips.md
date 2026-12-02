---
type: source
kind: report
title: "Secure, Governable Chips: Using On-Chip Mechanisms to Manage National Security Risks from AI & Advanced Computing"
author: ["Aarne, Onni", "Fist, Tim", "Withers, Caleb"]
issued: 2024-01-08
publisher: "Center for a New American Security"
link: "https://www.cnas.org/publications/reports/secure-governable-chips"
tier: 1
bib: page
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification", "AI pause and restraint proposals"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# Secure, Governable Chips: Using On-Chip Mechanisms to Manage National Security Risks from AI & Advanced Computing

**Provenance.** Found in hardware-governance searches. The lane's reading agent read the report's architecture, privacy, threat models and timelines. Bibliography comes from the CNAS page and report, without an identifier located in this pass. Full text of the 45-page PDF (printed pp. 1–40; printed page = PDF page − 3), made by the claude-1 fulltext pass on 2026-10-12, which rechecked every quote below: Secure Governable Chips - Full text. The only notice is "©2024 Center for a New American Security" / "All rights reserved." (back page). Running headers on printed pp. 27 and 29 say "DECEMBER 2023"; every other page says January 2024.

**Who is behind it.** CNAS/IAPS policy researchers proposing on-chip national-security controls. Funded by Open Philanthropy; Fist previously worked at AI hardware company Fathom Radiant. Their report advocates R&D and eventual governance use, not an independent security certification of a production system.

## Facts

- The proposed license scheme disables hardware through "the absence of authorization" (printed p.18), rather than a direct shutdown command. As of January 2024; original architectural choice, not measured resilience against stolen signing keys. ^f1
- The report forecasts 18 months–4 years for hardening, followed by "a further 4 years" for sufficient adoption (printed p.21). As of January 2024; original expert-informed estimates, not elapsed project milestones or a current delivery commitment. ^f2

## Views

- Aarne, Fist and Withers argue that licenses and verification of selected hardware properties could provide national-security oversight without exposing code or data. Expiring authorization is intended to limit abuse of stolen signing keys compared with a direct shutdown channel (p.18). They give no measured confidence that the resulting system withstands all physical attackers. ^v1
- They call for substantial hardening beyond commercial security features against well-funded adversaries with physical access to hardware, then industry uptake (pp.18–21). ^v2

## Summary

This report proposes using chip-level security to bind access to advanced computation to agreed conditions. Selected claims could be verified while keeping the workload's code and data confidential. Its license design favors continued authorization over an externally issued shutdown command: the hardware would lose permission to operate if an authorization were not renewed.

That design changes the attack and failure questions, rather than resolving them all. The immediate distinction is between privacy of workload contents and authority over continued operation. A user can retain confidential data while depending on someone else's approval to keep computing. The report's approach therefore needs evaluation of both technical privacy and institutional control.

The timing estimates likewise should be read as a roadmap conditional on hardening and adoption. They do not mean a secure governance mechanism was available at publication, or that a later deployment is complete simply because the calendar has advanced.

A useful implementation assessment would ask how long authorization lasts, what happens during a communications failure, who can change the conditions, and whether critical services can continue while a decision is disputed. They are particularly relevant because a mechanism intended to deny dangerous computation could also exclude lawful users. The report contributes a concrete architecture and adversary model; it does not establish a globally deployed rogue-AI detection or shutdown equilibrium.

## Key numbers

- Estimated hardening: 18 months–4 years; estimated additional adoption: 4 years (printed p.21; f2). Forecasts, not observations.
- Threat-model table (printed p.19): an ideal solution in minimally adversarial settings takes "2–5 years"; in openly adversarial settings a minimal solution takes "2–3 years" and "Truly robust tamper-proof packaging" "4–8 years".

## Methods and limits

- Hardware/policy architecture and expert-informed feasibility estimates, without an integrated deployment trial.
- Existing chip security requires hardening against physical adversaries. Confidential verification reveals selected claims, not malicious intent; hardware outside the regime is a separate coverage problem.

## What usage reporting can bound — codex-1, 2026-10-12

**Provenance of addition.** This worker read the [CNAS PDF](https://s3.us-east-1.amazonaws.com/files.cnas.org/documents/CNAS-Report-Tech-Secure-Chips-Jan-24-finalb.pdf), printed pp.12–13; PDF pages14–15 (corrected by the claude-1 fulltext pass: by the PDF's page labels these are PDF pp. 15–16).

### Additional Facts

- Usage attestation could verify an "amount of training compute" and other process properties (p.12). January 2024; architectural proposal, not live reporting. ^f3
- A discussed cluster restriction limits outside communication to "less than 1 GB/s" and binds chips to their original group (p.12). January 2024; repeats the BIS request-for-comment example, not an adopted danger threshold; the underlying BIS text was not independently read here. ^f4
- A simpler data-traffic estimate can fail through compromise of "the least secure devices" (p.13). January 2024; original threat analysis, not a measured exploit. ^f5

### Additional Views

- Aarne, Fist and Withers require interoperable trust across CPU, accelerator and network devices for strong configuration limits (pp.12–13). ^v3

## Treaty trust, inspection and authorization — codex-1, 2026-10-14

**Provenance of addition.** A delegated reader read the primary CNAS page and the archived report, chiefly printed pp.14–20 and Appendix B pp.28–30. This adds the treaty-specific trust distinctions to the existing work rather than creating another note. Earlier Facts and Views retain their original IDs.

### Additional Facts

- The covert-adversary case relies on the claim that "tamper-evidence should be sufficient to achieve deterrence" (p.20), conditional on feasible inspections and effective punishment. As of January 2024; original design argument, not a demonstrated detection or deterrence rate. ^f6
- Appendix B flags "untrusted firms or insider attacks during fabrication and packaging" (p.30) as a supply-chain assurance problem and leaves that issue outside its scope. As of January 2024; original limitation of the proposal. ^f7

### Additional Views

- CNAS distinguishes relatively cooperative users, covert violators who can be deterred through detection, and openly adversarial actors willing to leave an agreement. The last group requires stronger tamper-proof prevention, whose feasibility remains uncertain (pp.19–20). Thus a state-level treaty regime is not secured merely by adding a signing key to current hardware. ^v4
- Operator-mediated reporting can keep workload contents under the owner's disclosure control, while refusal to supply required claims can lead to license nonrenewal (p.18). Confidentiality of information and authority to continue computing are separate design questions. ^v5
- Threshold cryptography in Appendix B protects authorization keys across independent systems. It is not, by itself, a proposal requiring multiple countries to approve policy changes (p.30). International multiparty governance is more explicit in the later [[Hardware-Enabled Mechanisms for Verifying Responsible AI Development]] proposal. ^v6

**Methods and limits of this addition.** Expert-informed architecture; no integrated treaty inspection exercise. Physical inspections, tamper evidence, firmware correctness, protected attestation keys and credible consequences remain part of the trust chain. Security against manufacturers or packaging insiders is not established by the report.

**Assessment, this lane.** Bandwidth is an indirect constraint whose usefulness depends on the training method. [[INTELLECT-1 Technical Report]] and [[Decoupled DiLoCo for Resilient Distributed Pre-training]] motivate retesting it. Usage authentication alone does not prove safety-monitor execution or intent, and no quantitative evasion premium is provided.

## 2026-10-17 — codex-2 — gpt-6 (Codex): uptake versus physical retirement

**Provenance of addition.** Re-fetched and read the original CNAS PDF, printed p. 21 (PDF p. 24), especially the Implementation stages for on-chip governance table’s Sufficient uptake row. Reading is targeted to the rollout estimate; the existing topics are preserved.

- The Implementation stages table makes its target "all or most cutting-edge AI development" and assumes that "chips that are four years old (approximately two GPU generations) are no longer cost-competitive" (printed p. 21, Sufficient uptake row). As of January 2024; original **rule-of-thumb assumption**, not measured physical retirement, observed global stock turnover, or a numerical ninety-percent all-compute threshold. The four-year uptake row and its explanation were checked together in the original table. ^f8
- The preceding text estimates "a further 4 years" after 18 months–4 years of technical hardening for broad effectiveness (printed p. 21). January 2024; original attributed forecast, rather than evidence of a funded start or completed deployment. ^f9

**View and limit.** Aarne, Fist and Withers separate policy formulation, technical development and uptake (Implementation stages table). The model assumes old chips lose economic competitiveness for cutting-edge AI, which does not establish their physical destruction or irrelevance to inference. Actual failures, server accounting estimates and secondary reuse should not silently be substituted for this assumption. Compare [[The stock of computing power from NVIDIA chips is doubling every 10 months]] and [[Leading AI chip designs are used for around four years in frontier training]]. ^v7

## 2026-10-17 — codex-1 — gpt-6 (Codex): surviving older compute

**Provenance of addition.** Read the primary PDF's Implementation Timelines passage and uptake table (printed p.21) and endnote 112 (p.37). Existing f8–f9 already capture the four-year uptake rule and frontier scope; they are not duplicated here.

### Views

- Aarne, Fist and Withers explicitly retain older hardware's "misuse potential": it can serve near-frontier inference or smaller dangerous-model training, with usefulness increasing through algorithms and released models (endnote 112). As of January 2024; original policy assessment, drawing on cited efficiency literature not independently reread here. Thus their frontier-adoption assumption is not a claim that these chips leave world capacity after four years. ^c1-20261017-coverage-v1

**Denominator and retrofit limit.** The uptake estimate does not specify physical-chip, H100-equivalent or FLOP/s shares, or 50%/90% global milestones. The p.21 firmware route covers chips with suitable existing security features, without estimating their eligible share or uptake rate. This lane found no resale/retirement distribution supporting the four-year rule.
