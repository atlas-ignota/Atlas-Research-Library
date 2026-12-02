---
type: "source"
kind: "paper"
title: "Runtime Analysis of Whole-System Provenance"
author: ["Pasquier, Thomas","Han, Xueyuan","Moyer, Thomas","Bates, Adam","Hermant, Olivier","Eyers, David","Bacon, Jean","Seltzer, Margo"]
issued: 2018-10-15
publisher: "Proceedings of the 2018 ACM SIGSAC Conference on Computer and Communications Security"
link: "http://dx.doi.org/10.1145/3243734.3243776"
doi: "10.1145/3243734.3243776"
arxiv: "1808.06049"
accessed: 2026-10-16
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# Runtime Analysis of Whole-System Provenance

## Provenance

Original source reached through the Escher scout draft dated 2026-10-16. This importer checked the selected quoted claims against the source; reading scope: Relevant metadata, quoted result passages and stated limits checked; figures and artifacts not independently audited.

[Read edition](https://camflow.org/publications/ccs-2018.pdf). Other versions/routes of this work: [DOI / publisher](https://doi.org/10.1145/3243734.3243776); [publisher / author copy](https://camflow.org/publications/ccs-2018.pdf); [arXiv](https://arxiv.org/abs/1808.06049); [publisher / author copy](https://dl.acm.org/doi/pdf/10.1145/3243734.3243776).

## Who is behind it

Byline: Bristol, Harvard, UNC Charlotte, UIUC, MINES ParisTech PSL, Otago, Cambridge, UBC. Acknowledgments: NSF SSI-1450277, CNS-1750024, CNS-1657534; early CamFlow supported by EPSRC EP/K011510.

## Facts

- The authors generate provenance models from kernel source and manually verify the hook models and syscall models. Exact wording: "manually verify" (§4.2, printed p.1606). As of 2018; original source. ^f1
- Ordering properties are assumed correctly implemented, with formalization planned. Exact wording: "assume a correct implementation" (§4.2, printed p.1606). As of 2018; original source. ^f2
- Distributed enforcement requires remote integrity/policy validation and authenticated tamperproof transmission; implementation challenges remain. Exact wording: "technical challenges remain" (§7, printed p.1612). As of 2018; original source. ^f3

## Views

- Pasquier et al.: They believe their model checking is the first attempt towards formalisation of whole-system provenance, and invite third-party scrutiny. (§4.2). Confidence not quantified. ^v1

## Summary

CamQuery performs runtime analysis over whole-system provenance in kernel, local userspace and remote configurations. The authors generate hook/syscall models from source and manually inspect them. They explicitly assume ordering is implemented correctly while planning further formalization. In-kernel configurations can enforce rules during execution; userspace and remote configurations detect violations afterward. The paper discusses additional integrity, policy and transmission requirements for distributed enforcement and leaves implementation challenges open.

## Methods and limits

CamQuery Linux 4.14.15/Fedora 27; in-kernel, local userspace and remote configurations. §4.3 explicitly says only in-kernel configurations prevent violations; userspace/remote detect after the fact. Complete security analysis omitted and inherited monitor analyses cited.

## Reproduction notice

No library full text made. The read edition says "requires prior specific permission and/or a fee" (copyright block, p.1601), covering uses beyond its stated copying permission.
