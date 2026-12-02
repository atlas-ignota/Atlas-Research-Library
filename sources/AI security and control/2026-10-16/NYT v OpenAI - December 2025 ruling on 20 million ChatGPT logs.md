---
type: "source"
kind: "report"
accessed: "2026-10-16"
tier: 1
areas: ["AI security and control"]
topics: ["Civil litigation and AI incident evidence"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
author: ["Wang, Ona T.","United States District Court, Southern District of New York"]
publisher: "United States District Court, Southern District of New York"
title: "In re OpenAI, Inc., Copyright Infringement Litigation — Opinion and Order denying reconsideration of consumer ChatGPT log production"
issued: "2025-12-02"
link: "https://media.reclaimthenet.org/docs/openai-chatgpt-logs-reconsideration-ruling.pdf"
report-number: "25-md-03143 ECF 896; 23-cv-11195 ECF 1049"
---

# NYT v OpenAI — December 2025 log-production ruling

**Provenance.** Nine-page original opinion, downloaded from a public PDF mirror and read in full. Its stamped docket is MDL ECF 896; Justia's Authors Guild 812 mirror carries the same opinion as NYT 1049. The host's commentary is not evidence. NYT v OpenAI - December 2025 ruling on 20 million ChatGPT logs - Full text

**Who is behind it.** Magistrate Judge Ona T. Wang ruling on OpenAI's reconsideration request. The opinion evaluates relevance, proportionality and discovery safeguards, not the ultimate copyright or safety merits. Parties' technical estimates are not independent measurements.

## Facts

- The merits sample is drawn from "December 2022 through November 2024" and is "separate and distinct" from spoliation sampling (p.2). As of December 2, 2025; judicial procedural account repeating sampling requests/briefs, not a sample of logs preserved under the May 2025 hold. ^f1
- Plaintiffs originally sought 120 million logs, five million per month for 24 months; OpenAI argued "a sample size of 20 million" was enough and cited 36 weeks versus 12 weeks for de-identification (pp.2–3). As of the 2025 negotiations; repeats the parties' filings, not independently validated costs. ^f2
- The court directs production "within 7 days of completing the de-identification process" (p.9), denying reconsideration of the November 7 order. Original operative ruling, December 2. ^f3
- Privacy protection includes sample reduction, de-identification, the protective order and "attorneys’ eyes only" designation (pp.7–9). Original description of the access regime. This is protected discovery, not publication of raw user logs. ^f4
- OpenAI's claim that plaintiffs conceded 99.99% irrelevance is unsupported: the opinion says OpenAI "cites nothing in the record to support this proposition" (p.4, n.4). Original judicial assessment of the cited filings, December 2; it does not establish an empirical relevance percentage. ^f5

## Views

- Wang finds all sampled logs relevant, including those without copyrighted reproductions, because they may test fair-use and substantial-noninfringing-use defenses (pp.6–7). This directly differs from a relevance test restricted to keyword hits on plaintiffs' works. ^v1
- Wang calls users' privacy concerns sincere but finds the sample proportional given protections and the minimal remaining production burden after de-identification (pp.7–9). This is a case-specific legal balance, not a general conclusion that AI chats lack privacy interests. ^v2

## Summary

The opinion explains why a large, protected behavioral dataset became discoverable despite privacy objections. Plaintiffs sought evidence of copying, while OpenAI's defenses also made ordinary non-infringing uses relevant. The court therefore rejected limiting production to conversations containing plaintiffs' material. It also rejected OpenAI's statement that plaintiffs had conceded almost all logs were irrelevant.

The procedural record is informative about developer evidence infrastructure. The court recounts ordinary retention of tens of billions of consumer logs and OpenAI's proposed retrieval process: locating offline records, decompressing, parsing changing layouts, then applying its internal de-identification tool. These are representations in litigation, not independently inspected systems. OpenAI had offered 20 million as sufficient and said de-identifying 120 million would take 36 weeks rather than 12; plaintiffs accepted proceeding with the smaller sample while the dispute continued.

The court treats privacy through restricted access rather than unrestricted publication. It relies on reduction of the corpus, de-identification, the protective order, attorneys'-eyes-only treatment, and continuing discussions about added measures. Outsiders cannot infer that they can inspect the produced chats simply because a production order is public.

Finally, the opinion expressly separates merits sampling from sampling about possible destruction of evidence. The 20-million sample spans December 2022–November 2024; the May 2025 preservation order and October 2025 narrowing govern a different evidence object. Later alleged problems in actual production are recorded separately in the July 2026 sanctions-motion note.

## Key numbers

- Requested 120 million versus 20 million sample; 24 months; estimated 36 versus 12 weeks (pp.2–3).
- 20 million is described as less than 0.05% of ordinarily retained consumer logs (p.7); court's statement based on the record, not independently recalculated here.
- Seven-day production deadline after de-identification (p.9).

## Methods and limits

Read all nine pages. No actual dataset, de-identification code or later implementation audit inspected. The opinion's adverse procedural assessments do not themselves establish liability, safety failure or a completed spoliation sanction.
