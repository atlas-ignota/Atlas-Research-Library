---
type: source
kind: report
title: "United States v. YunHe Wang: Indictment"
author: ["U.S. Department of Justice","U.S. District Court for the Eastern District of Texas"]
issued: 2023-05-10
publisher: "U.S. District Court for the Eastern District of Texas"
link: "https://www.justice.gov/usdoj-media/opa/media/1353516/dl"
report-number: "4:23CR101"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Residential proxy networks and measurement limits"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# United States v. YunHe Wang: Indictment

**Provenance.** Original charging PDF linked by DOJ's 2024 announcement; read selected allegations on printed pp. 1–14, especially paragraphs 11–18, 29–32 and 49–52. The rendered cover verifies the May 10, 2023 filing stamp and case number; unsealing on May 24, 2024 is reported separately by DOJ. No full text is published here because the forfeiture schedule contains account and residential-address details irrelevant to this question.

**Who is behind it.** Federal grand-jury indictment presented by DOJ prosecutors. Claims are allegations and charge theories, not findings after a trial or an independent network measurement. The document makes a stronger attribution claim than a generic IP list, describing payments, infected devices and transactions known to the grand jury.

## Facts

- Paragraph 14 alleges a "worldwide inventory of more than 19 million unique IPaddresses" (p. 5; spacing as extracted). As of July 2022, clarified by paragraph 49; inventory of unique addresses, not 19 million simultaneously infected devices. ^f1
- Paragraph 49 separately alleges: "At any given time during the operation of 911 S5, WANG offered access to at least 200,000 of those 19 million IP addresses, on a rotating basis" (p. 13). Historical charging allegation; minimum addresses offered at a time, not an independently tested count of working simultaneous exits. ^f2
- The operation endpoint in paragraph 11 is "on or about July 28, 2022" (p. 3). The same indictment says the computers "remain actively compromised" after that closure (paragraph 13, p. 5). As of this May 2023 document; a service stop and persistence of device compromise are distinct allegations. ^f3
- Customers "would pay per connection via cryptocurrency or select credit card payment processors" (paragraph 50, p. 13). Historical alleged charging model; no claim that every payment was anonymous or untraceable. ^f4
- Paragraph 32 records a "Bitcoin payment" in January 2021, followed by five purchaser connections in April 2021 through an infected Texas device (p. 9). Allegation about a person known to the grand jury; the note omits victim identifiers. This is an asserted transaction-to-device linkage, not merely a suspicious exit IP. ^f5
- Customers could choose geography or ISP: "particular cities, states, zip codes, countries, or ISPs" (paragraph 51, p. 13). Historical functionality alleged by prosecutors. ^f6

## Views

- Prosecutors argue that persistent backdoors meant the botnet could be reconstituted despite the July 2022 closure (paragraph 13). That was a May 2023 forward-looking risk assessment; the later IC3 notice supplies the October 2023 relaunch date. ^v1

## Summary

The indictment supplies a missing denominator in the much-repeated 19 million headline. Its allegation is a worldwide inventory of distinct IP addresses accumulated by July 2022, with at least 200,000 offered at a time on rotation. The counts describe access inventory, and the document does not equate addresses with unique physical machines. The charged operation ended around July 28, 2022, while the planted backdoors allegedly persisted.

The customer-side description includes geographic filtering, per-connection payment and cryptocurrency or selected card processors. One allegation links a Bitcoin purchase to subsequent sessions through a specific infected device; that supports the existence of investigative records beyond the observed public exit address. It does not disclose a general procedure or success rate for tracing all buyers. The May 2023 filing is earlier than both the reported Cloudrouter relaunch and the May 2024 arrest, so its persistence language should not be mistaken for post-takedown monitoring.

## Key numbers

- Over 19 million historical unique IP addresses; at least 200,000 offered at any time, according to the charging document (paragraphs 14/49).
- Five connections in the particular January-payment/April-2021-use example (paragraph 32).

## Methods and limits

Read original PDF text and rendered cover. No public census method, recall estimate or later recovery series. Distinguish allegation, filing, public unsealing, arrest and cleanup. OCR defects remain in the PDF extraction; numerical prose was checked against the DOJ-hosted text, and no financial-account details are reproduced.
