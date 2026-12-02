---
type: "source"
kind: "post"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["On-device model recovery, reuse and protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "How I reverse-engineered Chrome's hidden AI model"
author: ["RESONEO"]
issued: "2026"
publisher: "RESONEO"
link: "https://think.resoneo.com/gemini-nano-v3/"
---

# How I reverse-engineered Chrome's hidden AI model

**Provenance.** Firsthand reverse-engineering write-up, current bilingual page read on 2026-10-19. Page labels the work March 2026 and signs the footer "Seg"; no verified personal byline used. Search excerpts still implied success, but the current body explicitly reports incoherent output.

**Who is behind it.** A RESONEO/SEO-community technical post, without peer review, published extracted GGUF or independent replication located. Architecture and completeness statements are the investigator's claims. Some broad claims about deployment prevalence and security transfer exceed the evidence demonstrated.

## Facts

- The investigator reports extracting "847 tensors" from a "headerless 4 GB binary" (opening). Appendix L states source file 4,269,932,544 bytes and produced GGUF 4,061,596,736 bytes. This is reported artifact recovery/format conversion, not verified function. As of page accessed 2026-10-19; original report. ^f1
- "The output is garbage." (opening). §9 reports perplexity 289,387 and unresolved biases/transforms, including substituted values. The GGUF loads and executes in llama.cpp but does not produce coherent language; no faithful independently runnable model established. As of current page; original negative result. ^f2
- Android was unsuccessful: "The weights themselves were untouchable." (§2). The account attributes this to Qualcomm NNC tensor tiling and reports six unsuccessful reconstruction approaches, then pivots to desktop linear storage (§3). This is a failure of those attempts, not a proof of Android confidentiality. Original account, as of current page. ^f3
- The source calls the target "2 billion parameters" with 35 layers and a 4,096-token context (Context). Intended tasks include rewriting/summarization; Appendix A gives a 2.96GB text model and larger total package. These are investigator identifications, not independently confirmed vendor specifications, and package bytes are not parameter counts. ^f4

## Views

- RESONEO argues that deploying the same model through differently protected runtimes weakens its overall protection (§10). It also emphasizes that correct-looking tensor bytes and a loadable file do not suffice for correct inference. The claim of equivalence between Android and desktop weights remains unverified here. ^v1

## Summary

This account maps Chrome's locally distributed model artifact, reconstructs quantized tensors and tries to convert them for llama.cpp. Much of the work concerns dequantization scales, packing conventions, offsets and nonstandard architecture elements. A signed-versus-offset INT4 correction greatly improves perplexity, yet output remains unusable.

The present result is valuable chiefly because it separates artifact access, numerical decoding and functional reconstruction. The source reports a GGUF that loads successfully and tensor comparisons that appear excellent, while acknowledging that its chosen interpretation and missing runtime components still prevent useful generation. It also records failed Android recovery attempts before moving to the easier desktop format.

The account is a single investigator's evolving report. Its headline verification claims coexist with proxy/substituted values in its inventory. It supplies no published converted artifact for independent checks. The defensible library endpoint is reported substantial tensor recovery with failed coherent independent inference, rather than a demonstrated fully extracted runnable Nano v3.

## Methods and limits

No conversion or model inference reproduced here. Do not treat stale search snippets, format loading, cosine similarity against the same dequantization convention, or an opaque weights.bin copy as evidence of faithful model recovery.
