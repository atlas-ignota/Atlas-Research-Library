---
type: source
kind: report
title: "Assessing Outcomes of H200 Exports to China"
author: ["King, Cassia", "Institute for AI Policy and Strategy"]
issued: 2026-03-23
publisher: "Institute for AI Policy and Strategy"
link: "https://www.iaps.ai/research/assessing-outcomes-of-h200-exports-to-china"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security", "AI policy and governance", "AI capabilities and trajectory"]
topics: ["AI chip export controls and smuggling","AI chip diversion and export verification"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Assessing Outcomes of H200 Exports to China

**Provenance.** A 9-page IAPS issue brief. The landing page shows only "Mar 23". The year is 2026: the brief dates its comparisons "as of March 2026", and the PDF was uploaded on 23 March 2026. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the landing page and the whole PDF (iaps.ai/s/Assessing-Outcomes-of-H200-Exports-to-China.pdf), including the appendix, and checked every quote. The third-party sources it relies on were not read. The January 2026 BIS rule it analyses is covered by a separate note from another batch.

**Who is behind it.** Cassia King, writing for the Institute for AI Policy and Strategy (IAPS), a U.S. 501(c)(3) nonprofit that works on compute governance. The brief gives no author role, funding statement or conflict-of-interest statement. It argues a case: it concludes that H200 sales will strengthen China's frontier AI and its military, and that the rule's safeguards cannot be enforced. Its numbers are the author's own calculations built on others' estimates (IFP chip specifications, SemiAnalysis throughput and holdings, Epoch AI data-centre counts), and its military evidence comes from Jamestown, CSET and press reports.

## Facts

- The 890,000 figure is an allowance under the rule, not a forecast of shipments. The rule "caps exports to China at 50 percent of sales to U.S. industry", and "it's estimated that the rule would allow for the sale of about 890,000 GPUs to China". Nvidia could reach that cap "if BIS approves the license applications" (Summary, p. 1). As of March 2026. ^f1
- Processing power: "China’s 2026 compute production will reach the TPP performance of approximately 90,000 B300-equivalents" without exports. 890,000 H200s are about 230,000 B300-equivalents, so "this would equate to an increase of over 250 percent in TPP" (p. 2; conversion in n. 1, using IFP's figures of 15,840 TPP for the H200 and 60,000 for the B300). ^f2
- Memory bandwidth: the H200 cap is "approximately 280 percent increase for China's inference compute", against a baseline of 140,000 B300-equivalents, and "this would represent an additional 534,000 B300-equivalents" (p. 2). These figures disagree: 534,000 added to 140,000 is about a 380% increase. The 280% figure fits only if 534,000 is the total. ^f3
- DeepSeek's estimated current fleet "converts to around 27,637 H200-equivalents". With 280,000 H200s, "as of March 2026 its compute levels could be on par with xAI’s Colossus 2" (p. 4; fleet estimate from SemiAnalysis and public reports, data-centre counts from Epoch AI). ^f4
- Serving capacity: with 100,000 H200s DeepSeek could serve "well over 800 million monthly users", and about 6.7 billion at the full cap. The author adds: "These figures do not reflect user demand" (p. 4). The comparison with OpenAI uses weekly users: "We can assume their monthly user count is around 800 million or a little over" (n. 8). ^f5
- Assumptions behind the user figures: "50 percent utilization" (p. 9; table on p. 5), 1,000 output tokens per request, and 10 requests per user per day (Appendix, p. 8). Throughput comes from SemiAnalysis InferenceX for DeepSeek R1 at FP8: "We observed the lowest-interactivity cases" (p. 8). These favour throughput over latency. ^f6
- Location verification: the most viable mechanism gives "location precision of under 100 miles" and needs landmark servers nearby, so it does not suit chips legally inside China (p. 7). ^f7

## Views

- **King: the rule's safeguards cannot be enforced in China.** "The rule’s verification requirements are not enforceable in the China context" (Conclusion, p. 7). Even with perfect know-your-customer checks, "it is not feasible to monitor and control GPU end uses" (Summary). The argument rests on physical access after export, renting compute through Chinese cloud providers, and exporters having to rely on customers' KYC paperwork they cannot check. The brief states this firmly, without hedging. ^v1
- **King: the PLA gains even if no H200 reaches a military site.** Commercial H200 access "frees up China’s domestic chip production capacity for military actors", especially Huawei Ascend supply (p. 6). This rests on fungibility reasoning, not on measured reallocation. ^v2
- **King: the boost to capability is large.** The brief calls H200 exports "a step-change in China’s AI compute" even at conservative volumes (p. 2). The serving estimates are flagged as "rough estimates and not exact" (p. 5). ^v3

## Summary

The brief takes the January 2026 BIS rule, which allows case-by-case H200-class licences to China capped at half of U.S. domestic sales, and asks what happens if the cap is reached. Taking domestic H200 and MI325X sales of just under two million, the cap is about 890,000 chips. Converted to B300-equivalents by TPP, that is about 230,000, against an estimated Chinese 2026 production of about 90,000. Hence the "over 250 percent" headline. On memory bandwidth, which matters for inference, the brief claims about 280%, but its own figures imply more (see f3).

It then uses DeepSeek as an example. DeepSeek trained V3 on 2,048 H800s and was later limited by serving capacity. Holding about 27,600 H200-equivalents today, it would reach Colossus 2 scale with 280,000 H200s. A simple throughput model then turns chips into theoretical monthly users.

The second half argues that controls on end users and end uses fail in China. It cites Military-Civil Fusion, PLA tenders for DeepSeek-based tools (Jamestown), CSET's review of PLA requests for proposals, and the Norinco P60 report. It notes that location verification is too coarse, that KYC by Chinese cloud providers cannot be verified, and that commercial imports free domestic chips for military use. It recommends weighing the commercial case against these risks. It makes no detailed policy proposal.

Its value is a clear, reproducible upper bound on scale and a structured list of why monitoring fails after export. Its weaknesses are that it states the maximum-export scenario more firmly than its uncertain inputs support, and its arithmetic is inconsistent in places.

## Key numbers

- About 890,000 H200-equivalents allowed under the cap (Summary, p. 1).
- About 90,000 B300-equivalents of Chinese 2026 TPP baseline; the cap is about 230,000 (n. 1: 234,960); "over 250 percent" (p. 2).
- Memory bandwidth: a baseline of 140,000 B300-equivalents, 534,000 "additional", "approximately 280 percent" (p. 2); internally inconsistent.
- DeepSeek: about 27,637 H200-equivalents now; 280,000 H200s is about Colossus 2 as of March 2026 (p. 4).
- Throughput of about 1,738 output tokens per second per GPU for the H200, against about 676 for the H100/H800 (p. 4; Appendix p. 8).
- 100,000 H200s: about 242.8 billion requests and 809 million users a month; 890,000 H200s: about 6.74 billion users a month (table, p. 5).

## Methods and limits

- Scenario arithmetic, not a forecast: it assumes the cap is fully used and that all licences are approved.
- The TPP conversion ignores interconnect, memory, software and cluster-integration limits on how useful the chips are.
- The memory-bandwidth percentage does not match the stated quantities (f3).
- The user model divides monthly requests by 300 (10 a day for 30 days), so each user is treated as active every day. Assumption Three derived the 10 requests per day from daily actives who use the service about three days a week. The comparison with OpenAI also equates weekly and monthly users (n. 8). These move the user estimates in opposite directions. The figures are theoretical capacity, not adoption.
- Throughput is taken at lowest interactivity, which maximises tokens per second at the cost of latency.
- The military evidence shows procurement interest, not proven operational use of exported chips.
