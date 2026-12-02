---
type: source
kind: webpage
title: "Certified Products"
author: ["CLR Cert"]
publisher: "Cabinet Louis Reynaud"
link: "https://clr-cert.eu/en/produits-certifies/"
accessed: 2026-10-18
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Remote identity proofing and biometric injection resistance"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CLR Cert certified products — Injection attack detection entries

## Provenance

Certifier's public registry found by tracing Unissey/Keyless certification claims to the issuer. The current page renders its entries from an embedded `PRODUITS` data array, which generic page-text extraction omits. Read the original HTML records and the field-to-display-label mapping; extracted the eight records whose referential names CEN/TS 18099 without executing page code. The older underscore URL indexed by search returned 404 when fetched; the hyphenated canonical page above was accessible. Read the linked [IAD program description](https://clr-cert.eu/en/biometrie-iad/) for scope. No publication date shown.

## Who is behind it

CLR Cert is the conformity certification arm of Cabinet Louis Reynaud; CLR Labs performs the evaluations. These are issuer records of commercial certifications. Every retained entry names its product developer as sponsor/commissioner. This is stronger provenance for certification status than vendor publicity, but not an uncommissioned comparative experiment; registry inclusion may be selected. The registry supplies report/security-target references but leaves each entry's certificate-download link empty. Underlying test reports, trial counts and attacks were not obtained.

## Facts

- The public data contains eight IAD certification records across five vendor names, with all eight evaluation centers recorded as "CLR Labs" and developers also named as commissioners. Eight is the reader's count after filtering the actual referential field for 18099; it is not eight independent vendors or eight current certificates. As of 2026-10-18; original issuer registry. ^f1

- InfoCert Liveness 4.1 is listed Substantiel, certified "03/02/2025"; Keyless Anti-Inject 5.1.0.8920 with Rootbeer 0.1.0 / Build38 RASP v3.2.2 is Élevé, certified "12/09/2025"; Keyless 5.2.0 including Build38 RASP v3.2.2 is Élevé, certified "14/01/2026". Dates are day/month/year, as confirmed by other unambiguous dates in the registry. As of 2026-10-18; original issuer certification-date fields. ^f2

- MOBAI Android Client SDK 2.3.1 is Basique, certified "06/01/2026"; ShareID Onboarding Service 2.7.9 (iOS) is Élevé, certified "17/08/2026". These fields identify certified versions and levels; they do not disclose observed attack rejection percentages. As of 2026-10-18; original issuer records. ^f3

- Unissey IAD 2.0 is Basique, certified "15/10/2024". Unissey IAD Web Module 2.0 (api analyze v3.27.0, iad service v1.8.0, iad-1 v2.8.0) is Substantiel, certified "25/09/2025". Web Module 2.1 (api analyze v3.31.0, iad service v1.8.2, iad-1 v2.11.0) is Élevé, certified "07/10/2025". As of 2026-10-18; original issuer certification-date fields, concerning later versions than the 2023 research paper. ^f4

- Expiry dates are separate fields: Unissey IAD 2.0 ends "15/10/2026", while Web Module 2.1 ends "07/10/2027". The first date precedes this access date; its continuing presence in the registry is not evidence of current validity. As of 2026-10-18; original issuer end-of-validity fields. ^f5

- The program page explicitly identifies "CEN TS 18099" as evaluation methodology and distinguishes CLR Cert's assessment role from CLR Labs' evaluation role. It lists Type 1a under ISO/IEC 17067 and monitoring as enabled. As of 2026-10-18; original certification-program description, not a product result. ^f6

## Views

- CLR Cert presents this program as certifying a system's injection-detection level under the CEN methodology. It gives no comparative recommendation or statistical confidence in the registry. A named level should be read with its version and scope, not translated into a zero attack-success probability. ^v1

## Summary

Its eight injection-related records cover InfoCert, Keyless, MOBAI, ShareID and Unissey. The levels range from Basic to Substantial and High, and some entries are successive versions of the same product. The records name configurations, certification and validity dates, evaluation center, commercial sponsor and a security-target/report reference. They are useful evidence that commercial products have undergone a formal injection-specific process, beyond physical presentation-attack testing.

The records do not publish attack matrices, operator effort, rejection counts, genuine-user errors or independent replications. Their empty certificate-link fields prevent inspection of the complete certificate through this page. The linked scheme page identifies CEN TS 18099 as the methodology and CLR Labs as evaluator; this contextualizes the label without filling in product-level methods.

Version and date distinctions are important. The 2023 Unissey research paper tests an older, unversioned PAD/browser configuration and includes a vendor coauthor. These later issuer entries are not a retest under the same conditions. The original Unissey IAD 2.0 entry's stated validity ended on 15 October 2026, while the later web-module entries have later end dates. ShareID's registry certification date is 17 August 2026, whereas its separate vendor announcement found during search says 19 August; neither date should silently replace the other. This note records what the certifier currently publishes, without resolving that discrepancy or inferring present status from listing alone.

## Key numbers

- Eight records, five vendors; two Keyless versions and three Unissey versions (reader count, Fact f1).
- Unissey IAD 2.0 validity ended 2026-10-15; Web Module 2.1 stated end 2027-10-07 (Fact f5).

## Methods and limits

- Read-only extraction of the issuer's embedded factual data and its displayed field mapping; no JavaScript from the page executed.
- Original French level labels retained: Basique = Basic, Substantiel = Substantial, Élevé = High. No numerical acceptance rate derived from levels.
- Sponsor and evaluator are documented, but the underlying reports and unpublished failures remain unseen. Registry counts are not market-coverage estimates.
