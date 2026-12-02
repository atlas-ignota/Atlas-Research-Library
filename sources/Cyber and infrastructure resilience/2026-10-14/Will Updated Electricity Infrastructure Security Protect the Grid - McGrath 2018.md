---
type: source
kind: paper
title: "Will Updated Electricity Infrastructure Security Protect the Grid? A Case Study Modeling Electrical Substation Attacks"
author: ["McGrath, Jenna K."]
issued: 2018-11-20
publisher: "Infrastructures"
link: "http://dx.doi.org/10.3390/infrastructures3040053"
doi: "10.3390/infrastructures3040053"
license: "https://creativecommons.org/licenses/by/4.0/"
accessed: 2026-10-14
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Substation physical protection"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Will Updated Electricity Infrastructure Security Protect the Grid?

**Provenance.** Open-access journal paper, found in a final literature search. Bibliography verified with the supplied node bib helper. Publisher HTML/PDF retrieval was unreliable, so read the original published paper reproduced in this [Semantic Scholar PDF](https://pdfs.semanticscholar.org/844e/a749bbc7417f138c9f34bd2fc984f0aff2f5.pdf): abstract, methods/assumptions, relevant discussion, conclusions and funding; not every attack-result table. Publisher [article](https://www.mdpi.com/2412-3811/3/4/53) and [open-access edition](https://www.mdpi.com/2412-3811/3/4/53/pdf?version=1542715769) are the same work.

**Who is behind it.** Georgia Tech public-policy researcher, working with LLNL's Conflict Simulation Laboratory. Funding statement says no funding from LLNL; lab staff helped construct the model, and the author declares no conflict (p. 17). Some important parameters rely on personal communications and restricted military model documentation, limiting independent auditability.

## Facts

- The study uses “Joint Conflict and Tactical Simulation (JCATS)” to model a generic substation (abstract, p. 1). Original 2018 simulation study, not physical transformer testing or a new observed attack. ^f1
- Sensor settings include assumed “70% probability of detecting intruder” at baseline and 80%, 90% and 100% at successive upgrades (Table 1, p. 5; explanation p. 6). Original model inputs as of 2018; not observed drone-detection success rates. ^f2
- The conclusion leaves “a multi-drone attack” for future analysis (pp. 16–17). Original scope limitation as of November 20, 2018; this paper did not measure multi-drone attack efficacy. ^f3

## Views

- McGrath favors physical barriers/shielding based on modeled reductions in damage (pp. 15–17). Conditional simulation result, with no field-protection success rate or transferable confidence interval in the passages read. ^v1
- McGrath conjectures comparatively limited drone-delivered damage using 2018 payload assumptions and lab personal communications (pp. 14–15). This is a dated inference, not a demonstrated modern drone outcome. ^v2

## Summary

This paper tests protection choices in a simulation of a generic substation. It compares a baseline with progressively stronger security packages, drawing on historic attacks, expert input and military simulation capabilities. Its principal recommendation favors physical barriers and shielding over some visibility improvements within the modeled scenarios.

The evidence is conditional on those inputs. Detection probabilities rise with the chosen upgrade package, and the highest package assumes perfect detection in the relevant modeled setting. These numbers should not be copied into a procurement estimate as field observations. The paper's validation discussion uses qualitative ordering relative to a historical attack rather than a disclosed independent prediction test covering drone or incendiary damage.

**Library inference:** use this work to understand how a scenario model can structure comparisons, while asking whether its asset-damage functions and response assumptions are validated for the proposed threat. A good ranking in a ground-attack simulation does not establish equivalent protection against an overhead strike, fire propagation or coordinated losses at multiple sites.

The drone passage is especially easy to overread. The author offers a 2018 argument about payload limits and leaves multi-drone modeling to future work. It supplies no empirical drone-versus-transformer test or reliable estimate of current attack success. More recent incident records and engineering trials must update those assumptions.

Intervention analysis, this is an example of useful exploratory modeling with a clear transfer limit: model recommendations can guide further testing, but cannot replace demonstrated protection performance or current site-specific compliance assessment.

## Key numbers

- Five packages: baseline plus four upgrades (Table 1).
- Detection settings: 70%, 80%, 80%, 90%, 100% (Table 1; f2), assumptions rather than measurements.
- No modeled multi-drone outcome or measured incendiary-defense performance (f3).

## Methods and limits

JCATS case study; historic-incident motivation, assumed protection packages and expert/private inputs. Original paper is CC BY 4.0; some referenced model documents are restricted, and were not accessed. Results are not a drone/incendiary field experiment. Printed pp. 1–18 follow an extra PDF cover page.
