---
type: source
kind: paper
title: "Battering RAM: Low-Cost Interposer Attacks on Confidential Computing via Dynamic Memory Aliasing"
author: ["De Meulemeester, Jesse", "Oswald, David", "Verbauwhede, Ingrid", "Van Bulck, Jo"]
issued: 2026-05-18
publisher: "2026 IEEE Symposium on Security and Privacy (SP)"
link: "http://dx.doi.org/10.1109/SP63933.2026.00052"
doi: "10.1109/sp63933.2026.00052"
accessed: 2026-10-14
license: "https://doi.org/10.15223/policy-029"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving","Remote attestation of AI inference"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Battering RAM: Low-Cost Interposer Attacks on Confidential Computing via Dynamic Memory Aliasing

**Provenance.** Peer-reviewed original attack paper. Read the [author PDF](https://batteringram.eu/batteringram.pdf), introduction/scope, Table 2, §§4.1,5.4,6 and 8–9, and the appended programme-committee meta-review; other circuit-design details were skimmed. [Project page](https://batteringram.eu/) is the same work. DOI bibliography verified with the supplied helper; its open route is also [Durham's submitted-version record](https://durham-repository.worktribe.com/output/4699312).

**Who is behind it.** KU Leuven and Birmingham/Durham hardware-security researchers. Funding includes KU Leuven, FWO, the Flemish cybersecurity programme, ERC BELFORT and EPSRC. The authors evaluate their own attack; the paper includes external peer-review concerns. Vendors' intended physical-attacker exclusions differ from the paper's adversarial-custodian scenario.

## Facts

- The DDR4 device introduces aliases after startup, bypassing boot-time checks; the authors reproduce "their full attestation breach" on patched SEV-SNP (§6.2, p.12). As of the experiments published in May 2026; original result, not a known cloud incident. ^f1
- Scalable SGX provisioning-key extraction was checked against genuine signatures; the extracted key permits forged enclave certificates (§5.4, p.11). The paper says execution "completes within seconds" after setup. May 2026 publication; original experiment; this timing excludes physical installation and preparation. ^f2
- The implementation "does not apply to Intel TDX" because it uses DDR4 (§1, p.2). Table 2 tests EPYC 7313P, Xeon 6330 and Core i5-6500 systems. May 2026; original scope, subsequently extended by a different work, [[DDRop - Native-speed DDR5 writes defeated confidential VMs]]. ^f3
- The appended peer review says both vendors regard the relevant physical attacks as "out of the scope" (Appendix A.4, p.17). May 2026; programme committee's characterization, also acknowledged by the authors. ^f4

## Views

- De Meulemeester and colleagues argue deterministic memory encryption without freshness creates a practical physical-adversary gap, and recommend stronger memory protection or protection of the physical path (§8.2). Confidence is backed by demonstrations on selected machines, without an ecosystem-wide success estimate. ^v1

## Summary

This is a concrete failure mode for an AI agreement that relies on ordinary confidential-computing attestation while allowing a hostile custodian physical and privileged software control. A valid-looking report can certify the wrong VM, or an extracted platform credential can undermine later reports. Checking a signature does not establish that the measurement represented the actual execution state.

The attack also distinguishes startup inspection from continuous assurance. A component can behave normally during a boot-time check and change the memory path later. An inspection protocol must therefore justify its custody assumptions after initial acceptance, rather than treating successful boot as permanent evidence.

The scope is specific. This paper targets DDR4 systems and does not demonstrate its attack against TDX, DDR5 or GPU high-bandwidth memory. Its small component budget omits engineering, access and operational preparation. Nor does the study show an actual treaty bypass, hidden training run or theft of frontier weights.

If that proposal assumes a trustworthy facility operator, the experiment identifies a condition it excludes. If it promises assurance against a state controlling the facility, the demonstrated privileges are directly relevant. Separate tamper-resistant enclosures and independently protected observations require their own assessments. DDRop supplies the later DDR5 comparison and should not be conflated with this work.

## Key numbers

- Under $50 in interposer components (§1; Table 1), not the full attack budget.
- Three evaluation systems (Table 2; f3).
- Seconds for prepared end-to-end exploit execution (§§5.4,6.2; f2), not a datacentre-entry-to-compromise time.

## Methods and limits

Controlled physical installation plus privileged host/memory-allocation control. The appended review emphasizes older DDR4 generations. No production detection, attack-frequency or recovery measurement. Author PDF is an open submitted version; no full-text reproduction licence was established here. GPU integrated memory is a distinct physical boundary (§8.2).
