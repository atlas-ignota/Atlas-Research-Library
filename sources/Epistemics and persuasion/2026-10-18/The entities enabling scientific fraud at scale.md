---
type: "source"
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["Scientific publishing integrity and correction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "The entities enabling scientific fraud at scale are large, resilient, and growing rapidly"
author: ["Richardson, Reese A. K.","Hong, Spencer S.","Byrne, Jennifer A.","Stoeger, Thomas","Amaral, Luís A. Nunes"]
issued: "2025-08-04"
publisher: "Proceedings of the National Academy of Sciences"
link: "http://dx.doi.org/10.1073/pnas.2420092122"
doi: "10.1073/pnas.2420092122"
license: "https://creativecommons.org/licenses/by-nc-nd/4.0/"
tier: 1
---

# The entities enabling scientific fraud at scale are large, resilient, and growing rapidly

**Provenance.** Read the complete 11-page [published PDF in the authors' institutional archive](https://amaral.northwestern.edu/media/publication_pdfs/richardson-et-al-the-entities.pdf), found from the work named in this lane's question. Bibliography and retraction status checked with bib on 2026-10-18. Figures are read through their captions and accompanying narrative; no numerical values were inferred from plotted marks. Full text: The entities enabling scientific fraud at scale - Full text. The subsequent critique [[Reviewers are better equipped to detect fraud than editors]] and [[Inference in an information-restricted environment - Reply]] qualify the causal interpretation.

## Who is behind it
Northwestern researchers in network science, engineering and biology, with Jennifer Byrne of the University of Sydney and NSW Health Pathology, who studies publication integrity. Funding includes NIH, NSF, NHMRC, university fellowships and Moderna support for Richardson; the authors declare no competing interest (pp. 1, 10). Amaral reports having served as a PLOS ONE editor (p. 3 footnote). They interpret patterns as coordinated fraud and advocate independent integrity enforcement; they do not observe all underlying transactions or peer-review decisions.

## Facts
- The suspected-paper-mill corpus contains 32,786 unique articles: "this corpus of suspected paper mill products comprises 32,786 unique articles" (Materials and Methods, p. 3). Original aggregation of expert-curated corpora, including PPS tortured-phrase metadata downloaded 2024-03-21. It is a detected/suspected set, not a count of proven fabrications or a representative prevalence sample. ^f1
- The underlying retraction and comment records have different cutoffs: "downloaded on March 4, 2024" for 47,387 unique Retraction Watch records, and "comments made prior to February 1, 2024, on 105,325 articles bearing DOIs" from PubPeer (p. 2). Original linkage/analysis of those providers' records; not every retraction or comment establishes fraud. ^f2
- Within PLOS ONE, 45 flagged editors constituted 0.25% of editors and handled 1.3% of articles but 30.2% of retractions: "These individuals edited 1.3% of all articles published in PLOS ONE by 2024 but 30.2% of retracted articles" (p. 3). Original retrospective association, using Poisson-binomial tests and false-discovery-rate control at 0.05; PLOS metadata downloaded 2023-11-08. Editor author-identification coverage is incomplete. ^f3
- Image-sharing analysis covers 2,213 articles and 4,188 duplication links in 20 components: "only 34.1% have been retracted" (p. 5, Fig. 2 and accompanying text). Original analysis of PubPeer image-duplication reports available before 2024-02-01, linked to the March 2024 retraction snapshot; neither a survival estimate nor a general image-fraud prevalence. ^f4
- ARDA's advertised publication portfolio grew from 14 journals in January 2018 to 86 in March 2024, with 188 distinct journals over time: "growing from a list of only 14 journals in January 2018 to 86 journals in March 2024" (p. 6, Fig. 3). Original Wayback chronology and index linkage. Listing by a brokerage is not proof that every paper in a listed journal is fraudulent; deindexing is a journal-level action. ^f5
- Among suspected products linked to OpenAlex, 8,589 of 29,956 were retracted (28.7%): "Only 8,589 of the 29,956 suspected paper mill products in our corpus that have a corresponding record in OpenAlex have been retracted" (p. 9). Original cross-sectional linkage using the study's 2024 records; this denominator differs from all 32,786 suspected records. ^f6

## Views
- Richardson and colleagues interpret concentrated editing, image-sharing modules and changing brokerage journal portfolios as evidence for coordinated production and brokerage, including adaptation to deindexing (pp. 3–7). They acknowledge that commercial paper mills cannot always be distinguished from informal noncommercial peer networks (p. 10). ^v1
- Their fitted publication-year series imply doubling times of 1.5 years for detected suspected paper-mill products, 3.3 for retracted papers, 3.6 for PubPeer-commented papers and 15.0 for all publications (p. 7; Fig. 5, p. 9). These are trend estimates from selected detected corpora; the authors explicitly acknowledge that changing detection effort can create spurious growth. They are not direct measurements of the true annual fraud rate. ^v2
- The authors extrapolate that about 25% of suspected products will ever be retracted and about 10% will ever appear in a deindexed journal (p. 9; SI Fig. S23 cited but not independently read). These are model projections, not observed eventual outcomes. ^v3
- They recommend separating detection, investigation and sanctioning, removing conflicts of interest and funding detection beyond isolated volunteers (p. 9). They specifically warn that machine scientists and LLMs depend on a literature they cannot yet reliably separate into sound and fraudulent science (p. 10). ^v4

## Summary
This study links bibliographic databases, retractions, postpublication comments, handling-editor records, image-duplication reports and an advertised publication brokerage. Its main contribution is a view of relationships and adaptation across journals, rather than a global count of fabricated papers.

The PLOS ONE analysis finds that a small set of statistically flagged editors handled a disproportionate fraction of subsequently retracted articles. A separate image-sharing network contains large modules concentrated by publication date and publisher, consistent with batch production. Archived ARDA journal lists show changes around deindexing and an expanding portfolio, supporting the hypothesis that intermediaries move publication services across venues. Closely related RNA subfields have different retraction patterns, cautioning against a uniform prevalence assumption.

Across detected corpora, suspected products' publication-year counts grow faster than the overall literature. However, observed growth combines underlying production, discovery, reporting and database coverage. The authors explicitly allow that fraud may have been large for longer than detection suggests. Only 28.7% of OpenAlex-linked suspected products had been retracted at the study snapshot; this is a stock comparison, not the fraction retracted within a fixed time after a flag.

The paper supplies strong leads for examining networks and enforcement gaps. Its indicators do not independently establish each participant's intent or identify a causal editor contribution. The subsequent letter and reply make that limitation especially clear.

## Key numbers
- 32,786 suspected records; 29,956 with OpenAlex matches; 8,589 retracted, 28.7% of matched records (pp. 3, 9; f1/f6).
- 2,213 image-linked papers, 4,188 links, 20 components, 34.1% retracted (p. 5; f4).
- Fitted suspected-product doubling time 1.5 years; a detection-conditioned trend, not a population fraud incidence (pp. 7, 9; v2).

## Methods and limits
Retrospective observational linkage across different dated datasets. ORCIDs identify only 8.8% of named PLOS authors, leaving 39.8% of papers without an identifiable author (p. 2). Editor names are matched exactly, and tenure is right-censored at the last observed accepted paper. The image analysis excludes components under 30 articles and screens five random edges per retained component; it cannot represent all image problems. Specialty and detection biases restrict generalization. Main text read; supplementary analyses and underlying code/data were not rerun. Retractions, comments, tortured phrases, brokerage listing and journal deindexing remain distinct indicators.
