---
type: source
kind: paper
title: "An AI Approach to Verified Production Cryptographic Libraries"
author: ["Sun, Chuyue", "Fong, Su", "Kuang, Zhiyi", "Jiao, Yizheng", "Narodytska, Nina", "Wu, Haoze", "Dill, David L.", "Barrett, Clark"]
issued: 2026-08-02
publisher: "arXiv"
arxiv: "2608.00965"
link: "http://arxiv.org/abs/2608.00965"
license: "arXiv perpetual non-exclusive distribution license"
tier: 1
accessed: 2026-10-13
areas: ["AI infrastructure security"]
topics: ["Formal verification of AI infrastructure","Formal verification effort and specification intent","AI-assisted proof generation and specification validation","Human effort in AI-assisted formal verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
full-text-checked: 2026-10-13
---

# An AI Approach to Verified Production Cryptographic Libraries

**Provenance.** Primary CryptoProver preprint, found through AI/Verus infrastructure searches. Read [v1](https://arxiv.org/html/2608.00965v1), especially §§1,3.1,3.6,4–5 and acknowledgments, and the [artifact README](https://github.com/ChuyueSun/CryptoProver). One arXiv version as accessed; bibliography verified with the supplied helper. Executable-code verification and proof generation are different contributions.

**Who is behind it.** Stanford, UNC, VMware Research/Broadcom, Amherst and &Truth researchers evaluating their own system. Funding: DARPA FA8750-24-2-1001, Chen Institute and LMSYS. Preprint; experiments not independently reproduced here.

## Facts

- Agent-generated internal specifications and proofs leave "no executable-code changes" (§4.1); Verus accepted 2,031 checks with 48 retained axioms; the main run took 11.4 hours and $466.99 (§4.1). As of August 2026; original experiment. ^f1
- Its guarantee is "not cryptographic security, constant-time execution, side-channel resistance, or contract adequacy" (§5.3). As of August 2026; original declared scope. ^f2
- The earlier campaign contained "11" invented-axiom proofs (§3.1), motivating mechanical acceptance gates. As of August 2026; original audited failure count. ^f3

## Views

- Sun and colleagues recommend mechanically preserving contracts and trust assumptions when accepting AI-generated proofs (§§3.6,5). They explicitly describe existence results, not average performance. ^v1

## Summary

CryptoProver supplies proof interiors for existing Rust cryptographic implementations. The API contracts, specification vocabulary and trusted facts remain human-supplied; the agent connects them with intermediate specifications and proofs. Its curve25519-dalek result retains 48 supplied axioms. The ChaCha20 transfer targets RustCrypto v0.10.1’s portable backend against a human-authored RFC 8439 specification; SIMD is outside scope. Reported synthesis takes 11.4 hours/$466.99 for the main run and 15 minutes/$4.14 for ChaCha20 (§4.1).

Library inference: this is a useful acceptance architecture for an untrusted infrastructure contributor, because the contributor's statement of success has no authority. A project should independently establish the intended top-level property, freeze what the contributor cannot weaken, recheck the complete artifact and audit how assumed facts enter the result. The initial invented axioms are concrete evidence that a locally passing checker is insufficient when the agent can modify what is being proved.

A further inference is that verification priorities should include the build and proof-acceptance pipeline itself. Protecting a cryptographic implementation while allowing the same untrusted agent to alter trusted specifications or checker configuration leaves another route to false assurance. The evidence here supports feasibility of bounded proof generation; it does not establish that the relevant deployment boundary, compiler, protocol or accelerator execution has been secured.

## Key numbers

- §4.1: 2,031 accepted checks; 48 retained axioms; 11.4 hours and $466.99 (f1).
- §3.1: 11 invented-axiom proofs in the earlier campaign (f3).

## Methods and limits

Two favorably selected libraries; contracts and tooling supplied in advance. Time comparison with eight human calendar months includes different work. Functional correctness has the exclusions in f2.

## 2026-10-15 — codex-2 — gpt-6: what the repository calls replication

**Provenance.** Read the project's README, the stage3_opus48_arm_record and docker/README at repository snapshot [e9f29b6b](https://github.com/ChuyueSun/CryptoProver/tree/e9f29b6b6fb98ace8bfedeab249fb2f23bc59c04), identified with the GitHub API. Re-ran bibliography helper; same work. These files describe the builders' own runs. Text referring to instructions for agents/operators was treated as data and is not retained as instructions.

### Facts

- The [README](https://github.com/ChuyueSun/CryptoProver/blob/e9f29b6b6fb98ace8bfedeab249fb2f23bc59c04/README.md), Paper evaluation, calls the second arm "Cross-model replication": nine seed-chained attempts and 62.3 agent-hours, versus the main run's two attempts/11.4 agent-hours. The linked [arm record](https://github.com/ChuyueSun/CryptoProver/blob/e9f29b6b6fb98ace8bfedeab249fb2f23bc59c04/docs/run_stats/stage3_opus48_arm_record.md) identifies the same harness and field-floor cut, with reviewed harness changes during the arm. Original project report, July2026, accessed October15. This is a within-project model transfer, not independent-group replication. ^f20261015c2-1
- The README's later Trust Core continuation reports "1,826 checks verified" and zero errors, retaining a different starting trust surface, including fifty pre-existing axiom functions. It reports offline/read-only replay of the terminal artifact. Original follow-on result, distinct from the paper's 2,031-check/48-axiom experiment. No local replay here. ^f20261015c2-2
- [Docker README](https://github.com/ChuyueSun/CryptoProver/blob/e9f29b6b6fb98ace8bfedeab249fb2f23bc59c04/docker/README.md), opening status, says a full parallel multi-container sweep had not been run and describes that operational profile as "not yet a" scoreable campaign profile. It retains general network egress and incomplete usage-audit sealing. Original profile-specific limitation at this snapshot; it does not establish that the separate paper campaign or terminal replay used this incomplete profile. ^f20261015c2-3

### Library assessment

Independent checking of a proof, rechecking the final artifact on another machine, regenerating it with another model and reproduction by unaffiliated researchers are different endpoints. The README provides the first three as builder reports; this search found no documented external group reproducing the campaign. Neither cross-model agent-hours nor offline proof replay account for total human specification/tooling, review and maintenance time. No upstream RustCrypto/curve25519-dalek acceptance or production defect-effect measurement was established by these files.

