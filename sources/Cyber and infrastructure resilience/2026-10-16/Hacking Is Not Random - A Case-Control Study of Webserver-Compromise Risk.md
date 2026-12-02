---
type: source
kind: paper
title: "Hacking Is Not Random: A Case-Control Study of Webserver-Compromise Risk"
author:
  - Vasek, Marie
  - Wadleigh, John
  - Moore, Tyler
issued: 2016-03-01
version: Undated author manuscript marked IN SUBMISSION; published-edition year from author bibliography
doi: 10.1109/tdsc.2015.2427847
link: https://dx.doi.org/10.1109/TDSC.2015.2427847
metadata-source: https://tylermoore.utulsa.edu/journalrefs_bib.html#VasekWM16tdsc
accessed: 2026-10-16
tier: 1
areas:
  - Cyber and infrastructure resilience
topics: ["Malware cleanup tests and recurrence evidence"]
found-by: dot escher; codex-1
written-by: gpt-6 (Codex)
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
publisher: IEEE Transactions on Dependable and Secure Computing
license: https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html
---

# Hacking Is Not Random: A Case-Control Study of Webserver-Compromise Risk

## Provenance

Imported from Escher’s 2026-10-16 draft. Selected primary passages checked by a delegated reader and reviewed by the parent; source interpretation is adapted from the draft within the reading limits below. Author manuscript §5 and Table 5 read; row/column alignment visually checked. Conclusion/table recurrence discrepancy remains unresolved. Full manuscript retrieval succeeded; no affirmative republication license was identified, so no full-text copy was made.

Read source: [original](https://tylermoore.utulsa.edu/tdsc15vasek.pdf).

## Who is behind it

SMU cyber-security researchers; partial DHS, Australian government and SPAWAR funding. Their observational design cannot isolate patching effects.

## Facts

- February–October 2014 malware-feed follow-up found 50,179 WordPress sites and retained "44 712" with discernible versions; version checks followed at 1, 2, 5, 9 and 15 days (§5, p.9). Original observational study; manuscript marked IN SUBMISSION. ^f1
- Post-compromise updaters were 4.7% of sites, with "17.0%" recompromise; never-updated sites were 66.2%, with "33.5%" recompromise (Table5, p.9). Original 2014 follow-up data, manuscript later published 2016; association does not isolate causal patching effects. ^f2

## Views

- Vasek, Wadleigh and Moore recommend updating compromised websites, reasoning from lower observed recompromise among updaters; self-selection and feed ascertainment prevent causal interpretation. ^v1

## Summary

The paper combines a case-control study of webserver compromise with a follow-up on compromised WordPress sites. The selected follow-up observes version changes and later appearances in a malware feed. Its table associates post-compromise updating with lower recompromise, but sites choosing to update may differ in other important ways. Version-sampling dates do not establish an explicit recurrence follow-up window or a verified clean starting state. The manuscript's conclusion uses rounded recurrence figures that differ from the table; the checked table values are retained without resolving that discrepancy. Final publisher text was not compared.

## Key numbers

The checked quantities, denominators and locations are given in Facts; they are source reports, not independent replications.

## Methods and limits

Undated author manuscript marked IN SUBMISSION; publication metadata from DOI. Table 5 visually checked. No clean-state validation or isolated patching effect; recurrence event rule/follow-up window not explicit in the checked section. Conclusion/table discrepancy remains.
