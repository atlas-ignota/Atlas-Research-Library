---
type: source
kind: report
title: "ECB guide on outsourcing cloud services to cloud service providers."
author: ["European Central Bank."]
issued: 2025
publisher: "Publications Office"
link: "https://data.europa.eu/doi/10.2866/3638533"
doi: "10.2866/3638533"
accessed: 2026-10-16
license: "Reproduction for educational and non-commercial purposes is permitted provided that the source is acknowledged."
tier: 1
areas: ["AI security and control"]
topics: ["Third-party service exits and continuity of customer state"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# ECB guide on outsourcing cloud services to cloud service providers.

**Provenance.** Read the official [July 2025 PDF](https://www.bankingsupervision.europa.eu/ecb/pub/pdf/ssm.supervisory_guides202507.en.pdf), particularly §§1.1–1.2 and 2.4, on 2026-10-16. DOI helper verified this work; frontmatter follows its title/author/year/publisher fields. [Release page](https://www.bankingsupervision.europa.eu/press/pr/date/2025/html/ssm.pr250716~c0401b1b6b.en.html) dates publication 16 July 2025. The 2024 consultation draft is an earlier version, not the final guidance.

**Who is behind it.** ECB Banking Supervision, drawing on ongoing/on-site supervision and industry dialogue. It explicitly distinguishes interpretation of existing law from illustrative observed good practices; it is not a new binding regulation. Reproduction permission is stated on p. 19.

## Facts

- The guide "does not lay down legally binding requirements, practices, or rules" (§1.1, p. 2), and describes observed good practice from supervision. As of final guide read 2026-10-16; original statement of status. ^f1
- A non-cloud supplier reliant on cloud underpinning critical/important functions falls under the same expectations (§1.2, p. 4: "the same supervisory expectations apply"). Same as-of date; original ECB interpretation. ^f2
- Exit strategies should exist "before those systems go live" (§2.4, p. 13), with roles, costs and time matching contractual transition. §2.4.2 distinguishes short-term continuity measures from long-term exit. Same as-of date; original supervisory expectations, drawing on [DORA](https://eur-lex.europa.eu/eli/reg/2022/2554/oj/eng) Article 28(8). ^f3
- For plan testing, the recommended minimum includes "an in-depth desktop review" and staff walkthrough; the ECB also recommends periodically testing "the most critical steps in the migration process" and independent feasibility review (§2.4.3, p. 15). Same as-of date; original good-practice recommendations. ^f4
- Where moving to another supplier, firms should maintain "a list of qualified alternative service providers" and estimate transition time through technical analysis (§2.4.2, p. 15). Same as-of date; original recommendation. ^f5

## Views

- The ECB recommends minimising vendor lock-in through attention to portability, staff competence, data volume, application complexity and realistic timing. Its reasoning is that a contract termination without prepared migration creates substantial operational risk (§2.4, pp. 13–15); no empirical probability of success is supplied. ^v1

## Summary

The guide gives a concrete meaning to exit-plan review under DORA while preserving the proportionality and legal status of each recommendation. It separates overall strategy from granular plans for individual critical/important cloud arrangements. Plans should exist before go-live, align with the contract, identify qualified alternatives and estimate technical work, time, cost and skills.

The most useful distinction is between continuity and exit. Business continuity protects service delivery in the short term, while exit provides a durable solution to the provider dependency. A qualified supplier list or the ability to export data is only part of the transition. Staff must be able to execute the tasks; data size, application complexity, migration method and available internal or external skills affect feasibility.

Testing can begin with a technically informed desktop review and walkthrough. The guide goes further by recommending periodic testing of critical migration steps and independent verification by someone other than the plan's author. It does not demand a universal production migration or publish a bank's measured end-to-end switch. Thus it supplies a review standard and illustrative practice rather than evidence that a particular firm's service survived a complete provider exit.

The scope includes cloud used beneath a non-cloud provider where it underpins critical/important functions. That is relevant to AI services layered on hyperscalers, although it does not by itself resolve model capability, prompt/workflow portability or legal revalidation of an alternative.

## Key numbers

- No required universal exit time or full-migration success rate. Page 15 specifies the testing approach, not a measured outcome.

## Methods and limits

- Good practices reflect ECB experience, but firms and tests are unnamed and no sample or counterfactual is supplied. Do not convert a minimum desktop exercise into proof of operational switching.

## 2026-10-16 — codex-1 — gpt-6 (Codex): escher draft import check

Imported the matching ECB draft into this existing record. Re-read the official July 2025 guide, §§1.1 and 2.4.3, and reran DOI 10.2866/3638533; metadata matched this work. Existing topics and bibliography are preserved.

- The guide "does not lay down legally binding requirements, practices, or rules" (§1.1, printed p.2). As of 2026-10-16; original ECB statement of the guide’s status. ^c1import20261016ecbf1
- The minimum recommended test includes an "in-depth desktop review" (§2.4.3, printed p.15); adjacent advice includes skilled staff, walkthroughs, critical-step tests and independent feasibility review. As of 2026-10-16; original good-practice recommendation. ^c1import20261016ecbf2

These corroborate existing f1/f4. Neither checked passage documents a named completed migration or supervisor-witnessed drill. Source text: official ECB PDF, locally fetched as ade8de6ccc003574.txt.
