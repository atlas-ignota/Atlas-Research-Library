---
type: source
kind: paper
title: "Externalities and the Magnitude of Cyber Security Underinvestment by Private Sector Firms: A Modification of the Gordon-Loeb Model"
author: ["Gordon, Lawrence A.","Loeb, Martin P.","Lucyshyn, William","Zhou, Lei"]
issued: 2015
publisher: "Journal of Information Security"
link: "http://dx.doi.org/10.4236/jis.2015.61003"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Software supplier security duties and adoption incentives"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
doi: "10.4236/jis.2015.61003"
license: "http://creativecommons.org/licenses/by/4.0/"
status: unreviewed
standing: noncanonical
---

# Externalities and Cyber Security Underinvestment

## Provenance
Seven-page published paper (pp. 24–30), read in full. DOI helper verified matching work; title whitespace normalized. [Publisher PDF](https://www.scirp.org/pdf/JIS_2015010710521369.pdf).

## Who is behind it
University of Maryland business/public-policy researchers extending the Gordon–Loeb security-investment model. Funding acknowledged from US DHS Science and Technology, Netherlands NCSC and Sweden MSB. Formal economic analysis, not a survey of actual utility spending.

## Facts
- The numerical example begins "Now suppose" and selects vulnerability 0.64, private conditional loss $400,000 and breach function 0.64/(0.00001z+1), producing a private optimum of $60,000 (section 3, p. 28). As of 2015; original illustrative calculation. ^f1
- With assumed external loss equal to private loss, Table 1 gives social optimum $126,274 and "52.48%" underinvestment; external/private loss ratios 20%, 40%, 200% give 20.29%, 32.82%, 66.13% shortfalls (p. 28). As of 2015; original hypothetical results, not fitted estimates. ^f2
- Proposition 1 requires a "risk-neutral firm" and regularity assumptions including log-convex breach probability; its bound is social investment no greater than roughly 1/e of expected total social loss, v(L_private+L_external)/e (pp. 28–29). As of 2015; original theorem. ^f3
- Private loss already includes expected lawsuits/settlements; external loss means harm not captured in those private costs (section 3, p. 27). The paper's term is "not captured within the private loss". As of 2015; original model definition. ^f4

## Views
- The authors argue incentives or regulation can raise privately chosen investment toward the social optimum when uncompensated external loss is positive and investment has diminishing returns. They do not choose or test a vendor-liability regime. ^v1

## Summary
The model formalizes the skeleton risk note's mechanism: a firm choosing investment against only its own expected loss stops earlier than a social planner counting uncompensated harm to others. Liability can internalize part of that harm, in which case it belongs among private costs already.

Its quantified examples are not measurements of how much infrastructure operators currently underspend. They select a vulnerability, a loss amount and a response function, then vary external losses. The 52.48% gap is one scenario, with external costs equal to private costs; it is not a general empirical estimate.

The 1/e result is an upper bound under specified assumptions, not a recommended budget share. Log-convexity matters. The paper's looser abstract language about incremental investment should not be substituted for Proposition 1's stated bound.

## Key numbers
- Chosen private optimum $60,000; social optimum $126,274 at equal external/private losses (Table 1).
- Chosen shortfall 52.48% = 1 − 60,000/126,274 (Table 1).
- Upper bound ≈36.79% of expected total social loss (Proposition 1).
- The prose's subtraction in the 52.48% example contains an apparent typo; table values give the stated percentage.

## Methods and limits
Single-period risk-neutral optimization; specified breach-response regularity and homogeneous additive external losses. No firm/utility sample, no calibrated marginal effectiveness curve and no actual-spending comparison. Network security games can have different equilibria; this model is not a universal proof for every system architecture.
