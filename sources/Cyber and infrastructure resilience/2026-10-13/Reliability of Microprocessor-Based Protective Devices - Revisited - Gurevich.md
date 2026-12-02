---
type: source
kind: paper
title: "Reliability of Microprocessor-Based Protective Devices—Revisited"
author: ["Gurevich, Vladimir"]
issued: 2009
publisher: "Journal of Electrical Engineering 60(5), 2009; six-page manuscript"
link: "https://pdfs.semanticscholar.org/9b44/66481a04a1d8502e9d214cd9a874abbaed85.pdf"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Protective relay reliability and maintenance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Reliability of Microprocessor-Based Protective Devices—Revisited

**Provenance.** Original 2009 manuscript mirror (pp.1–6), read by utility reader and parent. The 2026-10-13 pass downloaded and read the six-page manuscript and checked [author bibliography](https://gurevich-publications.com/publ_list_engl.pdf), item26, confirming Journal of Electrical Engineering 60(5), 2009. The manuscript displays pages1–6; final pagination 295–300 was not verified and is not asserted in the frontmatter. The substantially overlapping 2011 journal version's DOI was verified separately below; it does not change the 2009 edition's date.

**Who is behind it.** Israel Electric Corporation Central Electric Laboratory engineer; strong advocacy against digital-relay reliability claims. No funding disclosed.

## Facts
- Anonymized 2007–2008 utility data: EM 2,312 devices, 1/4 failures; static 2,745, 8/8; digital 3,787, 43/51. Mean yearly percentages 0.11%, 0.29%, 1.24% (Table 1, manuscript p. 3). Original author analysis: "Average relative yearly failures". ^f1
- Owner withheld: "from ethical reasons we do not publish the name of this company" (§4, manuscript p. 4). Original disclosure, 2009; utility records not independently recovered. ^f2

## Views
- Gurevich infers digital hardware is less reliable and argues function concentration raises consequences (§§4–5); no uncertainty interval. ^v1

## Summary
This is direct contrary evidence to broad claims that numerical relays always have lower observed hardware failure rates. It has technology-specific device counts, which many incident summaries lack. Its anonymity and incomplete collection methods nevertheless prevent independent validation or a controlled comparison.

**Library interpretation:** the right response is to retain the result with its conditions, rather than choose a universal technology ranking from a single study. An observed fleet can combine different models, ages, operating duties and detection practices. Surviving older equipment can also be a selected population after earlier failures and replacements. Those are possible explanations to investigate, not a demonstrated correction to these figures.

The denominator is more useful than a percentage of all misoperations, but a static device count still does not reveal every installation, removal or period out of service across two years. Comparable definitions of failure and comparable surveillance are necessary before treating the ratio as a causal technology effect. They are particularly important when digital diagnostics expose faults before an operating incident.

For the mandate, this evidence argues for model-specific measurements of the actual retained or added layer. It does not establish that every legacy implementation is superior, nor does it negate the possibility of a modern device with good availability. The decision should combine ordinary protective performance with independence under the attack assumptions, and report the two results separately.

## Key numbers
- Digital/EM ratio 11.3 in Table 1; not a national estimate.

## Methods and limits
- Two-year anonymous fleet; age/model/detection confounding. Table 3's 5% digital rate repeats Heising/Patterson (1989), whose original was not read; it is not this fleet's measured 1.24%.

## Later-version bibliography

The helper for DOI `10.15588/1607-6761-2011-2-8` returned the following on 2026-10-13. These fields describe the later edition; its full text was not read in this pass. The 2009 edition above remains `bib: page` because no identifier for that edition was located.

```yaml
title: "RELIABILITY OF MICROPROCESSOR-BASED PROTECTIVE DEVICES – REVISITED"
author: ["Gurevich, V. I."]
issued: 2011-12-22
publisher: "Electrical Engineering and Power Engineering"
doi: "10.15588/1607-6761-2011-2-8"
link: "http://dx.doi.org/10.15588/1607-6761-2011-2-8"
csl-type: journal-article
oa-url: "http://ee.zntu.edu.ua/article/download/90639/86545"
oa-version: "publishedVersion"
retracted: false
bib: verified
```

