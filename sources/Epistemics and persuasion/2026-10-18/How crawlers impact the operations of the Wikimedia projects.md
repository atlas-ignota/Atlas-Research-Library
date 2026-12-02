---
type: "source"
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["AI news sourcing and information-ecosystem effects"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "post"
title: "How crawlers impact the operations of the Wikimedia projects"
author: ["Mueller, Birgit","Danis, Chris","Lavagetto, Giuseppe"]
issued: "2025-04-01"
publisher: "Diff / Wikimedia Foundation"
link: "https://diff.wikimedia.org/2025/04/01/how-crawlers-impact-the-operations-of-the-wikimedia-projects/"
license: "CC BY-SA 4.0"
tier: 1
bib: "page"
---

# How crawlers impact the operations of the Wikimedia projects

**Provenance.** Full original engineering post read via fetch-source; accessed edition includes an April 1, 2026 link to a follow-up. Found through the Foundation's traffic discussion.

**Who is behind it.** Wikimedia Foundation staff reporting their own infrastructure observations. The organization seeks sustainable reuse and reduced operating costs; the account has direct operational access but no independent audit accompanies these figures.

## Facts

- Multimedia-download bandwidth grew "by 50%" since January 2024 (A view behind the scenes). Reported April 1, 2025; original operator measurement. The authors attribute most of this increase to automated scraping of Wikimedia Commons. This is multimedia bandwidth, not a 50% rise in human Wikipedia pageviews. ^f1
- Bots accounted for "at least 65%" of expensive traffic reaching core datacenters, compared with "about 35% of the total" pageviews (65% of our most expensive traffic comes from bots). Reported April 2025; original operator observations. The denominators differ: resource-consuming core traffic versus all pageviews. ^f2
- After Jimmy Carter died in December 2024, demand for a debate video combined with high baseline use; internet connections filled "for about one hour" (A view behind the scenes). Original operational account, published April 2025. The post reports slower loads and routing changes, not a complete hour-long Wikipedia outage. ^f3

## Views

- Mueller, Danis and Lavagetto argue that bulk access to less popular pages disproportionately misses regional caches and consumes core resources. They recommend preferred access channels and responsible reuse while maintaining free knowledge access. ^v1

## Summary

The post identifies a resource problem that differs from falling readership. Crawlers extract articles, media and developer-platform content at a scale and pattern unlike human browsing. Humans often visit popular pages already cached nearby; bulk requests for long-tail pages more often require core-datacenter work. Consequently bot pageview share and infrastructure burden need not move together.

Two widely repeated statistics have narrow meanings. The 50% increase concerns multimedia-download bandwidth since January 2024. The 65% figure concerns expensive core traffic; the comparison of approximately 35% concerns overall bot pageviews. Neither directly measures the proportion of articles written by AI, human readers lost, or all network costs attributable to AI training.

The Carter incident illustrates diminished capacity to absorb exceptional human interest against elevated baseline media demand. The authors describe temporary congestion, not a full site outage. They propose systematic access governance in the annual plan. These are operational observations and an engineering explanation; independent bot attribution, complete traffic data and expenditure accounting are absent.

## Key numbers

50% multimedia-bandwidth growth; at least 65% of expensive core traffic versus about 35% of total pageviews from bots; about one hour of congestion in the Carter incident (f1-f3).

## Methods and limits

Internal traffic, cache and operational observations. Dates and denominators are given in prose; no independently reproducible classification or AI-versus-other-bot breakdown. Charts are illustrative and their underlying points were not digitized.
