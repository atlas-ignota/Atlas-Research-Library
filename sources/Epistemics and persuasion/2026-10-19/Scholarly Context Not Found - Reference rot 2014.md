---
type: "source"
kind: "paper"
title: "Scholarly Context Not Found: One in Five Articles Suffers from Reference Rot"
author: ["Klein, Martin","Van de Sompel, Herbert","Sanderson, Robert","Shankar, Harihar","Balakireva, Lyudmila","Zhou, Ke","Tobin, Richard"]
issued: "2014-12-26"
publisher: "PLoS ONE"
link: "https://doi.org/10.1371/journal.pone.0115253"
doi: "10.1371/journal.pone.0115253"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
bib: "verified"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Web reference rot and archival coverage"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Scholarly Context Not Found: One in Five Articles Suffers from Reference Rot

**Provenance.** Primary open-access paper found through Perma/Hiberlink citations. Read the publisher PDF's abstract, corpus construction, live/archive tests, results, extrapolation and discussion. Bibliography verified by DOI helper.

**Who is behind it.** Los Alamos National Laboratory library researchers and University of Edinburgh language-technology researchers. The Andrew W. Mellon Foundation funded Hiberlink; the paper says the funder had no role in design, analysis or publication. Authors develop preservation approaches related to the measured problem.

## Facts

- The work investigates more than one million references extracted from over 3.5 million initially collected articles spanning 1997–2012: "over one million references" (abstract p. 1). Filtering retained scholarly STM material and separated web-at-large resources from journal articles (pp. 6–10). Original corpus construction; initial article count is not the final analytical article denominator. ^f1
- Live-reference checks occurred in March 2014: "in the course of March 2014" (p. 11). Six archives were queried for temporally appropriate snapshots (p. 12), including Internet Archive, archive.is, Archive-It, British Library, UK National Archives and Iceland's national archive. Original live/archive measurements, not six independent studies. ^f2
- For article-level classification, a snapshot was considered representative within a selected ±14-day window around publication: "selected the 14 day delta" (p. 20). An article was infected if at least one reference was broken or lacked such a snapshot. Thus missing temporal evidence can qualify even when the live page still works. Original operational definition. ^f3
- The authors extrapolate around 20% affected among all STM articles from recent publication years 2009–2012: "one in five" (p. 25). Among articles containing web-at-large references, reported infection is 70–80% for 2005–2012 (p. 25). Original model-based extrapolation from the Elsevier corpus, not a measured fraction of all webpages or all scholarly PDFs. ^f4

## Views

- Klein and colleagues recommend proactive capture and references carrying original URL plus snapshot/date information, because replacing a URL with one archive's URL simply transfers dependence to that archive (pp. 33–35). ^v1

## Summary

This paper operationalizes the loss of a scholarly article's surrounding web context. Its corpora originate in arXiv, Elsevier and PubMed Central and cover 1997–2012. It excludes ordinary journal-article links from the web-at-large category and checks the remaining resources both on the live web and in archives. March 2014 live tests establish whether references still respond; archived snapshots provide evidence about what was present around publication.

The most important qualification is the paper's infection rule. One inaccessible reference is sufficient, but so is one missing representative snapshot within the selected fourteen-day window (p. 20; f3). The paper does not measure semantic drift directly. Its approximately one-in-five result is an extrapolation for recent STM publication years, using the Elsevier corpus because its publication growth resembles the broader field. Conditioning instead on articles that cite web-at-large resources raises the affected fraction to 70–80% (p. 25; f4). These are article-level risks under a specified rule, rather than percentages of links that have disappeared.

The archive search finds substantial gaps in close-in-time snapshots. Choosing one, fourteen or thirty days changes the availability of representative evidence. This sensitivity motivates workflows that intentionally capture cited resources at publication instead of relying on incidental crawling. The study also warns against discarding an original URL when linking to an archive: original URL and date enable recovery from alternative archives if one custodian fails.

## Key numbers

- Publication span 1997–2012; live checks March 2014; six archives (pp. 5, 11–12; f1–f2).
- Approximately 20% of all recent STM articles versus 70–80% of those with web-at-large references, under the ±14-day rule (pp. 20, 25; f3–f4).

## Methods and limits

- Extrapolation uses corpus-growth similarity and historical publication estimates; not a random census of worldwide scholarship.
- Lack of a close snapshot is not proof that the live content changed. The 2016 follow-up directly compares text but reuses the underlying reference set.
