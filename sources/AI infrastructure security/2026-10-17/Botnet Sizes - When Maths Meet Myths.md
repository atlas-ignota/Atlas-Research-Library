---
type: source
kind: paper
title: "Botnet Sizes: When Maths Meet Myths"
author: ["Chiapponi, Elisa","Dacier, Marc","Todisco, Massimiliano","Catakoglu, Onur","Thonnard, Olivier"]
issued: 2021
publisher: "Lecture Notes in Computer Science"
link: "http://dx.doi.org/10.1007/978-3-030-76352-7_52"
doi: "10.1007/978-3-030-76352-7_52"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Residential proxy networks and measurement limits"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Botnet Sizes: When Maths Meet Myths

**Provenance.** Followed from the later traffic paper's citations. EURECOM downloads returned HTTP 429, but the [author-linked PDF](https://raw.githubusercontent.com/elisa2995/elisa2995.github.io/main/papers/Chiapponi_Botnet_2020.pdf) was available. Read the experimental setup, findings, models and discussion, printed pp. 600–610. This is the 2021 LNCS chapter from the ICSOC 2020 workshops; bib verified the DOI.

**Who is behind it.** EURECOM researchers and Amadeus IT Group researchers, working with an unnamed major airline IT provider. This is a defender-side field experiment, with strong industry access but one selected scraping campaign. Customer/site identities and bot attribution are withheld.

## Facts

- A honeypot served requests matching a specific bot signature for "56 days", January 7–March 2, 2020 (§§4–5, p. 600). The production airline received roughly one million requests daily, while this selected campaign was a much smaller subset. Original experiment. ^f1
- The campaign produced "22,991 requests" from "13,897 unique IPs" (§5, p. 601). Addresses observed across the full experiment, not devices, simultaneous exits or an identified provider's complete inventory. ^f2
- Two model families estimated the pool accessible to this campaign below 70,000 addresses; uniform draws favored about 20,000, Gaussian/Beta draws about 60,000, and a saturating-curve extrapolation tens of thousands (§6, pp. 602–607): "below 70K". Model estimates, distinct from the 13,897 measured addresses. ^f3
- The authors limit scope explicitly: "Our results do only apply to the botnet we have studied" (§8, p. 609). As of this experiment; the results do not refute other studies' measured multi-million-address unions. ^f4

## Views

- Chiapponi and colleagues argue that recurring IPs and modest campaign-specific pools could make reputation-based mitigation practical, contrary to universal claims of millions of unmanageable exits (§§8–9). They suggest honeypot redirection as a way to observe recurring scrapers without immediately revealing detection. Generalization is expressly conjectural. ^v1

## Summary

This study offers an important counterweight to treating advertised network size as the effective pool available to every customer or every attack. It redirects a temporally consistent scraping signature into an application honeypot and measures repeated address use. Recurrence is then modeled using several draw distributions and a fitted cumulative curve. All approaches place this campaign's accessible pool far below common marketing totals.

The observed-address count is firm within the selected signature; the unobserved pool size is model-dependent. Sampling bias, geographic preferences, address availability, shared exits and provider allocation rules can all constrain the pool a single campaign sees. The source does not know which commercial provider supplied it, nor whether the campaign could have purchased a larger plan or changed providers. It therefore cannot estimate the entire residential-proxy market.

The experiment stopped around pandemic travel restrictions, and the authors infer changed commercial demand as the reason the signature disappeared. That is not an enforcement takedown or a measured proxy-network collapse. Its lasting contribution is a denominator distinction: marketed aggregate inventory, observed campaign exits and inferred campaign-accessible supply can differ substantially.

## Key numbers

- 56 days; 22,991 requests; 13,897 observed IPs (f1–f2).
- Estimated accessible pool below 70,000 under the tested models, not a census (f3).

## Methods and limits

Single selected signature at one airline, with other airlines used for limited cross-checks; model assumptions rather than hidden-provider inventory access. No named residential supplier, payer identification or takedown/recovery test. Avoid interpreting the title's botnet as proof every relay device was malware-infected.
