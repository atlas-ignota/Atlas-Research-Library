---
type: source
kind: paper
title: "Silicon Heist: (Ransom) Attacks for Cloud FPGAs via Privilege Escalation"
author: ["Klix, Simon", "Hahn, Felix", "Ender, Maik", "Albartus, Nils", "Paar, Christof", "Tessier, Russell"]
issued: 2026-08
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/usenixsecurity26/presentation/klix"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Silicon Heist: (Ransom) Attacks for Cloud FPGAs via Privilege Escalation

**Provenance.** Read USENIX Security 2026 final PDF §§3–6 and Ethical Considerations, found through current FPGA/debug searches. Publisher title omits “AMD”, which appears in the PDF title. Metadata comes from publisher BibTeX; pp.5633–5649, August 12–14. The Zenodo artifact DOI is not a paper DOI.

**Who is behind it.** MPI-SP and University of Massachusetts researchers; overlapping authors with Starbleed/JustSTART. Primary experiments and coordinated disclosure, not an independent test of inference-only hardware.

## Facts

- Cloud-user configuration circuitry enabled internal JTAG and security-register reads; the "AES key" remained unreadable (§5.2, p.5642). As of disclosed F1/F2 experiments; original result. ^f1
- Cloud experiments were limited to "non-destructive read operations" (Ethical Considerations). As of the study; authors explicitly did not irreversibly program Amazon eFuses. Persistent programming was tested locally. ^f2
- AWS mitigation "blocked the usage of the ICAPE3 primitive" (§6.2, p.5644). As of publication; authors' report of coordinated remediation, not independently retested here. ^f3

## Views

- Klix and colleagues argue low-level configuration and debugging features must be security-critical elements of cloud threat models (§6). Their rationale is escalation from customer fabric into provider security controls; no numeric confidence. ^v1

## Summary

The entry point is customer access to an insufficiently restricted reconfiguration primitive. ICAP permits insertion of otherwise prohibited circuitry; an internal JTAG primitive then exposes security registers. Local experiments show persistent malicious security-setting changes, while cloud experiments establish non-destructive access.

## Key numbers

- Both AWS F1 and F2 were tested (§5); a 15-LUT ring oscillator bypassed the ordinary design-check path (§5.1).

## Methods and limits

Local VCU118 prototyping and cloud case studies. Authors report mitigations before publication. This does not extract AES keys, defeat existing correctly provisioned cryptographic enforcement, or show that an immutable token-only circuit can instantiate ICAP. No training-capacity measurement.

**Library inference.** External debug-pin removal is insufficient if internal fabric, maintenance or reconfiguration paths still reach equivalent privileges.
