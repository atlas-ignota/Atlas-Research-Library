---
type: "source"
kind: "paper"
title: "An Empirical Study of the Effectiveness of \"Forcing\" Diversity Based on a Large Population of Diverse Programs"
author: ["Popov, Peter","Stankovic, Vladimir","Strigini, Lorenzo"]
issued: 2012
publisher: "2012 IEEE 23rd International Symposium on Software Reliability Engineering"
link: "http://dx.doi.org/10.1109/ISSRE.2012.27"
doi: "10.1109/issre.2012.27"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Diverse AI monitors and common-cause failure"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Forcing diversity in a large population of diverse programs

## Provenance
Read the [City repository paper](https://openaccess.city.ac.uk/id/eprint/1915/1/An%20Empirical%20Study%20of%20the%20Effectiveness%20of.pdf), found forward from the classic models. Bib verified the November 2012 conference work; encoded quotation marks in its title were normalized. Repository calls the edition unspecified/submitted and warns it may differ from the final paper. Reuses and extends van der Meulen's earlier dataset/tools, so is not independent replication of every underlying submission.

## Who is behind it
Peter Popov, Vladimir Stankovic and Lorenzo Strigini, Centre for Software Reliability, City University London. Domain researchers testing their own and others' engineering recommendations. Data came from the public UVa Online Judge; submitters self-selected and were not certified safety-software teams.

## Facts
- After selection, the two reported problem pools contained “4,290” and “15,463” programs (§III.B). The first problem was exhaustively tested on 99 possible inputs; the second used 5,000 tests. As of 2012; original reanalysis of Online Judge submissions. ^f1
- Both language difference and structure-proxy difference sometimes helped, but combined decisions could produce “worse systems than with just one DSD” (§V). As of 2012; original pairwise score analysis, where a two-channel system fails when both programs fail on a demand. ^f2

## Views
- Popov and colleagues reject a universal more-diversity-is-better rule. They recommend direct evidence for the particular system because benefits depend on remaining faults and the chosen methods (§V); no fixed reliability credit is defended. ^v1

## Summary
The paper tests specific ways to force diversity rather than asking only whether separately written versions can help. Programs were divided by programming language and by Halstead-volume/cyclomatic-complexity categories, then combined into simulated two-channel systems. The authors varied average component quality by changing the representation of observed failure-score classes.

Some combinations achieved much larger gains than uncontrolled pairing. Others were worse than applying a single diversity criterion. Which language or structure combination worked best varied by problem and by component-quality range. Differences in code metrics were a proxy for different internal approaches, not a verified classification of algorithms.

The finding complements the 1986 and 1990 experiments: dependence does not make diversity useless, but superficial distance does not establish complementarity. This matters when selecting monitors by vendor, architecture, prompt or training procedure. The needed outcome is a lower joint miss probability on relevant hazards, with component quality and operational conditions held in view.

## Key numbers
- 4,290 selected Factors and Factorials programs, 99 exhaustive demands; 15,463 selected 3n+1 programs, 5,000 demands (§III.B; f1).
- Four language categories: C, C++, Java and Pascal (§III.A/C). No universal joint-failure multiplier.

## Methods and limits
- Observational selection from self-selected contest submissions, one first non-completely-wrong submission per author/problem, exclusions for immediate crash or persistent timeout; pairing is simulated, not randomized industrial development.
- Stateless simple problems; code metrics proxy structure; differing wrong answers counted alike; quality variation partly simulated. Results show possible variability, not numerical forecasts for certified systems.
