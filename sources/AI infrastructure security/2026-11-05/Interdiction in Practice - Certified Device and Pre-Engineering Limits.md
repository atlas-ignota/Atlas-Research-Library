---
type: "source"
kind: "paper"
title: "Interdiction in practice—Hardware Trojan against a high-security USB flash drive"
author:
  - "Swierczynski, Pawel"
  - "Fyrbiak, Marc"
  - "Koppe, Philipp"
  - "Moradi, Amir"
  - "Paar, Christof"
issued: "2016-06-07"
publisher: "Journal of Cryptographic Engineering"
arxiv: "1910.00947"
doi: "10.1007/s13389-016-0132-7"
link: "https://doi.org/10.1007/s13389-016-0132-7"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Hardware supply-chain implants and component authentication"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://arxiv.org/html/1910.00947v1"
---

# Interdiction in practice—Hardware Trojan against a high-security USB flash drive

## Provenance
Exact arXiv 1910.00947v1 article read. DOI metadata gives online publication 7 June 2016; the journal reference is 2017 and arXiv deposit 1 October 2019. No actual redistribution prohibition was found; nonexclusive repository terms alone do not establish one. Imported from the dot escher 2026-11-05 draft; primary-source check completed 5 November 2026.

## Who is behind it
Ruhr-Universität Bochum/Horst Görtz Institut security researchers, with Christof Paar also affiliated with UMass Amherst. Funding includes NSF CNS-1318497/CNS-1421352, ERC 695022 and Bosch Research Foundation. A single-product laboratory demonstration is not a fleet-security assessment.

## Facts
- Authors describe Kingston DataTraveler 5000 as "overall FIPS-140-2 level 2 certified" (§1.2). The certificate was not independently inspected. As of 2019-10-01. Repeats reference 4, NIST DataTraveler 5000 certification (2010), [certificate](http://csrc.nist.gov/groups/STM/cmvp/documents/140-1/140crt/140crt1316.pdf); certificate not independently read. ^f1
- Their demonstration modifies a device before delivery and assumes later access to recover user data (§1.2). It compromises system configuration integrity, not extraction from the embedded HSM; conclusions call it a "proof of concept" (§8). As of 2019-10-01. Original author-reported study. ^f2
- "Once pre-engineered" the attack takes "approximately one day" (§2.3). This excludes initial reverse-engineering; total research labor and monetary cost are unspecified. As of 2019-10-01. Original author-reported study. ^f3
- The conclusion leaves countermeasures to "Future work" (§8). Suggested integrity checks are not demonstrated fixes or post-remediation retests. As of 2019-10-01. Original author-reported study. ^f4

## Views
- Swierczynski and colleagues warn that FPGA configuration integrity can undermine a product’s cryptographic security and propose HSM integrity verification and self-tests (§§7–8). They call the demonstration a proof of concept and leave countermeasures to future work. ^v1

## Summary
The authors demonstrate a hardware Trojan against a Kingston DataTraveler 5000 by modifying configuration and firmware before the device reaches its user. The paper describes the target as overall FIPS-140-2 level 2 certified, citing a certification document that was not independently inspected here. The demonstration concerns end-to-end system integrity rather than extraction of keys from an embedded hardware security module. Its assumptions include interception before delivery and later access to recover the device or data (§1.2).

The operational time claim is explicitly conditional. Once the attack has been pre-engineered, the physical manipulation takes approximately one day (§2.3). That excludes the initial reverse engineering of the proprietary configuration and firmware; the paper does not provide a full research-labor or monetary-cost account. The conclusion treats the work as a proof of concept and discusses integrity checks and self-tests as future countermeasures. It does not demonstrate a deployed vendor fix, successful remediation retest or recurrence-free operation. The study is therefore strong evidence that one certified product could be compromised through configuration manipulation under its stated physical-access scenario. It does not estimate real-world interdiction prevalence, establish higher-level certification performance or generalize across modern secure devices. Broader FPGA trust-anchor warnings remain the authors’ assessment beyond this one case.

## Key numbers
- Approximately 1 day for manipulation once pre-engineered (§2.3); initial research effort not quantified.

## Methods and limits
Original physical-access laboratory case. Certification is repeated from reference 4, DataTraveler 5000 FIPS 140-2 Level 2 certification (2010), http://csrc.nist.gov/groups/STM/cmvp/documents/140-1/140crt/140crt1316.pdf; original certificate not read. No hardware remediation trial inspected.

## Other versions
- Journal online publication: 7 June 2016 (DOI metadata); journal reference 2017. Read preprint: arXiv 1910.00947v1, 1 October 2019.
