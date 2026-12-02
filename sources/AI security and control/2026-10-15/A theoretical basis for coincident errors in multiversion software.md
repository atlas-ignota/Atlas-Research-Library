---
type: "source"
kind: "paper"
title: "A Theoretical Basis for the Analysis of Multiversion Software Subject to Coincident Errors"
author: ["Eckhardt, Dave E., Jr.","Lee, Larry D."]
issued: 1985
publisher: "IEEE Transactions on Software Engineering"
link: "http://dx.doi.org/10.1109/TSE.1985.231895"
doi: "10.1109/tse.1985.231895"
report-number: "NASA-TM-86369 (January 1985 precursor)"
accessed: "2026-10-15"
tier: 1
areas: ["AI security and control"]
topics: ["Reliability of multi-agent AI teams"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A theoretical basis for coincident errors in multiversion software

## Provenance
Read the openly available January 1985 NASA-TM-86369 precursor, titled A Theoretical Basis for the Analysis of Redundant Software Subject to Coincident Errors; this note consolidates it with the December journal version verified by bib. Found backward from Knight–Leveson's reference 7. Journal text was not independently compared. [NASA record](https://ntrs.nasa.gov/citations/19850015006). A theoretical basis for coincident errors in multiversion software - Full text

## Who is behind it
NASA Langley researchers Dave E. Eckhardt, Jr. and Larry D. Lee developed a probabilistic model for flight-critical software reliability. This is mathematical analysis of an idealized development/usage process, not a new measured failure dataset. NASA NTRS identifies the memorandum as a US government work with public use permitted.

## Facts
- Independent random selection of versions “does not imply statistically independent failures” (NASA TM, §2, p.11). As of January 1985; original mathematical distinction, not an empirical rate. ^f1
- Theorem 2 requires input difficulty to be “constant except on a subset” with zero usage probability for unconditional independence (§3, p.16). Original theorem under identically distributed, independently selected version processes and the specified input model; not a claim about every conceivable diverse pair. ^f2

## Views
- Eckhardt and Lee argue that constant input difficulty is implausible for many applications: easy inputs can be correct in all versions while hard inputs elicit clustered mistakes (§3, pp.17–19). They recommend modeling an input-dependent coincidence intensity rather than presuming a scalar correlation captures every higher-order joint event. No universal numerical software common-cause factor is proposed. ^v1

## Summary
Let theta(x) be the fraction of a hypothetical population of independently developed versions that fail on input x. Version sampling can be independent conditional on a fixed input while outcomes become dependent after averaging over the operational input distribution. If both versions use the same population, the average pair failure probability is E[theta(X)^2], whereas multiplying their marginal failure probabilities gives E[theta(X)]^2. Their difference is Var(theta(X)), which is positive whenever input difficulty varies. This equation is a restatement of the memorandum's §3 derivation in modern notation.

The model separates uncertainty about which program is selected from uncertainty about the next demand. Its claims concern averages across the development population. A particular selected pair can have negatively related failure sets even when the population result predicts positive average dependence. This distinction prevents treating the theorem as a statement that every pair must fail together more often than independence predicts.

The analysis also asks when majority redundancy helps and whether adding versions always helps. Its perfect voter and binary success/failure model expose the consequence of input-dependent difficulty without quantifying an actual reactor or aircraft. The useful implication for AI oversight is an explanatory mechanism: unrelated training runs can still share hard tasks. Functional or methodological diversity can alter the relevant populations; those cases require a more general model and empirical estimates.

## Key numbers
- No measured failure rates. The illustrative coin example yields joint probability .26 versus .25 from multiplying marginals when input-conditioned probabilities are .4 and .6 (§3, pp.18–19); illustration only.

## Methods and limits
- Assumes a random sample of version processes, common specification, stationary independent input sequence, and perfect majority voting. The sampled-version average is not a bound for every installed pair.
- OCR damages mathematical symbols; consult the linked PDF for equations. No AI experiment is reported.
