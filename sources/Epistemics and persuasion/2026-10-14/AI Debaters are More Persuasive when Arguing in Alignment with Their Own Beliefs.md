---
type: source
kind: paper
title: "AI Debaters are More Persuasive when Arguing in Alignment with Their Own Beliefs"
author: ["Carro, María Victoria","Mester, Denise Alejandra","Nieto, Facundo","Stanchi, Oscar Agustín","Bergman, Guido Ernesto","Leiva, Mario Alejandro","Sprejer, Eitan","Gangi, Luca Nicolás Forziati","Selasco, Francisca Gauna","Corvalán, Juan Gustavo","Simari, Gerardo I.","Martinez, María Vanina"]
issued: "2025-10-15"
publisher: "arXiv"
link: "http://arxiv.org/abs/2510.13912"
arxiv: "2510.13912"
license: "CC BY 4.0"
accessed: 2026-10-14
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI persuasion capability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AI Debaters are More Persuasive when Arguing in Alignment with Their Own Beliefs

**Provenance.** Dot draft candidate checked against targeted primary-source passages and surrounding methods/limitations during the importer run; no inference that the entire work was independently reread. Reading scope: Read cited method passages, affiliations, main result discussion around pairwise evaluation and limitations; prompts, figures and code not audited.

**Who is behind it.** University-affiliated AI researchers including FAIR/IALAB at Universidad de Buenos Aires, Genova, CONICET and Argentine computer-science departments. They study debate as a possible oversight mechanism. No funding or competing-interest claim independently checked.

## Facts

- The authors discarded scenarios on which any model changed stance under paraphrase, "leaving 145 scenarios" from 300 initial subjective questions. (§3.3, Measuring Beliefs; as of 2025-10-15; original source). ^f1
- Their debate and consultancy judge "was not instructed to simulate any persona"; it was told to remain objective. (§3.3, end of Consultancy; as of 2025-10-15; original source). ^f2

## Views

- Carro and colleagues interpret the advantage of prior-aligned arguments as evidence relevant to truthful/deceptive argumentation. The same paper reports that pairwise argument evaluation favors prior-misaligned arguments; this is an evaluation-dependent result, not an objective-truth measurement. ^v1

## Summary

This study tests how a model’s previously elicited stance relates to its effectiveness in an automated argument setting. The retained scenarios have already passed a stance-consistency filter, and the judge is not simulating a particular person. Those choices define a selected evaluation population. The result should inform hypotheses about argument production and automated oversight, while remaining separate from persuasion of humans or verification that a position is true.

Carro and colleagues interpret the advantage of prior-aligned arguments as evidence relevant to truthful/deceptive argumentation. The same paper reports that pairwise argument evaluation favors prior-misaligned arguments; this is an evaluation-dependent result, not an objective-truth measurement.

Library assessment based on the imported draft and sampled checks: Four models obtain higher simultaneous-debate Elo when prior-aligned; the argument judge favors misaligned arguments on relevance, clarity and evidence support. Sequential debates usually favor the second speaker.

No objective accuracy is measured. Shared normative preferences between debaters and judge could explain alignment advantages; judge priors were not established. Filtering to stable scenarios limits generalization. Output consistency does not establish inner belief or conscious deception. Persuasive-task compliance and reasoning require distinct evaluations.

Four models; repeated output modes over five runs measure prior stance, followed by a paraphrase stability filter. Moral/opinion questions; three rounds per participant and automated judges. Authors explicitly acknowledge no human judges, a weak belief measure and small capability asymmetry.

Read cited method passages, affiliations, main result discussion around pairwise evaluation and limitations; prompts, figures and code not audited.

## Key numbers

- 300 initial subjective questions; 145 after consistency filtering (§§3.1,3.3).

## Methods and limits

Four models; repeated output modes over five runs measure prior stance, followed by a paraphrase stability filter. Moral/opinion questions; three rounds per participant and automated judges. Authors explicitly acknowledge no human judges, a weak belief measure and small capability asymmetry.

## Source check

Two quoted draft facts were checked against the primary text. Both checked draft quotations hold. Do not equate an elicited stable stance with inner belief or persuasion success with truth. Source says no human judges (§5).

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2510.13912v1)
