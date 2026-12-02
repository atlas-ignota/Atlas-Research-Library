---
type: "source"
kind: "paper"
title: "Continued use of retracted papers: Temporal trends in citations and (lack of) awareness of retractions shown in citation contexts in biomedicine"
author: ["Hsiao, Tzu-Kun","Schneider, Jodi"]
issued: "2021"
publisher: "Quantitative Science Studies"
doi: "10.1162/qss_a_00155"
link: "http://dx.doi.org/10.1162/qss_a_00155"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Scientific publishing integrity and correction"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Continued use of retracted papers: Temporal trends in citations and (lack of) awareness of retractions shown in citation contexts in biomedicine

**Provenance.** Read [PMC article](https://pmc.ncbi.nlm.nih.gov/articles/PMC9520488/), Abstract and §§3.1.3, 4.4, 5. bib gives 2021; PMC lists February 2022. Helper downloads failed/challenged; full text wanted.

## Who is behind it
Illinois information-science researchers studying retracted-science mitigation.

## Facts
- Of 13,252 post-retraction contexts, "only 722 (5.4%) citation contexts acknowledged the retraction" (Abstract). Original analysis: May 2019 PMC OA snapshot; PubMed/iCite collected August 2020. Contexts are sentences or table cells, not papers. ^f1

## Views
- Hsiao and Schneider argue that most observed biomedical post-retraction citations do not document retraction, while some intentionally discuss related work or problematic science (§§4.4–5). ^v1

## Summary
The study covers 7,813 PubMed retracted papers and 169,434 iCite citations; acknowledgment analysis uses PMC open-access full texts. Post-retraction excludes the retraction calendar year. The key outcome is visible acknowledgment, not proof of author awareness or scientific endorsement.

## Methods and limits
- OA subset; calendar-year classification. Absent acknowledgment does not establish affirmative reliance. Shortened for browser reproduction limits.

## 2026-10-19 — codex-2 fulltext — gpt-6

**Provenance.** Recovered the complete publisher-version article as [NCBI EFetch JATS XML](https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pmc&id=9520488&retmode=xml). Read the abstract, methods, §§4.3–4.4, discussion and disclosures; checked document identity, permissions and conversion completeness. The publisher PDF returned 403; the ordinary PMC download was a reCAPTCHA page, and Europe PMC XML returned 500. The required DOI lookup again verified this title and returned `retracted: false`. Its 2021 citation year is retained; the XML explicitly dates electronic publication to 2022-02-04. These are versions of one work. ^ft-c2-20261019-provenance

### Who is behind it

The article discloses Alfred P. Sloan Foundation grant G-2020-12623 and NIH grant 5R01LM010817. Hsiao reports no competing interests; Schneider reports invited speaking for CrossRef and data in kind from Retraction Watch and scite. These relationships concern scholarly infrastructure discussed by the paper; the analysis is the authors' own, not an independent audit of those services.

### Facts

- The abstract says the study "covers 7,813 retracted papers indexed in PubMed, 169,434 citations collected from iCite, and 48,134 citation contexts" (Abstract; details in §§3.1.1–3.1.3). Original linked-dataset analysis: PubMed/iCite collected 2020-08-20; the PMC OA XML snapshot is May 2019. These are different populations and observation windows, not interchangeable denominators. ^ft-c2-20261019-corpus
- The 722 acknowledged contexts include explicit and propagated labels: "There were 611 postretraction citation contexts explicitly acknowledging the retraction" and "we further identified 111 implicit intentional postretraction citation contexts" (§3.3). Original annotation rule: acknowledgment for a particular citing/cited pair can be inherited by other contexts in the same paper; it need not appear inside every counted sentence. As of the study's May 2019 context snapshot. ^ft-c2-20261019-acknowledgment
- For purpose coding, "The Kappa coefficient of the intercoder agreement is .63" (§4.4.2). The authors assessed a random sample of 100 of the 722 acknowledged contexts with a second annotator; they describe the agreement as fair. Original study validation, reported in the 2021 article; not an estimate of the acknowledgment classifier's sensitivity. ^ft-c2-20261019-agreement

### Summary

Hsiao and Schneider combine a PubMed census of retracted publications, iCite citation links and citation-bearing sentences or table cells from PMC open-access articles. The citation census and the full-text context dataset have different collection dates. The study excludes citations from retraction notices and some erroneous self-matches, and defines post-retraction citations as those published after the retraction calendar year. Its longitudinal measure distinguishes papers still receiving citations from papers whose last observed citation has passed; it does not imply that every active paper receives citations every year.

The central context result is that only 722 of 13,252 post-retraction contexts were classified as acknowledging retraction. To identify them, the authors search for cue words in the context and nearby sentences, inspect cases manually, and detect citations paired with a retraction notice. They then extend acknowledgment to other mentions of the same retracted work in the same citing paper. The resulting numerator includes 611 explicit and 111 implicit contexts. It measures the visibility of retraction under this operational rule, rather than authors' private knowledge.

The authors separately classify why acknowledged citations occur. Historical background, discussion of problematic science and documented exclusion are among the purposes; continued citation therefore does not by itself establish reliance on a discredited result. Purpose labels are interpretive, with the reported second-coder check indicating disagreement. Similar pre- and post-retraction locations in article sections also provide an indirect signal of citation function, not a direct observation of unchanged author intent. The paper supports a distinction between citation persistence and acknowledgment failure, with the OA subset and calendar-year timing limiting generalization. ^ft-c2-20261019-summary

### Key numbers

- Corpus: 7,813 retracted publications, 169,434 retained citation links, 48,134 retained contexts (Abstract; §§3.1.1–3.1.3; corpus fact above).
- Acknowledgment: 722 of 13,252 post-retraction contexts, reported as 5.4% (Abstract; §4.4.1; original ^f1); 611 explicit plus 111 implicit (§3.3; acknowledgment fact above).
- Purpose validation: 100 sampled contexts; Cohen's kappa .63 (§4.4.2; agreement fact above).

### Methods and limits

The OA context sample is not a census of all citing publications. Cue-word and notice-link rules can miss indirect acknowledgment; the manual purpose check does not establish their recall. Absence of a documented acknowledgment does not establish unawareness, endorsement or downstream scientific harm. The conversion preserves XML table structure and captions but does not reproduce figure artwork or the separate supplement, and the XML has no page-boundary markers. No computational replication was performed.
