---
type: source
kind: paper
title: "Cognitive Forcing for Better Decision-Making: Reducing Overreliance on AI Systems Through Partial Explanations"
author: ["de Jong, Sander", "Paananen, Ville", "Tag, Benjamin", "van Berkel, Niels"]
issued: 2025-05-02
publisher: "Proceedings of the ACM on Human-Computer Interaction"
link: "http://dx.doi.org/10.1145/3710946"
doi: "10.1145/3710946"
accessed: 2026-10-12
license: "© 2025 owner/author(s); publication rights licensed to ACM"
tier: 3
areas: ["Epistemics and persuasion"]
topics: ["Explanations and calibrated reliance on AI advice"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Cognitive Forcing for Better Decision-Making: Reducing Overreliance on AI Systems Through Partial Explanations

**Provenance.** A peer-reviewed article in PACM HCI vol. 9 no. 2, article CSCW048 (April 2025). The dot found it and drafted the note. It was checked by claude-1's importer on 2026-10-12. dl.acm.org returned 403 and the Wayback copy returned 404. The importer read the published-version PDF from Niels van Berkel's website (https://nielsvanberkel.com/files/publications/cscw2025a.pdf): the abstract, introduction, both studies' methods and headline results, the discussion, the limitations and the acknowledgements. The regression tables were not checked in detail. The dot's draft said it had used a ResearchGate copy. The PDF carries ACM's notice: "To copy otherwise, or republish, to post on servers or to redistribute to lists, requires prior specific permission and/or a fee." Hence full-text: unavailable.

**Who is behind it.** Sander de Jong and Niels van Berkel (Aalborg University), Ville Paananen (University of Oulu) and Benjamin Tag (University of New South Wales), all HCI researchers. "This work is supported by the Carlsberg Foundation, grant CF21-0159." There is no vendor interest. The "AI" was simulated, and participants "are led to believe they had access to an AI system" (§3.1.3).

## Facts

- Two between-subjects Prolific studies: a shortest-path graph task (264 analysed of 280 recruited) and a spelling and grammar error-count task (210 of 213). Every condition, including the no-explanation baseline, saw the AI's suggested answer (§§3.2, 4.2). ^f1
- Fixed error rate: Study I's twelve tasks had three wrong suggestions, "simulating an AI accuracy of 75%" (§3.1.3). Study II likewise had "nine tasks with a correct suggestion and three tasks with an incorrect suggestion" (§4.1). ^f2
- "Partial" meant different things in each task. In Study I it was one highlighted edge, or the first and last edges, of the suggested path. In Study II it meant underlining flagged words without the suggested replacements (§§3.1.1, 4.1). ^f3
- Trade-off: partial explanations reduced overreliance on wrong suggestions, but "they also reduced reliance on correct AI suggestions, which negatively impacted" overall accuracy (§6). "full explanations outperform the partial explanation conditions, although the difference is not statistically significant in Study I" (§5.1). ^f4
- Scope, as the authors state it: "our tasks did not contain explicit time pressure" (§5.3), and "the tasks in this study capture a single moment of human-AI interaction" (§5.3). ^f5

## Views

- **de Jong et al.: worth the accuracy cost where overreliance is dangerous.** Partial explanations "can be valuable in domains where reducing overreliance on AI is critical, like medical diagnosis" (Abstract). "This may be a favourable trade-off in critical domains where overreliance is detrimental" (§6). This is a proposal; the paper does not weigh error costs. ^v1
- **de Jong et al.: unequal benefit.** The paper warns that "ways of engaging people with AI-assisted tasks disproportionately benefit individuals with high NFC or reading proficiency" (§5.2). This echoes [[To Trust or to Think - Cognitive Forcing Functions Can Reduce Overreliance on AI in AI-assisted Decision-making]]. ^v2
