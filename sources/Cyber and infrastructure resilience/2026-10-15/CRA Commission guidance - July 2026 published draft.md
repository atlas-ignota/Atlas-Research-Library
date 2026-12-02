---
type: source
kind: report
title: "Commission guidance on the application of Regulation (EU) 2024/2847 (Cyber Resilience Act)"
author: ["European Commission"]
issued: 2026-07-27
publisher: "European Commission"
link: "https://digital-strategy.ec.europa.eu/en/library/commission-publishes-new-guidance-support-timely-cyber-resilience-act-implementation"
accessed: 2026-10-18
tier: 1
license: "CC BY 4.0; European Commission website reuse policy"
areas: ["Cyber and infrastructure resilience"]
topics: ["Software supplier security duties and adoption incentives"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
report-number: "Annex to C(2026) 5252 final"
version: "Published draft content approved; covering communication says later formal adoption required"
status: unreviewed
standing: noncanonical
---

# CRA Commission guidance: July 2026 published draft

## Provenance
Read the [covering communication](https://ec.europa.eu/newsroom/dae/redirection/document/131455) and selected sections of its [81-page annex](https://ec.europa.eu/newsroom/dae/redirection/document/131456). The announcement's description of published guidance should be qualified by the communication's actual draft/adoption wording.

## Who is behind it
European Commission interpretation of its regulatory framework, not binding legislation, a court ruling or an effect evaluation.

## Facts
- The communication says the annex "will be formally adopted" later when language versions are ready, and only then will apply (covering communication, p. 1). The annex calls the guidance "not binding" (paragraph 8, printed p. 5). As of 2026-10-15; original status language; no subsequent formal adoption identified in this search. ^f1
- A five-year support period is "not to be considered as the default" for every product; expected use governs, including longer-lived equipment (paragraph 126, p. 42). As of July 2026 published content; original interpretation. ^f2
- The manufacturer’s "mere cost considerations" do not determine whether risks have been addressed (paragraph 158, p. 57). Operational-environment risks can require product-level authentication, integrity checks, logs or safe outage behavior (169–172). As of July 2026 published content; original interpretation. ^f3

## Views
- Library reading: draft guidance strengthens the interpretation that five years is a floor, not a universal OT support cap. It does not establish what any vendor shipped. ^v1

## 2026-10-18 — codex-2 — gpt-6

### Provenance
Re-downloaded the 27 July covering communication and the annex currently served at the same URL, now 84 physical PDF pages ending at printed p. 83. The earlier note describes 81 pages; no earlier binary was retained for comparison in this pass, so the difference is recorded rather than assumed to be a substantive revision. Read section 9.1 (paragraphs 209–221, printed pp. 74–77). The covering communication still says formal adoption will follow when translations are available; a later formal instrument was not identified in the official-site search. The current Commission FAQ's generic statement that guidance was adopted does not override the specific covering text in this edition.

### Facts
- The published text explicitly extends reporting beyond the support period: "after a product with digital elements is no longer supported" (paragraph 210, p. 74). As of this edition read 18 October; original Commission interpretation of Articles 69/71. This is distinct from later product vulnerability-handling duties. ^f-c2-20261018-support
- Awareness follows an immediate initial assessment reaching "a reasonable degree of certainty" that active exploitation or a qualifying severe incident has occurred (213–214, pp. 74–75). As of this edition; original interpretation. It requires prompt assessment, not completion of a full investigation before the clock runs. ^f-c2-20261018-awareness
- Paragraph 217 excludes retrospective notification where active exploitation was already known before 11 September 2026. If only the vulnerability was known then and exploitation becomes known later, the duty applies: "retroactive reporting of such vulnerabilities" (pp. 75–76). As of this edition; Commission interpretation, not a blanket exemption for old vulnerabilities. ^f-c2-20261018-retroactive
- An integrated third-party vulnerability is not reportable by the downstream manufacturer if it cannot be exploited in that product or "has not been exploited in its product" (218, p. 76). As of this edition; product-specific qualification. Paragraph 218 separately discusses voluntary notification and upstream/handling duties, whose application phase must also be respected. ^f-c2-20261018-components
- User communication may limit detailed disclosure to affected customers where public technical detail could increase risk, especially in sensitive or essential environments (220, p. 76): "does not imply that such information must be made public". As of this edition; original risk-based interpretation, not a blanket right to withhold the authority notification. ^f-c2-20261018-sensitive-users

### Views
The Commission favors progressive reporting while investigations advance (215) and proportionate customer disclosure (220–221). The rationale is timely response without indiscriminate exposure of exploit detail; no empirical effect estimate or confidence interval is given. ^v-c2-20261018-progressive

### Summary
Section 9.1 clarifies the September reporting phase for legacy and unsupported equipment, how awareness starts the clocks, and why investigations can continue after the first notification. It distinguishes old vulnerabilities from pre-start knowledge of active exploitation, and tests integrated-component exploitation at the level of the manufacturer's own product. This matters for industrial suppliers with large third-party dependency inventories.

The section also separates reporting to authorities from communication to customers. Especially in sensitive industrial environments, detailed information need not be broadcast indiscriminately, although affected users and relevant authorities still have their respective information routes. These are interpretative clarifications in the published draft edition; the note's existing adoption-status qualification remains.

### Key numbers
- Manufacturer reporting applies 11 September 2026, including older products and beyond support (210).
- 24h and 72h from awareness; vulnerability final report within 14 days of mitigation; incident final report one month after 72-hour notification (215, p. 75).

### Methods and limits
Section 9.1 read substantively; full companion preserves all 84 physical PDF pages without implying a substantive review of every chapter. Interpretations are separate from binding CRA wording and from ENISA's platform implementation.
