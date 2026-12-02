---
type: source
kind: paper
title: "Decoding the MITRE Engenuity ATT&CK Enterprise Evaluation: An Analysis of EDR Performance in Real-World Environments"
author: ["Shen, Xiangmin","Li, Zhenyuan","Burleigh, Graham","Wang, Lingzhi","Chen, Yan"]
issued: 2024-07
publisher: "Proceedings of the 19th ACM Asia Conference on Computer and Communications Security"
link: "http://dx.doi.org/10.1145/3634737.3645012"
doi: "10.1145/3634737.3645012"
arxiv: "2401.15878"
license: "CC BY 4.0 in bibliographic metadata; conflicting PDF permission notice"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Decoding the MITRE Engenuity ATT&CK Enterprise Evaluation: An Analysis of EDR Performance in Real-World Environments

**Provenance.** Scholarly reanalysis found by citation/search on MITRE evaluation limitations. Read [arXiv v2, April 22, 2024](https://arxiv.org/abs/2401.15878), especially §§2.2, 3.4, 5.1 and 7; DOI metadata verified with the library bib helper. The preprint and ACM paper are versions of one work.

**Reproduction notice.** PDF p.1 permits personal/classroom copies but says "For all other uses, contact the owner/author(s)." This conflicts with the helper's CC BY 4.0 metadata. No full text made under the library's source-notice rule; metadata disagreement remains unresolved.

**Who is behind it.** Researchers at Northwestern and Zhejiang universities, funded by NSF grant 2148177 and federal/industry RINGS partners (p.12, Acknowledgments). They advocate whole-graph/provenance analysis. Original scholarly analysis of published MITRE evidence, not a new production intrusion trial or a vendor scoring its own product.

## Facts

- In the authors' reanalysis of Carbanak+FIN7, a vendor's 100%-across-20-steps claim masked 174 substeps: the product missed "22" substeps and did not generate alarms for "88" of 152 visible substeps (p.3, §2.2.2). These are Shen et al.'s interpretation of MITRE records and a vendor claim; this lane did not rerun the product. ^f1
- Archive Collected Data was visible to all products in one round but "one out of 30" in Wizard Spider+Sandworm 2022 (p.8, §5.1.1). The same ATT&CK label therefore did not denote identical procedure coverage. Original cross-round reanalysis; not a newly measured population rate. ^f2
- The authors report zero analytic coverage for that archive technique's 2022 implementation: "only telemetry detection" was made (p.9, §5.1.2). Under their definitions visibility counts relevant executed substeps with at least telemetry; analytic coverage conditions on visible substeps (§3.4.1). The two denominators differ. Original analysis. ^f3
- Their historical data lacked numerical duration for the "delayed" modifier and lacked raw logs and false-positive alarm volumes (p.12, §7). These are limits of the evaluated historical releases, not a finding about every later round. Original methodology audit. ^f4
- The authors report analytic coverage below 50% for Exfiltration Over C&C Channel and several C&C techniques in the 2022 round (p.9, §5.1.2). They also report that 75% of products could see over 80% of attack steps (p.8, Finding 3). The labels "analytic coverage" and visibility have different denominators: positive analytics condition on visible substeps, whereas visibility includes relevant execution. Original historical reanalysis; not production SOC catch rates. ^f5

## Views

- Shen et al. argue that coarse technique labels, step aggregation and loss of causal relationships can make favorable coverage claims misleading (§§2.2, 5.1). They propose whole-chain graphs to identify crucial links and distinguish contextual visibility from meaningful detection; no formal confidence level is given. ^v1
- They recommend publishing raw evidence, false-positive burden and numerical alert latency (§7). Their causal explanations of some product limitations are inferred from outputs rather than verified access to internal engines. ^v2

## Summary

The paper reinterprets historical MITRE evaluations from 2018–2022, adding causal graphs and distinguishing collected evidence from alarms. Its clearest warning is about aggregation: coverage of every broad attack step can coexist with missed substeps and many visible actions that generate no alert. The CrowdStrike example is the authors' critique of vendor marketing, not MITRE declaring that a product achieved perfect operational detection.

Another useful result is implementation sensitivity. A technique that all products saw in one round was nearly invisible in another. A general ATT&CK technique checklist therefore cannot certify detection of every procedure with that label. Their analytic measure also uses visible substeps as its denominator; it should not be quoted as recall over all execution.

The graph-based analysis is a proposed interpretation framework. It does not observe a real organization's analysts, contextual workload, decisions or time to containment. It also assigns equal negative weight to delayed and configuration-change results, a researcher choice rather than an operational equivalence. Product versions, procedures and participants differ across rounds. Later MITRE evaluations introduce noise and volume metrics, so this historical missing-data critique needs the round boundary retained.

## Key numbers

- Twenty broad steps versus 174 substeps; 22 unseen; 88 visible substeps without alarms (p.3).
- Archive implementation visible to one of 30 products in 2022 (p.8).
- Zero analytic coverage for that archive implementation, conditional denominator described in §3.4.1 (p.9).
- Below-50% analytic coverage for Exfiltration Over C&C Channel and several C&C techniques; 75% of products see over 80% of attack steps (pp.8–9).

## Methods and limits

Published-result reanalysis and manually constructed causal graphs, not replicated vendor tests. Historical 2018–2022 scope. Raw logs and production false-positive/triage data unavailable. The title's reference to real-world environments does not make this a field experiment. Original MITRE evidence and a cited vendor claim underlie ^f1; the original vendor marketing page was not independently read in this run. See [[MITRE ATT&CK Evaluations - Enterprise 2024 methodology]] for later changes.
