---
type: source
kind: paper
title: "The Gradient of Generative AI Release: Methods and Considerations"
author: ["Solaiman, Irene"]
issued: 2023-02-05
publisher: "arXiv"
link: "http://arxiv.org/abs/2302.04844"
arxiv: "2302.04844"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Open-weight release governance and staged access"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Gradient of Generative AI Release: Methods and Considerations

**Provenance.** Release-policy search; reading agent read the [preprint PDF](https://arxiv.org/pdf/2302.04844), introduction, taxonomy §§5.1–5.3 and safeguards §§7.2–7.5. Bibliography helper verified the arXiv record. A subsequent ACM edition was not checked; do not treat this as a separate work if that edition is added.

**Who is behind it.** Solaiman lists Hugging Face, an organization supporting open model distribution. The paper recognizes control/openness tradeoffs; it is a taxonomy and recommendations paper rather than an enforcement trial. Funding not checked.

## Facts

- The paper warns that "Licenses are difficult to enforce" for downloadable or fully open systems (§7.5, PDF p.10). As of the preprint; original qualitative enforcement assessment, not a measured violation rate. ^f1
- It repeats a Stable Diffusion leak interval of "12 days" after hosted release (§5.2, PDF p.5). As of the preprint; secondary historical account. No original incident citation for the interval appears in this passage; independent corroboration was not obtained. ^f2

## Views

- Solaiman distinguishes closed, staged, hosted, API/cloud, downloadable and fully open release, with access gating across delivery modes. Staging creates an evaluation window, while leaked or redistributed weights can defeat it. Use restrictions retain legal recourse but require costly enforcement (§§5,7). No universal policy ranking is claimed. ^v1

## Summary

The proposed release spectrum makes several decisions separable: how people access a model, when access expands, what they may do, and whether weights can be redistributed. Staging can buy time for learning, but its value depends on retaining the withheld artifact. Licenses can establish obligations without supplying a reliable technical barrier to copying or modification.

This taxonomy is useful for making a proposed end state precise. A downloadable model behind an application form differs from hosted inference for approved users; calling both gated access obscures what remains enforceable. A comparison should name each recipient's powers, the control that limits those powers, and the endpoint an operator can still reach during an incident. These are this lane's proposed assessment dimensions.

Historical leaks are leads for studying those boundaries. They should be traced to original incident records, with the authorized recipients, leak route and timing made explicit. A leak occurring during staging does not establish that all staging is ineffective, while successful withholding does not establish that the resulting evaluation improved the final decision.

A useful release-policy evaluation would compare the value of the information obtained during a window with its costs and the access adversaries had through other routes. It should also measure whether defenders actually deployed useful protections before broader access began.

## Key numbers

- Six release levels (§5; ^v1).
- Reported 12-day leak interval is secondary and unverified here (^f2).

## Methods and limits

- Taxonomy, argument and historical examples; selected preprint sections read.
- Neither license compliance nor causal net-risk reduction is measured in this note's reading. Later publication/version remains to be checked.
