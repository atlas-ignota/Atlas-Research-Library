---
type: "source"
kind: "paper"
title: "Machine Learning Models Have a Supply Chain Problem"
author: ["Meiklejohn, Sarah","Blauzvern, Hayden","Maruseac, Mihai","Schrock, Spencer","Simon, Laurent","Shumailov, Ilia"]
issued: "2025-05-28"
publisher: "arXiv"
link: "https://arxiv.org/abs/2505.22778"
arxiv: "2505.22778"
license: "CC BY-NC-ND 4.0"
tier: 1
bib: "page"
accessed: "2026-10-13"
areas: ["AI infrastructure security"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Machine Learning Models Have a Supply Chain Problem

**Provenance.** Version 1, especially §§5.2–5.4 and Table 1, read after following Sigstore implementation references. The named bibliography helper returned HTTP 429; metadata is from the paper, and retraction status remains unchecked. Full text wanted for a lane permitted to fetch it.

**Who is behind it.** Google and Google DeepMind authors evaluate their own model-signing implementation. Their affiliation gives direct engineering expertise and an incentive to encourage adoption.

## Facts

- Hashing dominates artifact signing/verification: "dominated by the cost of hashing" (§5.4). As of 2025-05-28; original measurements. ^f1
- Llama-3.1-70B's 262.86 GB repository takes 167.36 s to hash and 168.26 s total; 405B's 2,275.95 GB takes 1,940.62 s and 1,941.23 s respectively (Table 1, columns "Hash" and "Total"). Same date; original five-run means on M3. ^f2
- Signing adds 478–602 ms; verification adds about 6 ms, because "verification happens entirely offline" (§5.4). Same date; original measurements of additional work after hashing. ^f3
- A 1 TB file takes 800 s to hash versus 4,151 s to save, giving "19% overhead" relative to saving (§5.4). Same date; original measurement. ^f4

## Views

- Meiklejohn and colleagues recommend model-hub signing as a practical initial intervention (§§2,5.3). This does not establish honest training or safe behavior (§6); confidence is not quantified. ^v1

## Summary

The mechanism binds a publisher identity to an artifact digest and makes signing evidence inspectable. It can certify a saved checkpoint without changes to model architecture. Its measured expense depends heavily on the bytes that must be read: the table counts the entire repository, rather than parameter count alone.

Bounded requirement, the useful distinction is between publication and serving. A publisher can sign a checkpoint once; a verifier must decide when to rehash it and which code ensures that the checked bytes become the served model. This reader would require that policy to cover adapters, tokenizer/configuration changes, runtime conversion and cache reuse. Repeated signature verification can be cheap while repeated complete file verification remains expensive. The paper supplies useful artifact-level cost evidence; a deployment design still needs an accountable loading path and a rule for invalidating previous verification.

## Key numbers

- M3: 128 vCPUs, AMD EPYC 7B13 at 2.45 GHz, 240 GB RAM; five-run averages (§5.4).
- Repository/hash/total figures: f2; incremental signing and verification: f3.
- Peak signing RAM 364.48–684.95 MB (§5.4).

## Methods and limits

Builder benchmark of list/chunk hashing, including disk-cache and RAM thresholds. Times are not per-token inference costs, and six milliseconds excludes rereading the model. No dollar or fleet-adoption measurement is supplied.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2505.22778) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

