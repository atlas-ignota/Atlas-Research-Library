---
type: "source"
kind: "legislation"
title: "Provvedimento del 30 marzo 2023 [9870832]"
author: ["Garante per la protezione dei dati personali"]
issued: "2023-03-30"
publisher: "Garante per la protezione dei dati personali"
link: "https://www.garanteprivacy.it/home/docweb/-/docweb-display/docweb/9870832"
report-number: "112/2023; docweb 9870832"
accessed: "2026-10-15"
tier: 1
areas: ["AI security and control"]
topics: ["Government chatbot investigations and safety evidence","Legal authorities to take down a rogue AI deployment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Provvedimento del 30 marzo 2023 [9870832]

**Provenance.** Original Italian emergency order, read in the Garante's published text; found by searching the regulator's March 2023 record. The [31 March announcement](https://www.garanteprivacy.it/web/guest/home/docweb/-/docweb-display/docweb/9870847) is an explanatory companion, not the signed order's date.

**Who is behind it.** Italy's statutory data-protection authority; President Pasquale Stanzione signed using an urgent presidential procedure. This is the enforcing authority's preliminary legal assessment, not an independent technical audit or a final adjudication of every alleged infringement.

## Facts

- The power exercised was GDPR Article 58(2)(f), directed to OpenAI LLC as controller: "limitazione provvisoria" (operative paragraph a). It covered processing of personal data of data subjects established in Italian territory, rather than ordering every downstream host to disable model weights. As of 2023-03-30; original legal act. ^f1
- The regulator relied on its own checks of missing notices, inadequate training-data legal basis, inaccurate personal information and absent age verification; it cited Articles 5, 6, 8, 13 and 25. "da una verifica effettuata" (recitals). As of 2023-03-30; original regulator findings, without published test transcripts, sample sizes or a dated first discovery. ^f2
- Effect began on receipt: "effetto immediato" (operative paragraph b). A response on implementation and justification was requested within 20 days, under Article 58(1); this was not a 20-day grace period before stopping. As of 2023-03-30; original act. ^f3
- The president invoked internal Regulation 1/2000 Article 5(8), requiring ratification at the first useful board meeting, no later than day 30. "non oltre il trentesimo giorno" (urgency recital). As of 2023-03-30; original procedure; the later [[ChatGPT - Garante conditional restart order 11 April 2023]] records ratification on 8 April. ^f4
- Judicial opposition was available under GDPR Article 78 and domestic procedural law within 30 days of communication, or 60 for an overseas applicant. "sessanta giorni" (closing appeal notice). As of 2023-03-30; original notice, not evidence an appeal or stay occurred. ^f5

## Views

- The Garante judged the combined violations, especially absence of age checks, sufficient for urgent territorial limitation while investigation continued. It asserted need without assigning a probability or quantifying expected harm. ^v1

## Summary

The order demonstrates a regulator using an existing horizontal privacy power to constrain a deployed AI service before completing its inquiry. Its legal object was personal-data processing by the named controller. Its practical implementation depended on the provider's response; the act did not prescribe IP blocking, app-store delisting, ISP filtering, deletion of weights or intervention at third-party clouds.

The evidence published with the decision is qualitative. The authority reported checking the service and described several legal deficiencies, but did not publish an audit dataset or identify when its concerns first arose. The 31 March companion announcement also mentioned a breach reported on 20 March. Ten days from that breach to the signed order, or eleven to public announcement/provider disablement, are calendar intervals between known events, not an established regulator detection-to-action latency or proof that the breach alone triggered action.

The act threatened criminal and administrative consequences for noncompliance. It nevertheless provided an appeal route and reserved further determinations. The later restart order suspended the limitation on fulfillment of specified requirements; this source alone does not establish successful cessation or comprehensive jurisdictional exclusion.

## Key numbers

- 30 March 2023: signed order; 31 March: companion announcement.
- 20 days from receipt: implementation/information response deadline (closing request).
- At most 30 days to convene ratification; 30/60 days for opposition (recitals and closing notice).

## Methods and limits

Legal primary source. No receipt timestamp, geolocation accuracy, VPN-use estimate, API coverage audit or downstream-host enforcement record. Read alongside [[ChatGPT disabled in Italy - Reuters 31 March 2023]] for provider action and [[PizzaGPT - creator account of an API alternative during Italy stop]] for a surviving access route.
