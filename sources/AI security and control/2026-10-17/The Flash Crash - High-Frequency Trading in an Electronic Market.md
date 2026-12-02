---
type: "source"
kind: "paper"
title: "The Flash Crash: High‐Frequency Trading in an Electronic Market"
author: ["Kirilenko, Andrei","Kyle, Albert S.","Samadi, Mehrdad","Tuzun, Tugkan"]
issued: 2017-04-21
publisher: "The Journal of Finance"
link: "https://doi.org/10.1111/jofi.12498"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Consolidated audit trails and financial incident reconstruction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
doi: "10.1111/jofi.12498"
license: "Cambridge accepted manuscript: All rights reserved; journal terms at https://onlinelibrary.wiley.com/termsAndConditions#vor"
status: "unreviewed"
standing: "noncanonical"
---

# The Flash Crash: High‐Frequency Trading in an Electronic Market

**Provenance.** DOI verified with bib; read the Cambridge accepted manuscript's introduction, data/methods and conclusion. The freely accessible manuscript is [here](https://www.repository.cam.ac.uk/bitstream/handle/1810/304244/KirilenkoFlashCrash.pdf). [Cambridge's item record](https://www.repository.cam.ac.uk/items/3f3be12b-862e-47b6-a77b-073c40f045c5) labels it accepted and "All rights reserved"; no full-text reproduction is made. The [December 10, 2010 NBER-hosted working paper](https://conference.nber.org/confer/2010/MMf10/Kirilenko_Kyle_Samadi_Tuzun.pdf) has the earlier title The Flash Crash: The Impact of High Frequency Trading on an Electronic Market; its cover/abstract were read, not treated as a separate work. The final journal article is 72(3), 967–998.

**Who is behind it.** Financial-microstructure researchers; all four had CFTC employment/contractor connections disclosed on the manuscript cover. CFTC reviewed disclosure of confidential results. Their early work informed the joint staff report (p.5 n.3), so these are related analyses, not independent replications.

## Facts
- The sample is the June 2010 E-mini contract, May 3–6, 2010; data came from CME's "Trade Capture Report (TCR)" (accepted manuscript p.9). Original empirical study. ^f1
- Records include counterparties, price/size, second-level time, within-second sequence, order ID and aggressor status, but the authors "do not observe activity for orders that did not execute" (p.10). Original data limitation, as of the study period. ^f2
- There were "over 15,000 unique accounts" (p.11); trader categories are inferred from prior-day activity/inventory. Original sample, not a CAT or whole-equity-market census. ^f3

## Views
- The authors interpret constrained intermediary inventories and persistent HFT behaviour as consistent with limited risk absorption and latency arbitrage, without identifying message-level intentions (§III). ^v1

## Summary
The study reconstructs account-level intermediation around the crash. It classifies intermediaries using May 3–5 activity, then studies May 6 without defining categories from crash-day behaviour. HFT inventory dynamics remained broadly similar as prices fell. The single venue gives complete transaction coverage for the chosen contract, but missing unexecuted messages prevents analysis of all cancellations or causal motives. Its principal contribution is mechanism evidence conditional on rich transaction records.

## Key numbers
- Four trading days; over 15,000 accounts (f1, f3).

## Methods and limits
Transaction histories, not complete order messages; category thresholds are sample-specific. The accepted manuscript's pages differ from journal pagination.
