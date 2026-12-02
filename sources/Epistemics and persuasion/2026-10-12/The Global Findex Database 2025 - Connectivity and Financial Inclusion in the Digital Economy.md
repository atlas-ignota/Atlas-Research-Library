---
type: source
kind: dataset
title: "The Global Findex Database 2025: Connectivity and Financial Inclusion in the Digital Economy"
author: ["Development Research Group, Finance and Private Sector Development Unit"]
issued: 2025
publisher: "World Bank, Development Data Group"
link: "https://microdata.worldbank.org/index.php/catalog/study/WLD_2024_FINDEX_v02_M"
doi: "10.48529/BK9N-8R43"
report-number: "WLD_2024_FINDEX_v02_M"
accessed: 2026-10-18
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Personhood credentials and remote identity verification","Remote identity proofing and biometric injection resistance"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Global Findex Database 2025: Connectivity and Financial Inclusion in the Digital Economy

> Coverage correction (2026-10-18): the dated codex-2 addition below supersedes the earlier blanket claim that high-income internet-use microdata are absent. The public U.S. dictionary contains populated internet-use and account fields. The book and economy mapping also document broader coverage. Earlier text is retained as the October 12 reading record.

**Provenance.** The individual-level microdata release of the World Bank's Global Findex 2025 survey (catalog entry WLD_2024_FINDEX_v02_M, version dated 24 September 2025, metadata version 02 of 12 December 2025). The companion book is Klapper, Singer, Starita and Norris, *The Global Findex Database 2025* (World Bank, 2025, doi 10.1596/978-1-4648-2204-9), not read in full here. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the following and checked every quote:
- the microdata catalog page;
- the survey methodology appendix (book pp. 267–270);
- the English financial questionnaire and the English connectivity questionnaire;
- the front matter and world table of *The Little Data Book on Financial Inclusion 2025*;
- the Global Findex 2025 figure list.

The microdata themselves need a login and acceptance of terms; they were not downloaded, and no cross-tabulation was computed.

**Who is behind it.**
- Produced by the World Bank's Development Research Group (Finance and Private Sector Development team, led by Leora Klapper, Dorothe Singer, Laura Starita and Alexandra Norris). Fieldwork was by Gallup, Inc., within the Gallup World Poll.
- Funding listed in the catalog: the World Bank's Development Research Group, Digital and Prosperity Vice Presidencies, the Gates Foundation and the Mastercard Foundation. The GSM Association supported questionnaire development (Little Data Book acknowledgements).
- These funders promote digital financial inclusion, so the framing emphasises account growth. The data are standard survey self-reports.

## Facts

- Scale: "Data for the Global Findex 2025 were collected from nationally representative surveys of about 145,000 adults in 141 economies" (catalog, Series information), between 1 May and 31 December 2024 (catalog, Data collection). Unit of analysis: individual. ^f1
- Population and weights: "The target population is the entire noninstitutionalized civilian population ages 15 and up" (Survey methodology, p. 267). Final weights combine a base weight for household size with a poststratification weight "which corrects for sampling and nonresponse error" (pp. 269–270). ^f2
- The account question (FIN1): "Do you currently have an account at a bank, a savings and credit cooperative (SACCO), a microfinance institution, or similar formal financial institution? Yes or no?" (financial questionnaire, FIN1). Mobile money accounts are asked about separately. It is self-reported and says nothing about how the provider verified identity. ^f3
- The internet questions: CON24 asks everyone "Have you used the Internet in the past seven days, whether on a mobile phone, a computer, or some other device?"; those who say no or don't know are asked CON25, "Did you use the Internet in the PAST THREE MONTHS?" (connectivity questionnaire). ^f4
- Coverage gap: "Data on mobile phone ownership and account ownership were collected in all economies, but questions on internet use, financial use, and financial health were asked only in low- and middle-income economies. Any mobile connectivity data for high-income economies, and for select low- and middle-income economies that did not receive the Global Findex Digital Connectivity Tracker survey module, is from the Gallup World Poll, 2024" (Little Data Book, Data notes, p. vi). Russia's abridged questionnaire covered only phone and account ownership (p. vi). ^f5
- World headline, 2024: account ownership 78.7% of adults aged 15+; account at a bank or similar institution 75.3%; mobile money account 15.3%; adult population 6,042.7 million (Little Data Book, World table, p. 1). ^f6
- Published connectivity findings (figure titles): "Across low- and middle-income economies, 67 percent of adults use the internet" (Figure 1.2.1) and "In low- and middle-income economies, 42 percent of adults without an account own a smartphone" (Figure 2.2.7) (Global Findex 2025 figure list). No published figure gives account ownership among internet users. ^f7
- Identity variables: the current version "adds 16 new variables from the Identification for Development (ID4D)–Global Findex Database 2025" (fin46 to fin51) (catalog, Version notes). Their content was not checked. ^f8

## Views

- **World Bank: the reference source.** The catalog calls Findex "the world’s most comprehensive database on digital and financial inclusion" and "the only global source of comparable demand-side data" (Series information). This is self-description. ^v1

## Summary

Findex is the standard global survey of who has a financial account, and its 2025 edition adds questions on phones and internet use. For the library's open question (what share of internet users hold an account with an issuer that verifies identity to know-your-customer standards), it can supply one ingredient and not the rest.

What it does not support:
- High-income economies: Findex did not ask internet use there. Published connectivity numbers come from the Gallup World Poll, so a global cross-tab needs another source or the assumption that nearly all adults there are online.
- Children: the survey covers ages 15 and up only.
- Issuer quality: "account" bundles banks, cooperatives, microfinance institutions and mobile money. Findex says nothing about which providers verify identity to KYC standards, which a platform would accept, or whether one person holds several accounts.
- No such cross-tab is published; the closest published figure is that 42% of adults without an account in low- and middle-income economies own a smartphone.

## Key numbers

- About 145,000 adults in 141 economies; fieldwork May–December 2024 (catalog).
- Adults 15+ with an account: 78.7% worldwide; 75.3% at a bank or similar; 15.3% with mobile money (Little Data Book, p. 1).
- 67% of adults in low- and middle-income economies use the internet (figure list, 1.2.1).
- 42% of adults without an account in those economies own a smartphone (figure list, 2.2.7).

## Methods and limits

- Self-reported survey answers; face-to-face in most low- and middle-income economies, by phone in most high-income ones. Face-to-face interviewing resumed in 22 economies that had been surveyed by phone in 2021, and six economies received an abridged phone questionnaire (Survey methodology, p. 267).
- Internet use is measured only in low- and middle-income economies with the connectivity module, and only for adults.
- Account ownership is not a measure of identity assurance. Mobile money and cooperative accounts may involve lighter checks than banks.
- The microdata require registration; anyone computing the cross-tab should check which economies carry CON24 and CON25 and apply the weights.

## 2026-10-18 - codex-2 - gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Extended the existing work record rather than creating another Findex note. Read the companion book's introduction (pp. 1-3), internet-use definitions and opening findings (p. 37), account definitions (Box 2.1.1, pp. 83-84), mobile-money coverage footnote (p. 91), digital readiness discussion (pp. 116-117), and survey methods (pp. 267-270). Also read the current public codebook, ID4D questionnaire, economy mapping workbook, microdata naming R script, and U.S. catalog variable records. This was targeted reading, not a complete substantive reading of the book. The complete book is preserved in The Global Findex Database 2025 - Connectivity and Financial Inclusion in the Digital Economy - Full text.

**Bibliography and editions.** Re-ran bib for global dataset DOI 10.48529/BK9N-8R43. Bib also verified the companion book as Klapper, Leora; Singer, Dorothe; Starita, Laura; Norris, Alexandra; issued 2025-07-10; Washington, DC: World Bank; DOI [10.1596/978-1-4648-2204-9](https://doi.org/10.1596/978-1-4648-2204-9), OA route https://hdl.handle.net/10986/43438. U.S. release DOI [10.48529/PBNQ-Q276](https://doi.org/10.48529/PBNQ-Q276), USA_2024_FINDEX_v02_M, also bib-verified. These are companion publication and constituent dataset resources of the Findex research program, consolidated here. Dataset frontmatter remains the global release's metadata; the full-text companion uses the book's metadata.

**Who is behind it.** Same World Bank/Gallup survey program and inclusion-oriented funders described above. The main addition is primary documentation of variable coverage and definitions, rather than independent replication or issuer auditing.

### Facts
- **Coverage correction:** the book says internet, phone and account data were "collected in all economies" (p. 2). The earlier Little Data Book wording and this statement differ. More decisively, the U.S. public variable dictionary contains populated internet and account fields for the same named microdata file; therefore the categorical October 12 claim that high-income cross-tabs require another source is unsupported. Original documentation, 2024 observations; read 2026-10-18. ^c2-20261018-f1
- **Observed high-income fields, not weighted estimates:** the U.S. dictionary lists "Valid: 1000" for [internet_use, V131](https://microdata.worldbank.org/catalog/7994/variable/F1/V131?name=internet_use) and [account, V16](https://microdata.worldbank.org/catalog/7994/variable/F1/V16?name=account). The displayed counts are 982 internet yes/18 no-DK-refused and 981 account yes/19 no-DK-refused. Rows and columns were checked in both primary HTML tables. These are marginal case counts, not their joint distribution or population percentages; the catalog expressly cautions against interpreting them as population summary statistics. Original 2024 microdata metadata, accessed 2026-10-18. ^c2-20261018-f2
- **Precise variable name:** the official [R naming script](https://microdata.worldbank.org/catalog/7860/download/351894), line 219, assigns internet_use = con_internet3 and comments "constructed from con24 and con25". The codebook instead labels its constructed row internet, "Used the internet within the past three months". Use the actual released column name after inspecting the file. Book p. 37 footnote 1 defines the union of yes to past-week and follow-up past-three-month questions. Original release documentation; checked 2026-10-18. ^c2-20261018-f3
- **Question availability:** the [economy mapping](https://microdata.worldbank.org//catalog/7860/download/351897), sheet Connectivity, cells A31/D31 and A32/D32, assigns CON24 and CON25 to key 1; B58 reports "141" and C58 lists those economies, including the United States and United Kingdom. Checked the actual XLSX cell addresses through ZIP/XML, not flattened PDF columns. A question's mapped availability is not proof every respondent has a valid value; the U.S. dictionary is one direct populated-data check. Original documentation, accessed 2026-10-18. ^c2-20261018-f4
- **What accounts include:** Box 2.1.1 (pp. 83-84) counts individual or joint transaction accounts at prudentially regulated financial institutions, plus mobile-money services in the GSMA tracker; the mobile-money definition "generally excludes" app-based payment wallets. It excludes pensions, insurance and brokerage holdings from the bank/similar-institution category. Consequently, Findex does not inventory every potentially qualifying private issuer. Original survey definition, 2024. ^c2-20261018-f5
- **Account recovery and coverage asymmetry:** additional payment answers add 2 percent of low- and middle-income respondents to the ownership measure; most high-income economies and Russia did not receive those questions. The book warns account ownership "may be underestimated" in abridged-phone economies (Box 2.1.1, p. 84). Mobile-money ownership was asked in only Panama and Saudi Arabia among high-income economies (p. 91, footnote 8). Original methods, 2024. ^c2-20261018-f6
- **Population and weighting:** the target is the noninstitutionalized civilian population "ages 15 and up" (p. 267); country weights correct unequal selection, sampling and nonresponse (pp. 269-270). Codebook p. 2 labels pop_adult as the 2023 WDI adult population and wgt as the observation weight. The [reproducibility README](https://reproducibility.worldbank.org/catalog/299/download/910/README.pdf) separately describes cross-country, cross-year weighting. No under-15 coverage is implied. Original survey documentation, 2024 wave. ^c2-20261018-f7
- **ID4D variables do not measure an issuer's KYC:** the [questionnaire](https://microdata.worldbank.org/catalog/7860/download/355157) asks about owning foundational ID (FIN46), past difficulty using financial services for lack of ID (FIN49B), owning online digital ID (FIN50), and having used it to "confirm your identity online" (FIN51). It does not ask which account issuer checked the respondent, what documents it accepted, its account tier, or whether checking finished. Original survey instrument, read 2026-10-18. The public codebook and ID4D questionnaire are marked "Official Use Only"; neither is reproduced as a full text. ^c2-20261018-f8
- **Published aggregate release:** inspected the official [country XLSX](https://thedocs.worldbank.org/en/doc/be6615202d1f08a25855c8ac2d615122-0050012025/related/GlobalFindexDatabase2025.xlsx), Series Table. It defines separate account and internet measures, with the latter labeled "Used the internet in the past three months" (row 389); the internet-related series inspected do not supply account ownership conditional on internet use. This is a finding about this release and search, not a claim that no unpublished or later cross-tab exists. Original data documentation, accessed 2026-10-18. ^c2-20261018-f9

### Views
- No new coverage forecast retained. The linked FATF guidance is the normative evidence for distinguishing identification, verification, timing and assurance; it does not estimate the prevalence of qualifying accounts. ^c2-20261018-v1

### Summary
The documentation supports a more promising measurement route than the earlier note implied. At least one high-income release demonstrably has both account ownership and the constructed internet-use indicator, with no invalid cases in either marginal. The economy mapping assigns the two underlying internet questions to all 141 economies, and the main book describes internet-use collection across economies. The Little Data Book's contrary coverage wording remains an explicit documentation discrepancy. Checking the complete downloaded global release economy by economy is still necessary; a common dictionary containing every variable would not by itself establish observed values.

Findex is a self-reported, individual-level adult survey. Its ownership definition combines accounts at regulated institutions and selected mobile-money services, recovers some owners from payment answers, and excludes several other financial relationships. Those choices matter to both provider coverage and comparability. The survey's ID questions add evidence about identity access, but they do not reveal a person's issuer or completed KYC level. Smartphone ownership, internet use, having ID, and having a verified account therefore remain distinct measurements.

### Methods and limits / handoff
No respondent microdata were downloaded, and no conditional share was computed. The unauthenticated Get Microdata route yielded the catalog's terms page rather than data. The reproducibility package explicitly omits the raw inputs; it is not a replacement respondent dataset. The public U.S. marginal frequencies cannot reconstruct the cross-tab.

A subsequent statistical reader can estimate each economy's weighted ownership share among respondents with internet_use == 1, separately for account and account_fin, handling missing values and DK/refusals explicitly. For a pooled estimate, normalize country survey weights appropriately and weight each economy's **online adult population**, rather than taking a simple country average or pooling raw country samples. Verify the release's weighting documentation and which countries/variables are populated before selecting a global denominator. This is a proposed analysis recipe, not a result. Under-15s and actual issuer qualification still require other evidence.
