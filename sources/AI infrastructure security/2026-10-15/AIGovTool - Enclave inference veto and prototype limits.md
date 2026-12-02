---
type: source
kind: report
title: "AIGovTool with FLI: Secure monitoring of AI models deployed on-premise"
author: ["Mithril Security"]
issued: 2023
publisher: "Mithril Security"
link: "https://github.com/mithril-security/aigovtool/blob/e113cd03900c9778e8ffb383a450138ebfaf62f9/AIGovTool%20documentation.pdf"
accessed: 2026-10-15
license: "Apache-2.0 repository license; no separate notice in documentation PDF"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
edition: "14-page documentation PDF; associated source inspected at commit e113cd03900c9778e8ffb383a450138ebfaf62f9"
---

# AIGovTool with FLI: Secure monitoring of AI models deployed on-premise

## Provenance
Read the complete project documentation PDF, including proposed training extensions, and statically inspected the associated source code. Found through a search for an enclave-enforced AI off switch. The cover date is printed 03.10.2023; only the unambiguous year is used above. The [November 30, 2023 project announcement](https://blog.mithrilsecurity.io/technical-collaboration-with-the-future-of-life-institute/) and [repository README](https://github.com/mithril-security/aigovtool/tree/e113cd03900c9778e8ffb383a450138ebfaf62f9) describe the same proof of concept. The blog's former blindai_drm_fli repository URL now redirects to aigovtool.

AIGovTool - Enclave inference veto and prototype limits - Full text preserves the documentation. Code findings below are static observations, not a reproduced run or security audit.

## Who is behind it
Mithril is a confidential-computing vendor developing the system in collaboration with the Future of Life Institute, an AI-risk advocacy organization. The announcement is by Laura Yie and Daniel Huynh. The developers describe and demonstrate their own system; no independent audit of the added DRM logic is supplied. The document cites an audit of the underlying BlindAI, which does not itself establish the correctness of AIGovTool's additions.

## Facts
- The implemented inference design uses an "Intel Xeon 3rd Gen processor" (p.5). The announcement identifies the demonstrated workload as COVIDNet; the README selects an Azure SGX2 VM with 64 GB memory and eight vCPUs. As of the 2023 materials read on 2026-10-15; original developer account. ^f1
- The custodian can stop accepting requests; the documented claimed result is "Any further queries to the enclave will fail" (p.7, Manual stop switch). This is a claimed future-query endpoint, without a measured cessation time or statement that in-flight inference is erased. As of 2023; original design/demo description. ^f2
- Attestation verifies expected code and enclave settings, but "does not audit the application code itself" (p.8). Training control is described only as a potential next step, using an epoch budget and a cutoff on lost custodian contact (p.14). As of 2023; original scope and proposal. ^f3
- In the inspected code, POST /run obtains the remaining budget before dispatch. Its zero-budget branch calls request_consumption, then executes "EXCHANGER.run_model(request)" without checking that the request received fresh approval ([src/main.rs](https://github.com/mithril-security/aigovtool/blob/e113cd03900c9778e8ffb383a450138ebfaf62f9/src/main.rs), lines 462–482). The request helper sends a request rather than waiting for human approval; the Flask route records it. As of the November 30, 2023 commit, inspected 2026-10-15; original code, static finding. ^f4
- A lost budget-query connection yields "Connection Lost." and the run route tries to parse that string as an unsigned integer with unwrap (same file, lines 209–225 and 465–468). Static inference: this can panic before new inference dispatch; the files inspected do not demonstrate graceful shutdown or a bound on all ongoing work. As of that commit; original code. ^f5

## Views
- Mithril argues enclave isolation plus external consumption authorization can let a custodian lease weights onto an untrusted borrower's infrastructure (pp.3–5,13). Its example explicitly imagines a country outside US alignment as borrower; this is a motivating scenario, not a state-adversary test. ^v1
- Library inference: the prototype is concrete evidence that continuing remote authorization can be placed inside a protected inference path. The quota branch and error handling prevent treating its general control claims as verified. Extending one custodian to independent national veto holders, preserving checkpoints throughout training, and resisting physical extraction remain separate work. ^v2

## Summary
The project places model serving inside Intel SGX and connects it to an external custodian. Attested TLS binds model upload to the approved enclave. A custodian-side budget service monitors queries and is intended to deny continued use when authorization or connectivity is withdrawn. This is closer to the international-project problem than encrypting a file once at startup.

The published code narrows the assurance. It queries the budget before running, but its zero-budget branch requests more budget and still dispatches inference without testing renewed permission. A lost connection produces a nonnumeric status that the caller parses with unwrap. These static observations support neither a clean quota veto nor a measured emergency stop. The demonstrated COVIDNet workload and proposed training extension provide no project-scale training, multiparty, physical-seizure or ongoing-generation test.

## Key numbers
- One SGX-based proof of concept; README VM selection is 64 GB/eight vCPUs.
- No shutdown-latency, parallel-request, residual-query or physical-attack measurement is reported in the inspected materials.
- Proposed training example grants ten epochs before renewed authorization (p.14); this is an illustrative future design, not a training result.

## Methods and limits
Read all 14 PDF pages and the relevant README, src/main.rs, src/client_communication.rs, src/model.rs and drm-blindai/drm.py. No code executed. The static branch finding is limited to the pinned commit; it is not a claim about a deployed commercial successor. No malicious-host, rollback, freeze/resume, custodian-replay or physical-extraction experiment was found in these materials. SGX trust and correct enclave code remain assumptions.
