---
type: source
kind: standard
title: "SLSA specification"
author: ["SLSA community","The Linux Foundation"]
publisher: "SLSA"
link: "https://slsa.dev/spec/v1.2/"
accessed: 2026-10-17
license: "Community Specification License 1.0"
tier: 1
areas: ["AI security and control"]
topics: ["Institutional design for meaningful human oversight"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# SLSA specification

**Provenance.** Primary SLSA requirements, found by searching the two-person-review phrase. Read the v0.1 two-person and history requirements, and v1.2 source-track onboarding, levels, continuity, review and expunging requirements. Checked page tables against their explicit level descriptions. Both requirements pages are preserved under one note for this versioned standard.

**Who is behind it.** Cross-industry SLSA collaboration hosted by the Linux Foundation. The specification sets normative requirements; it does not report adoption, certification results or observed operator behavior. Google’s BAB paper identifies its own influence on SLSA, so the two are related design lineages.

## Facts

- The historical v0.1 SLSA 4 requirement says every covered historical change was agreed to by “two trusted persons prior to submission” (Source requirements, Two-person reviewed). As of the versioned v0.1 text, read October 17, 2026; original normative requirement. Author/uploader plus a distinct trusted reviewer, or two distinct trusted reviewers, are acceptable; using aliases for one person must not satisfy it. Verified-history exceptions include first-parent scope and an incompletely specified historical cutoff. ^f1
- In v1.2, two-party review is explicitly Source Level 4: “Changes in protected branches MUST be agreed to by two or more trusted persons prior to submission” (Source Control System, Two-party review). As of v1.2 read October 17, 2026; original normative text. Final revisions and changed review content must be approved, and approvals are context specific. This is not a requirement implied merely by a Build-track level. ^f2
- V1.2 permits a trusted automation exception: an organization “MAY choose to grant a Trusted Robot a perpetual exception to a policy” (Two-party review). Same edition; original permission. The trusted-robot definition requires that its identity and codebase cannot be influenced unilaterally. This is not permission to label an arbitrary author-controlled bot as an independent reviewer. ^f3
- Continuity cannot silently survive disabling a control: “Any revisions added to main while t is disabled will reset the continuity of t” (Continuity). Same edition; original requirement/example. Onboarding makes claims forward from a chosen revision, not about all prior history. The legal/privacy expunging process separately recommends an administrator plus an additional trusted person and may keep logs private. ^f4

## Views

- SLSA presents Source Level 4 as making malicious unilateral changes harder and helping source reflect organizational intent (Level 4, Benefits). It provides no numerical probability of preventing insider action or evidence that an approval is substantively attentive. ^v1

## Summary

The original v0.1 formulation placed two-person review in a single SLSA 4 ladder. It explicitly required different humans, strong authentication and informed, context-specific review, while inheriting history qualifications. The current v1.2 specification separates source and build tracks. Its source track includes a Level 4 for two-party review of protected branches; an unrelated Build-track claim should not be treated as evidence of this control.

V1.2 also specifies how claims acquire and lose continuity. Attestations describe the revisions protected after onboarding; a lapse cannot be treated as uninterrupted history. It permits organizations to grant a persistent exception to a suitably protected trusted robot, and it defines a special legal/privacy expunging process with its own tracking and reviewer recommendations. These are disclosed exceptions in the normative design, rather than observed unauthorized bypasses.

The standard offers useful detail about what approval means: the final submitted revision must be approved; changing the proposed content requires further review; the context is part of the approval; and reviewers must receive a clear representation of the outcome. Neither version supplies counts of violations, emergency bypasses, exceptions exercised or assessed implementations. The requirements are evidence of a standard’s expectations, not evidence that a technology company follows them in every production path.

## Key numbers

- Two or more trusted people at v1.2 Source Level 4; uploader plus reviewer can suffice (^f2). This is not necessarily two additional reviewers.

## Methods and limits

Versioned normative text; no implementation testing or conformance dataset. The complete requirements pages are archived, but the source note’s analytical reading focused on the listed sections. The v1.2 page’s attestation example enumerates only levels 0–3 despite its explicit Source Level 4 section; that apparent documentation inconsistency is retained rather than silently repaired.

## Other versions

- [v0.1 requirements](https://slsa.dev/spec/v0.1/requirements), historical alpha structure.
- [v1.2 source requirements](https://slsa.dev/spec/v1.2/source-requirements), current source track as read this session.
