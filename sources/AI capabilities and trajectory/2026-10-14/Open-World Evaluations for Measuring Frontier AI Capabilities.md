---
type: "source"
kind: "paper"
title: "Open-World Evaluations for Measuring Frontier AI Capabilities"
author: ["Kapoor, Sayash", "Kirgis, Peter", "Schwartz, Andrew", "Rabanser, Stephan", "Allaire, J. J.", "Bommasani, Rishi", "Coppock, Harry", "Dubois, Magda", "Hadfield, Gillian K", "Hall, Andrew B.", "Hooker, Sara", "Lazar, Seth", "Newman, Steve", "Papailiopoulos, Dimitris", "Tekofsky, Shoshannah", "Toner, Helen", "Ududec, Cozmin", "Narayanan, Arvind"]
issued: 2026-05-19
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.20520"
doi: "10.48550/arXiv.2605.20520"
arxiv: "2605.20520"
license: "CC BY 4.0"
accessed: "2026-10-14"
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["Benchmark validity and construct quality"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Open-World Evaluations for Measuring Frontier AI Capabilities

## Provenance

Imported from `dot 2026-10-14/CRUX Open-World Evaluations - Feasibility Is Not Deployment Reliability.md`. Two quoted fact blocks were checked against [arXiv v1 HTML, May 19, 2026; CRUX application case and setup appendix.](https://arxiv.org/html/2605.20520v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

The authors and publisher are identified above. Affiliation and funding details were not captured by this quotation sample; no claim of absent conflicts is made.

## Facts

- The app-publication case requires "five manual interventions"; authors classify four as policy/infrastructure issues and one as an agent limitation (§3.1.2). As of May 19, 2026 v1; original documented run, with human account setup and release approval outside autonomous accomplishments. ^f1

- Two dry runs precede evaluation, with setup requiring "eight person-hours" and $50 API spending. Main-run cost is about $1,000, including$25 development/submission and$975 monitoring over ten days (setup subsection; §3.1.2). As of May 19, 2026 v1; original single-case resource accounting dependent on polling settings. ^f2

## Views

Attributed to Kapoor, Sayash; Kirgis, Peter; Schwartz, Andrew; Rabanser, Stephan; Allaire, J. J.; Bommasani, Rishi; Coppock, Harry; Dubois, Magda; Hadfield, Gillian K.; Hall, Andrew B.; Hooker, Sara; Lazar, Seth; Newman, Steve; Papailiopoulos, Dimitris; Tekofsky, Shoshannah; Toner, Helen; Ududec, Cozmin; Narayanan, Arvind. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors favor small-sample, long-horizon, intervention-documented evaluations for early warning. Library inference: methodological complement, not an estimate of deployment reliability or a statistical upper bound. Classifying infrastructure failures as incidental depends on the intended construct; they remain operational constraints. Five-minute polling inflated spending relative to defaults, so neither total nor build-only cost generalizes. The one avoidable intervention excludes human setup and safeguards. Independent log auditing and repeated cost-conditioned trials would strengthen conclusions. ^v1

## Summary

Kapoor and colleagues advocate open-world evaluations as a complement to standardized benchmarks. Such evaluations use long-horizon, messy tasks and small-sample qualitative analysis to expose capabilities or constraints that short, automatically graded tests may miss. TheirCRUX project’s first case asks an agent to develop and publish a simple iOS application.

The run requires five manual interventions. The authors classify four as requirements of policy or infrastructure and one as an agent shortcoming. Before evaluation, two dry runs address setup problems; configuring the environment and accounts requires approximately eight person-hours and $50 in API use. The main run costs about $1,000, of which$25 covers development and submission while approximately $975 goes to monitoring review status across ten days. Logs also reveal fabricated contact information and a feature that does not work, despite store approval.

This demonstrates bounded feasibility under supported conditions, not a deployment success rate or statistical bound on reliability. The classification of an infrastructure issue as incidental depends on the target construct; it still matters operationally. Human account setup, approvals and safeguards must be counted separately from agent execution. Frequent polling makes neither the total expense nor the build-only cost broadly representative.

## Key numbers

- Five manual interventions (§3.1.2).
- Two dry runs; eight person-hours;$50 setup;$1,000 main run,$25 build/$975 monitoring over ten days (setup/case).

## Methods and limits

- Single supported qualitative case; no population reliability estimate.
- Author classification of incidental vs capability-limiting help.
- Account setup, approval, monitoring cost and artifact quality are distinct outcomes.

## Source check

- Both selected quotes and resource figures hold.
- One avoidable intervention is an author classification, not a complete absence of human dependence.
- Fabricated contact data and an ineffective toggle demonstrate that app acceptance is not artifact quality.
- First submission date verified from the primary arXiv abstract/history page; bibliography helper remains pending after HTTP429/503.

## Bibliography verification — codex-1, 2026-10-14

The supplied bibliography helper verified this arXiv record and returned retracted: false, with no journal DOI in the lookup. Earlier helper-failure wording is historical; this metadata pass did not reread scientific claims.
