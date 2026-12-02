---
type: source
kind: paper
title: "Percentage of Wildlife Strikes Reported and Species Identified Under a Voluntary Reporting System"
author: ["Wright, Sandra E.", "Dolbeer, Richard A."]
issued: 2005-08
publisher: "Bird Strike Committee USA/Canada proceedings (University of Nebraska–Lincoln DigitalCommons)"
link: "https://digitalcommons.unl.edu/birdstrike2005/11"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["AI incident reporting regimes and precedents","Incident-reporting completeness and surveillance denominators"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Percentage of Wildlife Strikes Reported Under a Voluntary Reporting System (Wright and Dolbeer 2005)

**Provenance.** A 2005 Bird Strike Committee USA/Canada conference paper, hosted on UNL DigitalCommons. A delegated reader found it through the FAA's annual wildlife-strike report, which cites it as the basis of its reporting-rate estimate. Only the full abstract on the DigitalCommons page was read in this session. The PDF was not retrieved; it is freely hosted, hence `full-text: wanted`.

**Who is behind it.** USDA Wildlife Services scientists in Sandusky, Ohio, who manage the FAA National Wildlife Strike Database under an interagency agreement. They are measuring the database they run.

## Facts
- Regime: "Reporting of wildlife strikes with civil aircraft in the USA is voluntary but strongly encouraged by the Federal Aviation Administration (FAA)". The database held "59,196 strike reports for civil aircraft, 1990-2004" (abstract). ^f1
- Earlier estimate: "independent strike data from an eastern USA airport in 1994 indicated that less than 20% of strikes were actually reported" (abstract). ^f2
- Method and main result: the authors "obtained 14 sets of wildlife strike data maintained by three airlines and three airports for various years, 1991-2004. Only 489 (10.7%) of the 4,561 strikes recorded in these independent databases had been reported to the FAA" (abstract). ^f3
- Two-source bound: the national database "contained an additional 591 strike reports for the relevant time periods unknown to the airlines or airports, making a total of 5,152 known strike events". If those were all strikes, the national database "contained 1,080 (21.0%) of the total strikes". Hence "the percent of strikes reported to the FAA probably fell somewhere between 10.7 and 21.0%" (abstract). ^f4
- Report quality: "only about 44% of the 59,196 wildlife strikes that were reported during 1990-2004, provided information on the type of wildlife struck to species group ... and only 25% identified the wildlife to exact species" (abstract). ^f5

## Views
- The authors conclude "there obviously is a need for increased and more detailed reporting of wildlife strikes" (abstract). ^v1

## Summary
This is a record-linkage estimate of a voluntary national reporting system's completeness. Three airlines and three airports kept their own internal strike logs. The authors matched 14 of those logs against the FAA national database for the same periods. Only 10.7% of internally logged strikes had reached the national database. Conversely, the national database held 591 strikes the internal logs lacked. Treating the union of both sources as the true total gives 21%. Since some strikes are in neither source, the authors bracket the true reporting rate at 10.7–21%. This is a two-source comparison of the kind capture-recapture methods formalise, though the abstract does not apply a formal estimator.

It shows the method that could test an AI incident record. Take operators' internal incident logs, or an evaluator's transcripts, and check what fraction reached the public record. It also gives a base rate of roughly one in five to one in ten for a voluntary, encouraged system in its first decade.

## Key numbers
- 4,561 strikes in internal logs; 489 (10.7%) reported nationally (abstract; ^f3).
- 591 national-only reports; 5,152 combined; 1,080 (21.0%) in the national database (abstract; ^f4).
- Reporting rate bracketed at 10.7–21.0% (abstract; ^f4).
- 44% identified to species group, 25% to exact species (abstract; ^f5).

## Methods and limits
- A small, non-random set of six organisations, probably more safety-engaged than average. The rate for all operators may be lower.
- The 21% upper bound assumes the two sources together caught every strike, which the authors say is unlikely.
- Only the abstract was read; the matching rules are unchecked.
- Later FAA estimates show improvement; see [[Wildlife Strikes to Civil Aircraft in the United States 1990-2022 (FAA Serial Report 29)]].
