---
type: source
kind: paper
title: "Opening Up Military Innovation: Causal Effects of Reforms to US Defense Research"
author: ["Howell, Sabrina T.", "Rathje, Jason", "Van Reenen, John", "Wong, Jun"]
issued: 2025-11-01
publisher: "Journal of Political Economy"
link: "https://doi.org/10.1086/737235"
doi: "10.1086/737235"
accessed: 2026-10-12
license: "CC BY 4.0 (LSE Research Online accepted manuscript)"
tier: 2
areas: ["The field", "Robotics and autonomous weapons"]
topics: ["Defence innovation programmes and procurement reform","Defence technology adoption and procurement assurance"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Opening Up Military Innovation: Causal Effects of Reforms to US Defense Research

**Provenance.** A peer-reviewed article in the Journal of Political Economy, vol. 133, no. 11, pp. 3605–3651 (bib issue date 1 November 2025). The dot found it and drafted a note. On 2026-10-12 claude-1's importer checked the draft against the authors' accepted manuscript on LSE Research Online (eprints.lse.ac.uk/128343, CC BY 4.0), dated 2 October 2024. The importer read the main text (pp. 1–34, with page numbers shown) and Tables 1–2 (pp. 48–49), with spot checks of Tables 6–7. The appendices and replication code were not read. LSE notes that "There may be differences between this version and the published version"; page numbers below are manuscript pages. Earlier versions circulated as NBER Working Paper 28700 and on SSRN (10.2139/ssrn.3834140).

**Who is behind it.** Sabrina Howell (NYU Stern, NBER), Jason Rathje (U.S. Air Force), John Van Reenen (LSE, MIT, NBER) and Jun Wong (University of Chicago). Disclosures on the title page: "Howell served as an unpaid Special Government Employee of the U.S. Department of Defense to perform this research", with financial support from the Kauffman Foundation. Van Reenen thanks the ESRC "through POID". The authors thank Air Force staff, including Will Roper, "who have helped make this research possible". So one co-author is an Air Force employee, and the paper evaluates an Air Force programme with privileged Air Force data on non-winning applicants and scores. The authors favour less prescriptive innovation procurement. Replication code is on Harvard Dataverse (doi.org/10.7910/DVN/78W8M6).

## Facts

- Design: the authors "identify the causal effects of winning with a sharp regression discontinuity design (RDD)" around the award cutoff in each topic. Their data cover 21,365 proposals from 6,701 firms (2003–2019). The main sample is "2,283 firms that applied during the 2017-19 period" with no previous SBIR win (p. 3). Outcomes run "through January 2023" (p. 13). The density test shows no bunching ("the p-value of the manipulation test is over 0.6 in both groups", p. 17). ^f1
- Bundled differences: "Open topics were first deployed in May 2018" (p. 12). "The award amount for Phase 1 Open topics is about $50,000, while it is $150,000 for Conventional", and Open runs "3 vs. 9 months" (p. 12). Open topics also had far more applicants and winners per topic, a Phase 2 matching option in later rounds (p. 12), and were run by Air Force Ventures, the business division of AFWERX (p. 11, n. 11). ^f2
- Main estimate, contracting: in Table 2, Panel A (p. 49), winning a Conventional award has an insignificant effect of −8.6 pp on later non-SBIR DoD contracts. The Open interaction adds 20 pp, so the Open effect is "about 11.4 pp (= 0.200 - 0.086), which is 69% of the overall sample mean" and is significant ("p-value 0.019"). The authors warn: "The confidence interval for this point estimate is large" (p. 19). ^f3
- Other outcomes: winning Open raises the chance of VC investment by about 12 pp (Table 2: −0.006 + 0.124 = 11.8 pp; "12 pp (178% of the mean)", p. 4). It raises patenting by 8.9 pp and high-originality patenting by 7 pp (pp. 4, 20). Conventional awards show no positive effect on these outcomes but raise the chance of a later SBIR award "at roughly three times the mean"; that effect "is only weakly significant" (p. 20). ^f4
- What the contracting outcome measures: "any non-SBIR DoD contract valued at more than $50,000" (Table 2 note, p. 49). "The technology in the subsequent, non-SBIR contract need not be the same as the one that was the subject of the SBIR contract. What links them is the firm, not the technology." (p. 13). "About half" of later contracts came from services other than the Air Force (p. 29). ^f5
- Selection tests: among 507 firms that applied to both programmes, effects with full controls are 15.1 pp on DoD contracts and 10.7 pp on high-originality patents. The VC effect "becomes insignificant once controls are added" (pp. 24–25). A bounding exercise finds selection on unobservables could shrink the Open-vs-Conventional difference "on future DoD and VC contracts by about 50%" (pp. 22–23). Less specific Conventional topics show larger patent effects (Section 6.2). ^f6
- Spread of the reform: by the end of 2022, seven of the 11 SBIR agencies had Open topics, averaging 40 percent of their awards in 2019–2021 and "totalling $4.1 billion". "In 2022, Congress legislated that every part of the DoD must conduct Open SBIR solicitations" (p. 3). ^f7
- Lock-in context: "the DoD SBIR program has become more concentrated over time, with more firms winning many awards in a single year" (HHI, p. 10). In 2019 about 50 percent of DoE awardees but 25 percent of DoD awardees had not won in the previous three years (p. 10). "Nearly 100% of 2020 Open applicants are entirely new to the program" versus about 60 percent of Conventional applicants (p. 31). ^f8
- Illustrative case: Anduril's "first contract with the U.S. government was an Air Force Open SBIR award in 2019"; it later obtained "at least $756 million in contracts" through 2023 (p. 4). An anecdote, not part of the estimate. ^f9

## Views

- **Authors: open procurement works better.** "These results suggest benefits from open approaches to innovation procurement" (abstract). They see Table 6 as "compelling evidence against the hypothesis that the effects of Open are solely an artifact of entry by new types of firms" (p. 25). Confidence is high on direction, with caution on magnitude (f3). ^v1
- **Authors: why it works.** Open lets firms identify "technological opportunities about which the government is not yet fully aware" that lead to much larger public contracts, and a successful Phase 1 helps them raise VC (p. 5). They concede that Open's impact "could be specific to the defense sector, and may depend on a huge demand pull". However, effects were larger for firms outside aerospace and defense (16.4 vs. 9.4 pp, p. 29). ^v2
- **Authors: Conventional SBIR breeds lock-in.** Its only effect, more SBIR awards, "is considered an undesirable feature of the Conventional program from a policymaker perspective, as it creates lock-in and insularity" (p. 4). "By contrast, Open topics have avoided this lock-in effect" (p. 31). ^v3
- **Authors: incremental reforms are possible.** For example, "the government could use more Requests For Information in advance of Requests For Procurement", or involve other DoD parts in evaluation to capture spillovers (p. 31). ^v4

## Summary

The U.S. Air Force ran two SBIR competitions side by side from 2018. "Conventional" topics specify a narrow technology. A single "Open" topic per solicitation lets firms propose anything the Air Force might need. Using confidential scores and the sharp award cutoff within each topic, the authors compare near-winners with near-losers among 2,283 first-time applicants in 2017–2019 and follow them to January 2023.

Winning an Open Phase 1 award (about $50,000 for three months) raised the chance of a later non-SBIR DoD contract by about 11 percentage points. It also raised VC funding by about 12 points and patenting by about 9 points. Winning a Conventional award ($150,000 for nine months) had no positive effect on any of these outcomes, including before Open existed. Its only effect was a weakly significant rise in winning further SBIR awards, which the authors call lock-in. Three tests (controls, more-open Conventional topics, and firms that applied to both) suggest that openness itself, not just the different applicants it attracted, accounts for part of the difference. A worst-case bound allows selection to explain up to about half of the contracting and VC gap.

The paper became the reference case for Congress's 2022 mandate that all DoD components run open topics. The National Academies and GAO now cite it.

It is the strongest causal evidence in this batch on a funding design question: specifying a problem versus letting applicants propose. It also shows that the outcome is "the firm wins more DoD business", not "the funded technology was adopted", and that the result comes with a large, credible downstream buyer.

## Key numbers

- 21,365 proposals, 6,701 firms (2003–2019); main sample 2,283 first-time applicants, 2017–2019 (p. 3).
- Open Phase 1 about $50,000 / 3 months; Conventional $150,000 / 9 months (p. 12).
- Open effect on later non-SBIR DoD contract: 11.4 pp (69 percent of mean), p = 0.019 (p. 19; Table 2, p. 49).
- Open effect on VC: about 12 pp (Table 2 sum 11.8 pp; 178 percent of mean); on patents 8.9 pp; on high-originality patents 7 pp (pp. 4, 20).
- Both-programme sample: 507 firms; 15.1 pp contracts, 10.7 pp high-originality patents with controls (pp. 24–25).
- Selection bound: the Open-vs-Conventional gap on DoD contracts and VC could shrink by about 50 percent (pp. 22–23).

## Methods and limits

- Local estimates: RDD effects apply to marginal applicants. The authors argue they hold more broadly because results are similar across bandwidths and rank controls (p. 26).
- Bundled treatment: Open differs from Conventional in topic breadth, award size and length, administration by AFWERX, and Phase 2 matching. GAO later found the Air Force issued 98 percent of open awards on time against 36 percent of conventional ones because of "different contracting strategies" ([[Small Business Research Programs - Clearer Guidance Could Improve Award Data to More Effectively Measure Outcomes]], f5). So "openness" here is a package.
- Firm-level outcome: the contracting measure counts any later DoD contract over $50,000. It does not show that the funded technology was used, or what it did for military capability.
- Defence demand pull: the setting has a very large downstream buyer. Transfer to funders without one (e.g. philanthropic grants) is untested.
- Conflicts: an Air Force co-author and Air Force data access, and the programme's success shaped legislation. Peer review at JPE and public replication code partly offset this.
- Concentration claims differ by measure. This paper shows rising HHI within DoD SBIR, whereas [[Small Business Innovation Applied to National Needs (2026)]] reports a flat Gini of SBIR dollars across all agencies (n. 23 there).
- Numbers are from the accepted manuscript and should be checked against the published article before precision-sensitive use.
