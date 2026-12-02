---
type: source
kind: paper
title: "Lessons for Editors of AI Incidents from the AI Incident Database"
author: ["Paeth, Kevin", "Atherton, Daniel", "Pittaras, Nikiforos", "Frase, Heather", "McGregor, Sean"]
issued: 2025-04-11
publisher: "Proceedings of the AAAI Conference on Artificial Intelligence"
link: "http://dx.doi.org/10.1609/aaai.v39i28.35163"
doi: "10.1609/aaai.v39i28.35163"
arxiv: "2409.16425"
accessed: 2026-10-14
tier: 2
areas: ["AI security and control"]
topics: ["Public AI incident databases and coverage"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Lessons for Editors of AI Incidents from the AI Incident Database (Paeth et al 2025)

**Provenance.** Published in *Proceedings of the AAAI Conference on Artificial Intelligence* 39(28) (DOI above; open access at AAAI). The version read in this session is the arXiv preprint 2409.16425v1 (24 September 2024), retrieved with `fetch-source`. The introduction, related work and the four editing challenges were read. A delegated reader found it.

**Who is behind it.** The AIID's own editors and leadership, from UL Research Institutes, the Responsible AI Collaborative, Georgetown and Veraitech. Heather Frase co-led the CSET AI Harm Taxonomy. This is insiders reflecting on their own practice, with no independent measurement.

## Facts
- Size at writing: "Currently there are over 750 distinct AI incidents detailed by more than 3000 indexed third-party reports" (The AI Incident Database). The acknowledgments credit "96 (and counting) named submitters ... submitting the reports of 3,300+ on AI incidents across 1,200 different source domains". As of late 2024. ^f1
- Sourcing: "the AIID relies primarily on 'open source' incident information to identify incidents (i.e. that which is publicly available, such as third-party media reports, legal allegations, and other public disclosures)" (Epistemic Uncertainty). ^f2
- The other databases: the OECD AIM and the AIAAIC repository "both of which index similar public reports of incidents albeit by different methodologies or tools" (Reporting and Monitoring Projects). ^f3
- Definitions used: an AI incident is "an alleged harm or near harm event to people, property, or the environment where an AI system is implicated", and an AI issue is "an alleged harm or near harm by an AI system that has yet to occur or be detected". The authors plan to harmonise AIID "issues" with OECD "hazards" (Actual harm vs. potential harm). ^f4
- Taxonomy coverage: "214 incidents in the AIID contain classifications in the CSET AI Harm Taxonomy" and "188 incidents ... in the GMF taxonomy" (The AI Incident Database). ^f5
- Developers' records can be lost: operational information "such as device logs of system inputs/outputs ... may not sufficiently monitor the system or be maliciously destroyed or corrupted". The authors conclude "even under a mandatory reporting regime, an AI incident reporting system will grapple with missing information to some extent" (Epistemic Uncertainty). ^f6

## Views
- On widely deployed systems: "AI incident reporting systems require a strategy to handle multiplicity of incidents, especially if the system has a mandate to record every instance of harm (as opposed to being selective)". The authors propose "AI incident variants" for this (Multiplicity). ^v1
- They argue that uncertainty "should not deter AI incident reporting practices – just as similar uncertainty has not stopped aviation or cybersecurity incident reporting" (Epistemic Uncertainty). ^v2

## Summary
The AIID's editors describe four recurring problems in turning public reports into incident records. Temporal ambiguity: when does a harm like the Dutch childcare benefits scandal start or end? Multiplicity: the same system fails many people the same way. Aggregate and societal harms: no single victim is identifiable. Epistemic uncertainty: key facts are unavailable to an outside cataloguer and sometimes even to the developer, whose logs may be incomplete or destroyed. The paper does not measure coverage. Its value for completeness questions is that the editors acknowledge that the database is built from open-source reports by a small community. A database that does not try to record "every instance of harm" is selective by design. And missing information will persist even under mandatory reporting, because some of it is lost at the source.

## Key numbers
- 750+ incidents, 3,000+ reports (preprint); 96 named submitters, 1,200 source domains (Acknowledgments; ^f1).
- 214 CSET-classified and 188 GMF-classified incidents (^f5).

## Methods and limits
- A qualitative editorial review by the database's operators, with no coverage estimate and no external audit.
- The figures are as of the September 2024 preprint; the AAAI version may differ.
