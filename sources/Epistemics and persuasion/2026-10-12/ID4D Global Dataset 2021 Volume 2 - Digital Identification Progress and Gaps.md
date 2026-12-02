---
type: source
kind: report
title: "ID4D Global Dataset 2021, Volume 2: Digital Identification Progress & Gaps"
author: ["Metz, Anna", "Casher, Claire", "Clark, Julia", "World Bank"]
issued: 2024
publisher: "World Bank"
link: "https://documents1.worldbank.org/curated/en/099020824141510923/pdf/P176341192f2c50e11bc5619be95c4fb2ed.pdf"
accessed: 2026-10-12
license: "CC BY 3.0 IGO"
tier: 2
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Personhood credentials and remote identity verification","Remote identity proofing and biometric injection resistance"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# ID4D Global Dataset 2021, Volume 2: Digital Identification Progress & Gaps

**Provenance.**
- What it is: the second of three World Bank volumes accompanying the 2021 ID4D Global Dataset. Its suggested citation is "Metz, A., Casher, C., and Clark, J. 2024. ID4D Global Dataset Volume 2: Digital Identification Progress and Gaps". The data are a snapshot as of July 2022, and the publication is © 2024.
- The 2025 update is summarised in [[Global progress in identification - 3 findings from the latest data]].
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the following with `fetch-source` and checked all four of the draft's quoted facts, which all held:
  - the front matter, abstract and executive summary;
  - §§1–5 (pp. 1–18).
- Appendix 1 (the country table) was not read.
- Lowered from tier 1 to 2: superseded figures, though still the methodological reference for the availability indicator.
- Licence: CC BY 3.0 IGO. As the licence requires for adaptations: "This is an adaptation of an original work by The World Bank. Views and opinions expressed in the adaptation are the sole responsibility of the author or authors of the adaptation and are not endorsed by The World Bank."

**Who is behind it.**
- The authors are World Bank ID4D staff, writing under Vyjayanti Desai's guidance. The peer reviewers were all World Bank staff (Acknowledgements).
- Funding: "The work of ID4D is made possible through support from the Bill & Melinda Gates Foundation, the UK Government, The French Government, The Norwegian Agency for Development Cooperation (Norad), and the Omidyar Network" (About ID4D).
- ID4D also provides "Country and regional action through financial and technical assistance" to ID systems (About ID4D), so the publisher has an institutional interest in digital ID adoption. The report itself stresses the risks.

## Facts

- **Data.** Sources were ID-authority questionnaires (2021–2022), the 2021 World Development Report's legal-expert survey, and desk research. "Data collection for this note ended in July 2022" (p. 7). Private log-ins such as Google or Apple are out of scope (p. 2). ^f1
- **"Digital verification" is coded broadly.** It is "Yes" when there is "at least one public and/or private service provider" that can verify or authenticate digitally, so the indicator "should be interpreted as a lower bound" (p. 9). A check that an ID number matches a name counts, even though "the service provider stills need to manually assess whether the person presenting the ID is its true owner, or an identity thief" (p. 9; "stills" sic). ^f2
- **"Online digital identity" requires three things.** It needs strong "binding" between credential and holder, active use, and use across multiple services (p. 10). Systems relying on self-declared data "or solely on a combination of the ID number and an OTP sent to a phone number associated with that ID" were excluded (p. 10). Actual assurance levels could not be measured: "that is not possible at scale due to a lack of comparable technical information across countries" (p. 10, fn. 20). ^f3
- **Headline figures (mid-2022).**
  - 186 of 198 countries store ID records digitally, and at least 132 offer some digital verification (pp. x, 12–13).
  - "In 81 countries (51 of which are high-income), people can obtain at least one government-recognized digital identity credential that allows for remote authentication" (p. xi).
  - "at least 3.3 billion people globally—or 2.2 billion adults—live in countries" without one (p. 14).
  - In addition to 850 million people with no ID at all, at least 1.1 billion lack a digital identity record and 1.25 billion lack a digitally verifiable identity (p. xi). ^f4
- **Overlap with internet use.** "Of these 2.2 billion adults, 1.1 billion are already Internet users" (p. 14). This is calculated from each country's internet-user share (World Development Indicators, 2021/2022 data), not from individual-level linkage (p. 14, fn. 25). ^f5
- **Availability is not use.** Estonia: 98% of the population is believed to use its credentials regularly (p. 14). France's FranceConnect: 40 million users, about 70% of adults (p. 14). Germany: although most ID cards support online authentication, "only 7 percent of the population is using this function" (p. 15). ^f6

## Views

- **The authors: more digital is not automatically better.** The data "should not be interpreted as implying that any particular digitalized ID system is categorically “better” than another less digitalized ID system" (p. 3). Their reasoning is that digitalization can raise exclusion, data-breach, surveillance and vendor lock-in risks without safeguards (pp. xii, 2–3, 17). "Digitalization is not a panacea, but it is the new reality" (p. 18). ^v1
- **The authors: more transparency is needed.** "Few identity providers publish detailed information about the digital capabilities of their systems and their use" (p. xiii). They call for monitoring, evaluation and learning strategies (p. xiii). ^v2

## Summary

The report splits "digital ID" into three capabilities of government-recognised ID systems: digitally stored records, digital verification at in-person transactions, and credentials that let people authenticate remotely online. It codes 198 countries as of mid-2022. Nearly all store records digitally, about two-thirds offer some digital verification, and 81 offer a government-recognised online credential, mostly high-income countries. About 3.3 billion people (2.2 billion adults) lived in countries with no such option, and half of those adults were already internet users, by country-level arithmetic.

They show what these widely quoted availability numbers do and do not measure:
- **Country-level.** An online credential being available in a country says nothing about whether a given resident holds or uses one. German take-up was 7%.
- **Lenient coding.** "Digital verification" counts systems that only confirm an ID number exists.
- **No assurance levels.** The online-ID criteria exclude the weakest set-ups (ID number plus SMS code), but actual assurance levels could not be compared.
- **Government-recognised only.** Private log-ins and bank-based identities are excluded.

For estimates of how many internet users could obtain a strong, government-backed personhood credential, these figures bound availability. Ownership, use and assurance need other sources, such as the survey-based 2025 ownership figures in [[Global progress in identification - 3 findings from the latest data]] and the account data in [[The Global Findex Database 2025 - Connectivity and Financial Inclusion in the Digital Economy]].

## Key numbers

- 198 countries coded; snapshot as of July 2022 (pp. 7, x).
- Digital records: 186 of 198 countries; about 375 million people live where records are mainly on paper (p. x).
- Digital verification: at least 132 countries, with data missing for 28 (p. 13, fn. 22).
- Online digital identity: 81 countries (51 high-income, 20 upper-middle-income); about 117 countries without one (p. 14).
- People without access to an online government ID: 3.3 billion+ (2.2 billion adults), of whom 1.1 billion adults were internet users (p. 14).
- No official ID: 850 million. No digital record: 1.1 billion+. No digitally verifiable identity: 1.25 billion+, or about 1.5 billion including unknowns (pp. xi, 13).

## Methods and limits

- **Country-level coding.** Each country gets a yes or no; individual possession and use are not measured.
- **Thin evidence.** Coding relies on questionnaires and desk research, and many countries publish little (p. 16). The authors say categorisations "for certain countries may not be fully accurate" (p. 16).
- **Untested assurance.** Assurance levels and system quality are explicitly not assessed (pp. xiii, 10).
- **Small text inconsistencies.** The abstract's "about 40 percent to countries" and "the 80 with an online digital identity solution" (p. xiii) sit alongside 81 elsewhere.
- **Superseded.** The blog on the 2025 data reports 2.8 billion people without access in 2025, against 3.3 billion in 2021.
