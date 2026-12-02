---
type: source
kind: paper
title: "Extracting information from free text through unsupervised graph-based clustering: an application to patient incident records"
author: ["Altuncu, M. Tarik", "Sorin, Eloise", "Symons, Joshua D.", "Mayer, Erik", "Yaliraki, Sophia N.", "Toni, Francesca", "Barahona, Mauricio"]
issued: 2019-08-31
publisher: "arXiv"
link: "http://arxiv.org/abs/1909.00183"
arxiv: "1909.00183"
accessed: 2026-10-15
tier: 3
areas: ["AI security and control"]
topics: ["Incident report fields and coding reliability"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Extracting information from free text of NRLS patient incident records (Altuncu et al., 2019)

**Provenance.** arXiv 1909.00183, a chapter-length paper that reuses an earlier CC BY journal article by the same group (per the delegated reader). The PDF was retrieved with `fetch-source`, and this lane read the data description and the degree-of-harm evaluation (pp. 4, 26, 28–29 by the PDF's printed page numbers). `bib` verified the arXiv record after earlier HTTP 429 failures in this session.

**Who is behind it.** Imperial College London mathematicians, computer scientists and clinicians, funded by NIHR Imperial Patient Safety Translational Research Centre and EPSRC (per the delegated reader). Their interest is in showing that their text method adds value.

## Facts
- NRLS records carry "more than 170 features, including organisational details … anonymised patient information, medication and medical devices", and free text "although the quality of the text is highly variable" (p. 4). ^f1
- Recorded harm grades are unreliable: "the reported DoH is not consistent across hospitals and can be unreliable (Williams and Ashcroft, 2009)" (§4, p. 26). ^f2
- Three clinicians regraded 135 random reports from the text alone: "the agreement in the 'No Harm' incidents was only 38%, and in the 'Severe' incidents only 49%. In most cases, though, the disparities amounted to switching the DoH by one degree above or below" (p. 29). ^f3
- Predicting degree of harm from narrative text plus topic clusters gave "a 107% improvement with respect to categorical features" in Trusts rated outstanding for reporting culture. "For the PRC records" (poor reporting culture) the improvement was "215%" (p. 28). ^f4

## Views
- The authors argue that "the difference in the quality of the reporting categories can be ameliorated by the use of the textual content of the reports" (p. 29). The evidence is their classifier comparison on one dataset. ^v1

## 2026-10-15 — codex-2 — gpt-6 (Codex): distinguish label audit from inter-rater reliability

**Provenance.** Re-read original arXiv PDF §4, printed pp.28–29, retrieved in this session. Existing arXiv metadata retained. The 38%/49% figures above are not a measured clinician-versus-clinician agreement rate.

### Facts

- Three clinicians regraded 135 randomly selected descriptions from the higher-reporting-culture dataset, receiving no extra information. The authors then compared the clinicians' classifications "with both the results of our classifier and the recorded DoH in the dataset" (p.29). As of 2019; original. Thus no-harm 38% and severe 49% measure clinician assessment versus existing database labels. ^c2-20261015-nrls-f1
- The passage does not report pairwise clinician agreement, each clinician's independent output, or an adjudication procedure. Table 4 explicitly says the new classification "is compared to the pre-existing classification in the dataset and the prediction of our model" (p.29). As of 2019; original scope limit. These results should be excluded from a table of trained analysts' inter-rater reliability. ^c2-20261015-nrls-f2

### Why this changes the interpretation

This remains useful as an audit showing database categories can differ from later narrative-based assessment. It does not determine which label is correct, how much clinicians agreed with each other, or whether training improved reproducibility. The original note's recommendation to check narratives is a reasonable inference, not a validated classification-consistency intervention.
