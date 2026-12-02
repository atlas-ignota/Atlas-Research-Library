---
type: source
kind: paper
title: "TEE.Fail: Breaking Trusted Execution Environments via DDR5 Memory Bus Interposition"
author: ["Chuang, Jalen", "Seto, Alex", "Berrios, Nicolas", "Van Schaik, Stephan", "Garman, Christina", "Genkin, Daniel"]
issued: 2026-05-18
publisher: "2026 IEEE Symposium on Security and Privacy (SP)"
link: "http://dx.doi.org/10.1109/SP63933.2026.00101"
doi: "10.1109/sp63933.2026.00101"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights","Hardware attacks on model custody and confidential computing","Remote attestation of AI inference","Security assessments of confidential AI serving"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "https://doi.org/10.15223/policy-029"
csl-type: proceedings-article
bib-checked: 2026-10-13
---

# TEE.fail: Breaking Trusted Execution Environments via DDR5 Memory Bus Interposition

**Provenance.** Project and author PDF read with delegated §§1.2,8.3 checks. Disclosed October 28, 2025; conference 2026. DOI identified from venue redirect; bib unavailable. [PDF](https://tee.fail/files/paper.pdf).

**Who is behind it.** Georgia Tech/Purdue and independent researchers. AFOSR/Sloan support and Qualcomm/Zama gifts disclosed; coordinated vendor disclosure; no production victim.

## Facts

- Attacks used "our own computers" (§1.2, PDF p.3). As of October 2025/2026 paper; original controlled tests, local or official testnets. ^f1
- The attacked service was "a privacy-preserving LLM frontend that attests to running inside TDX" (§8.3, PDF p.12). Original test used RTX 3060 inference outside TDX with relayed H100 attestation. ^f2

- Researchers recovered the "Provisioning Certification Key (PCK)" from the Intel PCE (Introduction and §6.3, PDF pp.2,10), enabling forged attestation. Original 2025–2026 experiment; project build FAQ prices equipment under $1,000, excluding operation costs. ^f3

## Views

- Authors argue deterministic encrypted-memory observations and attestation-key compromise undermine assurances. They report no known exploitation in the wild; physical access remains a prerequisite. ^v1

## Summary

The paper demonstrates a chain from server memory-bus observation to extracted secrets and misleading workload attestation. Its AI example challenges an application's CPU/GPU verification rather than directly breaking H100 memory encryption. The important outcome is successful verification of a workload operating outside the claimed protection.

**Library inference.** This bears on proposed confidential-inference controls because the verifier relies on a composition of hardware and software claims. A genuine GPU quote alone does not establish that the claimed host, session and computation are bound to it. A protected-device primitive and an end-to-end service guarantee need separate tests.

The cost of laboratory equipment is also separate from acquiring installation access to protected infrastructure. Even a low-cost secret-extraction demonstration does not prove an opportunist can enter a hyperscaler's datacenter, select the right server and operate undetected. Conversely, an insider or supplier with that access changes the relevant assumption. The result should strengthen the conditional attack case without pretending to measure the unconditional success probability of RAND's physical-access vector. A useful follow-up would test the complete proposed weight-serving arrangement under authorized malicious-host and custodian scenarios, including location, attestation provenance and replica identity.

## Key numbers

- Project equipment claim: under $1,000 (project FAQ, build question). RTX 3060/H100 substitution appears in §8.3; ^f2.

## Methods and limits

Physical interposition plus attacker host control; own machines/testnets. No frontier checkpoint theft, production-cloud breach, or FIPS Level 4 enclosure test.

## Relay composition check — 2026-10-15 — codex-1 — gpt-6 (Codex)

### Provenance
Read source's own §8.1–8.3 text (PDF pp.11–12) in the retained full text, including footnote2. Existing topics retained.

### Facts
- Researchers "forward the GPU attestation call to an external H100-equipped server" (§8.3, p.12). They use a local RTX 3060 outside the claimed TEE plus forged Intel TDX evidence; the remote H100 honestly produces the NVIDIA evidence. Original controlled experiment in the retained 2026 paper. ^f-c1-20261015-oob-1

### Views
Library inference: this is an end-to-end attestation-composition failure after CPU attestation-key compromise, not recovery of NVIDIA's H100 root key or a direct H100 memory-encryption break. A real GPU signature and fresh challenge do not by themselves bind the served computation to that device/session. ^v-c1-20261015-oob-1
