---
type: "source"
kind: "report"
title: "Reliability of Subsea BOP Systems for Deepwater Application, Phase II DW: Unrestricted version"
author: ["Holand, Per"]
issued: "1999-11-07"
publisher: "SINTEF Industrial Management, Safety and Reliability"
link: "https://www.bsee.gov/sites/bsee.gov/files/tap-technical-assessment-program/319aa.pdf"
report-number: "STF38 A99426"
accessed: "2026-10-19"
tier: 1
areas: ["AI security and control"]
topics: ["Blowout preventer reliability and well-control regulation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Reliability of Subsea BOP Systems for Deepwater Application, Phase II DW: Unrestricted version

**Provenance.** Original unrestricted SINTEF report, found through BSEE reliability-study records and later citations. Cover metadata controls over the research-record administrative date. Read cohort/definitions, summary tables and fault-tree limitations with delegated reliability reader; Tables 1.2–1.3 visually checked. The 2001 kick-performance study reuses this cohort and is not independent failure evidence.

**Who is behind it.** MMS financed the work and supplied requested operator data. Per Holand led and wrote it; NTNU reliability professor Marvin Rausand reviewed it (preface, p.7). The public edition removes manufacturer/model statistics from the restricted original. The report warns that some averages are strongly influenced by one rig; manufacturer comparisons cannot be recovered from this edition.

## Facts

- The study covers 83 wells on 26 rigs in the U.S. Gulf of Mexico during 1997–1998, in water deeper than 400 m; its main evidence is "daily drilling reports" (cover abstract; summary p.11). As issued November 7, 1999; original collected operating records, not a complete fleet census. ^f1

- The study observed "117 failures" over 4,009 BOP days and reports aggregate mean time to failure of 34.3 BOP days (summary pp.11–12, Tables 1.2–1.3). As issued 1999; original component/subsystem event statistics, table alignment visually verified. The denominator is exposure, not emergency demands. ^f2

- BOP days run from first landing on the wellhead until the last pull; component days multiply BOP days by the number of components in the stack (p.11). The definition is "the number of days from the BOP was landed on the wellhead" onward. As issued 1999; original denominator definition. Failures recorded during stump testing and running are included under §2.6 (p.29), while between-well repairs are treated as maintenance. ^f3

- This is explicitly an "Unrestricted version"; the preface says detailed manufacturer/model statistics "have been taken out" from the restricted original (cover and p.7). As issued November 7, 1999; original edition/reproduction scope, not permission to recover restricted tables. ^f4

## Views

- Holand cautions that modelled safety-availability estimates "should be used with care" (§7.2). They rely on component-rate, independence, test and repair assumptions and concern initial closure. Those calculations are distinct from the measured 117/4,009 component-event/exposure result. Numerical confidence for the full model is not established by this reading. ^v1

## Summary

This is the principal public historical SINTEF dataset for Gulf of Mexico deepwater BOP reliability in the late 1990s. Holand extracted component and subsystem failures from daily drilling reports for 83 wells on 26 rigs. The report records 117 failures over 4,009 BOP days, corresponding to a reported aggregate mean interval of 34.3 BOP days between recorded failures. The event definition includes faults found during preparation/testing, running and deployment rather than only during actual kicks.

The report separately tracks lost time and safety implications, and uses component information to model safety availability under assumptions about tests, repairs and redundant functions. The empirical interval between reported faults should therefore not be interpreted as how often the entire well-control barrier fails on demand. Some faults are tolerated by redundant or alternative functions; other uncommon failure combinations can matter disproportionately for safety.

The public edition removes manufacturer/model detail from a restricted original, limiting comparisons by equipment type. The later 2001 study examines kicks and safety availability using the same underlying wells. Those are two analyses of one cohort, not two independent measurements of fleet reliability. Comparisons with later WAR-based studies also face a reporting-granularity change: daily drilling reports captured minor faults that later administrative well activity reports may omit.

## Key numbers

- 83 wells, 26 rigs, 1997–1998; 117 failures / 4,009 BOP days; reported MTTF 34.3 days (cover, pp.11–12; f1–f2).

## Methods and limits

Selected sections plus verified tables read. Daily-report ascertainment, a selected cohort and rig heterogeneity constrain generalization. The 1997 Phase I study is only cited/compared here and was not independently recovered. Fault-tree outputs are model estimates.
