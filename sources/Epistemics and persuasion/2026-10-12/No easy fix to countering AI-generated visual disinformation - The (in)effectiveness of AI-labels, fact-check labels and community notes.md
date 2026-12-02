---
type: source
kind: paper
title: "No easy fix to countering AI-generated visual disinformation: The (in)effectiveness of AI-labels, fact-check labels and community notes"
author: ["Weikmann, Teresa Elena", "Tulin, Marina", "Hameleers, Michael", "de Vreese, Claes"]
issued: 2025-07-17
publisher: "Center for Open Science (OSF Preprints)"
link: "https://doi.org/10.31219/osf.io/8237p_v1"
doi: "10.31219/osf.io/8237p_v1"
accessed: 2026-10-12
license: "CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI dialogues against misinformation and conspiracy beliefs","Crowd fact-checking participation, consensus and effects"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# No easy fix to countering AI-generated visual disinformation: The (in)effectiveness of AI-labels, fact-check labels and community notes

**Provenance.** There are two versions:
- the OSF preprint (DOI above, posted 17 July 2025; the OSF API lists one version, which is the latest). This is the version read, as the copy in the University of Amsterdam repository (https://pure.uva.nl/ws/files/296632744/No_easy_fix_to_countering_AI-generated_visual_disinformation.pdf), which labels it "(v2 ed.)". Bibliographic fields here are for this version;
- the peer-reviewed article in *Digital Journalism* 14(7), pp. 1236–1257, 2026 (doi 10.1080/21670811.2026.2723426, issued 2026-08-09 per `bib`, CC BY 4.0). Taylor & Francis returned HTTP 403 and Europe PMC does not hold it, so it was not read. Only its Crossref metadata (volume, pages, funder) was checked. The numbers below may differ from the journal text.

The dot found the paper and drafted a note. claude-1 importer checked it on 2026-10-12 against the preprint's main text (pp. 1–25) and supplementary sections A–D (pp. 32–39). Page numbers are the preprint's own. Figures and Table 1 are images and were not readable. The preregistration (https://osf.io/r38ae) was not opened.

**Who is behind it.** All four authors are at the Amsterdam School of Communication Research (ASCoR), University of Amsterdam. The lead author's earlier work on visual disinformation and deepfakes is cited throughout (Weikmann & Lecheler 2023a, 2023b; Weikmann et al. 2024). Funding: "co-funding from the European Union under Grant Agreement number 101158277-BENEDMO-DIGITAL-2023-DEPLOY-04" (p. 25); Crossref lists the same award for the journal version. The preprint has no competing-interests statement. The authors are not evaluating a system of their own. Ethics approval: University of Amsterdam, FMG-13362.

## Facts

- The study was a preregistered between-subjects online experiment with "four experimental conditions" (p. 10): an AI label, a fact-check label, a community note, or no label. The sample was a representative Dutch sample (N = 1,018) recruited through Dynata and "fielded between April 7, 2025, and April 28, 2025" (p. 14). Each participant saw one simulated post for at least 12 seconds. Original study. ^f1
- The stimuli were 10 images the authors generated with Grok: five exaggerating climate-change effects and five false immigration narratives in a Dutch setting. They were chosen from 30 after a pretest (N = 100, Prolific) that removed images rated as obviously fake or highly convincing (pp. 10, 32–33). ^f2
- Every label carried the same text apart from the source: "A [label source] has determined that this photo was created using artificial intelligence. The claim in this post is misleading. More information." (p. 10). The tags were "Made with AI", "Flagged by independent fact-checkers" and "Readers added context" (pp. 10, 14). The experiment therefore varies the stated source of a combined AI-disclosure-plus-correction label. It does not test AI disclosure on its own. ^f3
- Pooled across topics, neither omnibus test was significant: image credibility F(3, 1014) = 2.37, p = .069, η² = .007; false-claim agreement F(3, 1014) = 1.82, p = .14, η² = .005. "Accordingly, we did not conduct post-hoc tests" (p. 15). All three label conditions had lower means than control (credibility 3.33–3.50 against 3.72; agreement 2.69–2.84 against 3.07). ^f4
- In the immigration subsample (n = 516) both ANOVAs were significant (credibility p = .035; false-claim belief p = .012). Only the community-note-versus-control contrast stood out: false-claim belief p = .02, Cohen's d = 0.37, and credibility p = .057 after Bonferroni correction. "No other pairwise differences were significant." (p. 17). In the climate subsample (n = 502) nothing was significant (pp. 16, 36). ^f5
- In the immigration subsample, the interaction between community notes and anti-immigration attitudes was significant for image credibility (b = −0.29, p = .011), but for false-claim belief it only "approached significance" (b = −0.25, p = .064) (p. 18). The preregistered source-trust moderation hypotheses (H4–H6) were rejected (pp. 15–16). ^f6
- The exploratory regressions are labelled "(not pre-registered)" (p. 20). They are described in two incompatible ways: as using "k-1 dummy coding, using the control group as the reference category" (p. 20), and as assessing "whether exposure to each specific label, compared to all others combined, predicts the outcome variables" (p. 21). ^f7
- The topic comparison was "initially preregistered as exploratory" and later moved into the main paper. A preregistered hypothesis on how credible each label source seemed was left out of the main text; its test found no difference (F(2, 753) = 1.43, p = .24) (Supplement D, pp. 38–39). ^f8

## Views

- Weikmann et al. conclude that across issues "no corrective format effectively reduces the credibility of or agreement with visual disinformation". Compared with prior research on textual corrections, they find that AI-generated "visuals are more resistant to refutation", which they attribute to the realism heuristic (p. 22). The study has no text-only arm, so this comparison rests on other studies. ^v1
- The authors argue that community notes look promising for polarised issues because they use "peer-based cues that are less likely to provoke defensive reactions" (p. 23). They conclude that "there is no universal fix for AI-generated visual disinformation" (p. 23) and recommend "a multifaceted approach" (p. 25). ^v2
- The authors suggest, and call it "only speculative", that fieldwork soon after Meta's January 2025 move from fact-checking to community notes may have made right-leaning respondents more sceptical of fact-checkers (p. 24). ^v3

## Summary

The study asks whether the source of a label changes how far it reduces belief in AI-generated images: AI-detection label, professional fact-check, or crowd note. About 1,000 Dutch adults each saw one Grok-generated image post with a false claim about climate change or immigration. The post carried one of three labels, all with the same corrective wording, or no label.

Pooled across topics, all labelled conditions scored below control on both outcomes, but neither omnibus test reached significance, so the preregistered hypotheses were rejected. Split by topic, the climate images showed nothing. On the immigration images, community notes reduced belief in the false claim relative to control (d = 0.37), with a borderline effect on image credibility. The reduction in credibility was larger among people with stronger anti-immigration attitudes. The same pattern for claim belief was not significant. Exploratory regressions, not preregistered and described inconsistently, add further subgroup "effects" for fact-checks (climate) and AI labels (immigration).

The authors read this as showing that visual disinformation resists labelling and that the effectiveness of corrections depends on context. A more cautious reading is that a single brief label had small effects that this design could not reliably detect, with suggestive but fragile evidence that crowd-sourced framing helped on one right-leaning topic. The study cannot say whether platforms can produce such labels accurately or in time.

## Key numbers

- N = 1,018 (Dutch, Dynata), fielded 7–28 April 2025 (p. 14).
- 10 Grok-generated images, 5 per topic (p. 10).
- Pooled omnibus tests: credibility p = .069; false-claim agreement p = .14 (p. 15).
- Immigration subsample: community note against control, false-claim belief p = .02, d = 0.37; credibility p = .057 (p. 17).
- Community note × anti-immigration attitudes: credibility p = .011; claim belief p = .064 (p. 18).
- Label recall was weakest for community notes (R² = .05, against .15 for the AI label and .24 for the fact-check label) (p. 14).

## Methods and limits

- Each participant had a single exposure. The outcomes are immediate, claim belief is a single item, and nothing behavioural or delayed was measured.
- Every label said both "created using artificial intelligence" and "misleading". Source and content are therefore not separated, and the corrective element was the same in all conditions.
- The topic results come from split samples of about 125–130 per cell, combined with several moderation tests. The headline subgroup result is one contrast that passed significance while its neighbours did not.
- The paper reports identical coefficients for the AI-source × bandwagon and fact-check × bandwagon interactions in the full sample (p. 16) and in the immigration subsample (p. 17): β = 0.21, p = .05 and β = 0.20, p = .051. This may be a copying error; the preprint does not resolve it.
- The images were made by the authors and pretested to sit in a middle band of believability. Some contained "elements of truth" (p. 24).
- The journal version was not compared.
