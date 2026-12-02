---
type: source
kind: webpage
title: "Emulate NovelAI — local reproduction and supporting AUTOMATIC1111 repository records"
author: ["AUTOMATIC1111 contributors", "Elevory", "DuskXi"]
issued: 2022-10-08
publisher: "GitHub / AUTOMATIC1111 stable-diffusion-webui"
link: "https://github.com/AUTOMATIC1111/stable-diffusion-webui/discussions/2017"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Deployment and adaptation after model-weight leaks"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# NovelAI local reproduction: dated repository evidence

**Provenance.** Read dated comments in discussion #2017, first-day runner README/code at commit `bad7cb29cecac51c5c0f39afec332b007ed73133`, the developer's [October 12 account](https://www.reddit.com/r/StableDiffusion/comments/y1uuvj/comment/is298ix/), and the NAI-specific adaptation passage in [discussion #4516](https://github.com/AUTOMATIC1111/stable-diffusion-webui/discussions/4516). These supporting repository records are identified individually; the mutable opening post's later additions are not assigned its October 8 creation date. No leaked weights were downloaded.

**Who is behind it.** Pseudonymous implementers and users, with direct reports and image comparisons but no independent instrumented reproduction. AUTOMATIC1111 was defending his conduct in a dispute over leaked code, so his originality/legal claims remain interested testimony. Anything V3 lineage claims are disputed and unverified.

## Facts

- Commit `bad7cb2` records "added support for hypernetworks (???)" at 2022-10-07T07:17:52Z (GitHub commit metadata). This is a compatible public implementation milestone one calendar day after the reported breach, not a measured user run. ^f1
- Elevory reports "Hi, I figured out how to recreate the NAI result for this image" and qualifies it as "Still slightly off" ([comment 3831481](https://github.com/AUTOMATIC1111/stable-diffusion-webui/discussions/2017#discussioncomment-3831481), HTML timestamp 2022-10-09T05:07:56Z). Original firsthand comparison: close image inference by three calendar days after the breach, not exact parity or a receipt-to-run stopwatch. ^f2
- The October 7 README advertises "4GB video card support (also reports of 2GB working)" (Features). Original **runner-wide** resource claim, not a measured NAI-specific minimum or throughput result. Its shared.py configuration sets `filter_nsfw` to False by default (same snapshot). ^f3
- AUTOMATIC1111 says "Hypernets are not needed to reproduce images from NovelAI's service" (October 12 Reddit comment). He says leaked code helped his implementation and reports user hypernetwork training with 8GB VRAM. Original developer account; generic training support is not proof of NAI-specific full-weight adaptation. ^f4
- DuskXi describes "novelai as the main model for Textual-Inversion training" (#4516, November 10 comment), reporting recognizable character results at 3,000 steps and convergence above 8,000. Original user testimony, about 35 calendar days after the breach; textual inversion adapts learned conditioning embeddings, not all main-model weights. No runtime or hardware is specified. ^f5

## Views

- Elevory regards his October 9 result as very close to the service, reasoning from a single comparison image and corrected prompt preprocessing. No quality distribution or uncertainty interval is supplied. ^v1
- #4516 participants dispute whether Anything V3 is a new NAI leak, an outside fine-tune or a merge. Its reported November 9 operation is not evidence of a verified outsider derivative lineage. ^v2

## Summary

The strongest retained endpoint is successful near-parity image generation reported by an outsider on October 9. Against the developer-confirmed October 6 breach date, that is three calendar days; the breach hour and the user's weight acquisition time are unknown. The October 7 hypernetwork commit shows fast implementation work but should not be treated as the necessary prerequisite for main-model generation.

Users worked within an established Stable Diffusion ecosystem. Service-like reproduction involved more than a main checkpoint: matching prompt preprocessing, CLIP-layer selection, sampler behavior, and where appropriate the separate VAE. The local runner already had low-memory options. None of these records measures reliable NAI inference at a given images-per-second rate on a named low-end GPU. FP16 support and general low-VRAM operation are also not evidence of a newly developed low-bit quantizer for the leaked model.

Adaptation is less well bounded. Hypernetwork training tools were soon available, but many demonstrations used ordinary Stable Diffusion. The November 10 report is explicitly NAI-based textual inversion. It gives a conservative observed adaptation date without establishing the first full-weight fine-tune. Likewise, adult-content generation and a disabled service-level filter do not show how long it took to strip safeguards encoded in stolen model weights.

## Key numbers

- October 6 breach; October 7 compatible-code commit; October 9 05:07:56 UTC near-parity user report.
- Generic README: 4GB GPU support, 2GB anecdote; developer generic hypernetwork-training claim: 8GB. No NAI-specific throughput denominator.
- NAI-based textual inversion reported November 10: 3,000/5,000/>8,000 training steps, not elapsed hours.

## Methods and limits

Dated original repository history and firsthand reports, checked against publisher breach/architecture statements. Images were not independently regenerated. No precise first inference, low-bit quantization date, verified first full-weight derivative, learned-safeguard-removal interval or completed harmful use was found.
