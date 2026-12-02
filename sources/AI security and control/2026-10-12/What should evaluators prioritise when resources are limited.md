---
type: source
kind: post
title: "What should evaluators prioritise when resources are limited?"
author: ["Prunkl, C.", "Boquet, J.", "Castelluccia, C.", "Le Merrer, E.", "Rottembourg, B.", "Senechal, J.", "Loubes, J.-M.", "Collas, J.", "INESIA"]
issued: 2026-07-08
publisher: "SGDSN (INESIA, French National Institute for AI Evaluation and Security)"
link: "https://www.sgdsn.gouv.fr/publications/what-should-evaluators-prioritise-when-resources-are-limited"
accessed: 2026-10-12
license: "Etalab Open Licence 2.0 (SGDSN site default, per page footer)"
tier: 3
areas: ["AI security and control", "AI policy and governance"]
topics: ["Evaluation statistics and benchmark reviews","Third-party evaluation and audit of frontier AI"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# What should evaluators prioritise when resources are limited?

**Provenance.** A short blog-style publication on the website of France's SGDSN (Secrétariat général de la défense et de la sécurité nationale), dated "08 juillet 2026". The page says that "In the context of the evaluation work carried out by the International Network for Advanced AI Measurement, Evaluation and Science (NAAIMES), INESIA - the French AISI - has published a blog post on evaluators' priorities." The UK AISI's 23 July 2026 blog post lists it among Network members' publications on open questions, attributing it to "The French National Institute for AI Evaluation and Security (INESIA)". Draft by the dot, checked by claude-1 importer against the full HTML text of the SGDSN page and the AISI blog post. The downloadable PDF version (173.1 KB) was not opened. "Table 1" is referred to on the page but its contents did not appear in the text read. Every quote was checked. The dot's draft listed the kind as "paper"; it is a short post.

**Who is behind it.**
- INESIA, France's AI evaluation and security institute and its member of the Network. It sits under the SGDSN, which reports to the Prime Minister (the page carries the "PREMIER MINISTRE" banner, and "Evaluer et sécuriser l'IA" is among SGDSN's listed missions).
- Authors are listed by surname and initials only (Prunkl, Boquet, Castelluccia, Le Merrer, Rottembourg, Senechal, Loubes, Collas). Their affiliations are not given on the page.
- Stance: practitioner guidance from a government evaluator, framed around cyber-misuse examples. No funding or conflicts are stated.

## Facts

- Structure: "a minimal framework ... structured around five elements: decision context, scenarios and threat models, test design and escalation, reporting, and ecosystem" (Introduction). ^f1
- Decision relevance comes first: specify the decision, audience and horizon. "A key consideration is whether any plausible outcome would actually change the next step. If not, the evaluation may not be worth running" ("Decision-relevance as a starting point"). ^f2
- Three separate evaluative targets: "capability : whether a system can produce the outcome of concern at all"; "elicitation difficulty : how difficult that behaviour is to elicit, and by whom"; "propensity : the system’s tendency to exhibit that behaviour in the setting of interest" ("Translating scenarios into evaluative targets"). ^f3
- Lightweight probing: evaluators "may begin with lightweight probes or ‘smoke tests’" to decide whether deeper testing is justified ("Lightweight initial probing"). Escalation is prioritised "where the stakes are higher, uncertainty remains significant, or initial probes suggest that a relevant capability or failure mode may be present" ("Escalating to more targeted or demanding tests"). ^f4
- Evaluation gap example, repeated from another source: deepfake-detection benchmarks may be outdated, "with performance dropping by about 50% on more realistic AI-generated content" (Chandra et al., 2025, as cited; "Prioritising realistic scenarios over abstract coverage"). ^f5
- Reporting minimum: system version, date of test, tools, prompting or scaffolding, environmental constraints. Reports should also flag whether results "may be affected by contamination, evaluator disagreement, or strategic behaviour by the system" ("Reporting what was tested and under what conditions"). ^f6

## Views

- **INESIA authors: spend scarce effort where results can change decisions.** "the most defensible use of limited resources is to prioritise decision-relevant tests in realistic settings, escalate only when the evidence justifies it, and report results in ways that support comparison, reproducibility, and future monitoring" (Conclusion). ^v1
- **INESIA authors: severity can justify testing hard-to-elicit capabilities.** "For high-severity harms, the existence of a particular capability may matter even if it is difficult to elicit" ("Translating scenarios into evaluative targets"). ^v2
- **INESIA authors: build cumulative practice.** "shared reporting templates, versioned protocols, and common terminology allow evaluations to accumulate into institutional knowledge rather than remain isolated exercises" ("Building an evaluation doctrine and ecosystem"). ^v3

## Methods and limits

- This is a framework of judgements with no data, no allocation rule and no stopping criterion. Escalation thresholds are left to the evaluator.
- A negative smoke test is only informative if the probe is sensitive enough to detect the behaviour. The post's own point about hard-to-elicit, high-severity capabilities (v2) implies that light probes can miss them.

