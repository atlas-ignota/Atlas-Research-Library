---
type: source
kind: webpage
title: "undeSErVed trust: Exploiting Permutation-Agnostic Remote Attestation"
author:
  - Wilke, Luca
  - Wichelmann, Jan
  - Sieck, Florian
  - Eisenbarth, Thomas
publisher: 2021 IEEE Security and Privacy Workshops (SPW)
link: https://uzl-its.github.io/undeserved-trust/
doi: 10.1109/spw53761.2021.00064
accessed: 2026-11-05
tier: 3
areas:
  - AI infrastructure security
topics: ["Security assessments of confidential AI serving"]
found-by: codex-1
written-by: gpt-6
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# undeSErVed trust: Exploiting Permutation-Agnostic Remote Attestation

## Provenance

Author project page supplied by dot escher, read in full. The DOI lookup verifies the associated 2021 paper's metadata; the inspected evidence is the project summary, not the paper, demonstration, code or AMD bulletin. The page itself gives no publication date, so issued is omitted. The associated DOI bibliography dates the paper to May 2021.

## Who is behind it

Luca Wilke, Jan Wichelmann, Florian Sieck and Thomas Eisenbarth are identified by the project's paper citation, maintained by the University of Lübeck ITS group. The page is the researchers' own explanation of their vulnerability and reported disclosure/remediation, rather than an independent firmware assessment.

## Versions and related records

- Read source: https://uzl-its.github.io/undeserved-trust/.
- DOI: https://doi.org/10.1109/spw53761.2021.00064.

## Facts

- Authors describe SEV's measurement as "block permutation-agnostic": rearranging measured memory blocks can preserve the accepted measurement while changing execution (Quick Overview). This is a claim about what attestation binds, not a demonstrated model-weight extraction. As of historical 2021 disclosure account; page accessed 2026-11-05. Original researchers' project summary; AMD's position is repeated by the authors, with bulletin not read. ^f1
- Initial-image attestation bootstraps trust against a "malicious hypervisor" (What is AMD SEV). Passing platform attestation therefore need not establish the intended execution state under this historical defect. As of historical 2021 disclosure account; page accessed 2026-11-05. Original researchers' project summary; AMD's position is repeated by the authors, with bulletin not read. ^f2
- Authors report disclosure on "January 19th, 2021" and CVE-2021-26311, saying AMD considered SEV-SNP the resolution (Responsible Disclosure). Their countermeasure section states "SEV-SNP extension reliably prevents our attack." This is attributed, not a reproduced remediation test. As of historical 2021 disclosure account; page accessed 2026-11-05. Original researchers' project summary; AMD's position is repeated by the authors, with bulletin not read. ^f3

## Views

- The authors state that SEV-SNP prevents their specific attack (Are there countermeasures?). The page does not provide a configuration-wide remediation test matrix or support a claim about current firmware status. ^v1

## Methods and limits

Historical processor/patch statements are not current-platform checks. No failure-rate denominator, inference-integrity benchmark, model-weight extraction, paper methods or independent remediation reproduction was inspected. The DOI lookup returns an open preprint route, https://arxiv.org/pdf/2106.15387, which was not read. The source page also resolves its [paper PDF](https://uzl-its.github.io/undeserved-trust/undeSErVed-trust-paper.pdf) and [AMD bulletin](https://www.amd.com/en/corporate/product-security/bulletin/amd-sb-1004); neither was opened.
