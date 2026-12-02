---
type: "source"
kind: "paper"
title: "The Algorithmic Self-Portrait: Deconstructing Memory in ChatGPT"
author: ["Dash, Abhisek", "Das, Soumi", "Kirsten, Elisabeth", "Wu, Qinyuan", "Karnam, Sai Keerthana", "Gummadi, Krishna P.", "Holz, Thorsten", "Zafar, Muhammad Bilal", "Zannettou, Savvas"]
issued: 2026-02-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.01450"
doi: "10.1145/3774904.3792671"
arxiv: "2602.01450"
license: "CC BY 4.0"
accessed: 2026-10-14
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Observed LLM use, conversational steering and memory"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
---

# The Algorithmic Self-Portrait: Deconstructing Memory in ChatGPT

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: Pinned arXiv v3 plus12-page camera-ready PDF: sample/memory-operation methods,§6provenance metrics,selected§7.4mitigation and first-page license. Private records/code unread; model-directed prompts omitted.

**Provenance.** Conference camera-ready and arXiv v 3 passages checked; DOI lookup failed 404, while arXiv identity verified. The source contains model-directed prompts, omitted here. Code and private records unread.

**Who is behind it.** Academic privacy/security researchers at Max Planck, Ruhr Bochum, IIT Kharagpur and TU Delft examine memory traces and evaluate their own mitigation; user-agency concerns guide interpretation.

## Facts
- The 2,050 memory entries come from "65 (out of 80)" participants in the donation sample (§3, camera-readyp. 3; 2026 conference edition; original dataset). ^f1
- A "regex-based classification" detects 84 explicit memory commands; the remaining 96% lack a detected direct command (§4.1, camera-readyp. 3, corroboratedv 3; same edition; original classification, not proof of absent authorization). ^f2
- Exact Match Rate is a "fraction of tokens" overlapping user context (§6.1, camera-readyp. 5; same edition; original metric definition), which differs from a share of wholly verified memories. ^f3

## Views
- Authors infer privacy and agency risks and propose Attribution Shield query reformulation; similarity and model/author judgments do not establish deployed privacy protection. ^v1

## Summary
The paper examines memories recovered from donated ChatGPT histories and asks who initiates updates, what information is retained and how memory content relates to earlier context. Its descriptive evidence is valuable because it exposes actual historical traces rather than only product claims. The sample denominator differs from the abstract's broad wording: memory-bearing entries come from a subset of donors. The study also develops a mitigation that reformulates queries to reduce personal attribution, but the targeted evaluation is small and relies on model and author judgments.

Library inference: a detected linguistic command is an operational measure of explicit initiation, not a complete record of authorization. Earlier settings, consent or conversation context may matter. Likewise, token overlap with full history cannot establish that a memory is true; previous generated memories are themselves included in that context. A privacy-preserving rewrite must eventually be evaluated against adversarial inference, actual retention and task outcomes rather than semantic similarity alone. Independent validation could test sensitive cases, failed rewrites and later interaction sequences, including whether reduced attribution changes utility or hides information needed for a good answer. Those are proposed extensions, not results established here. The paper provides useful evidence about historical personalization mechanisms while leaving population prevalence, current implementation behavior and durable mitigation efficacy unresolved. Preserve the inspected edition and the distinction between text provenance, truth and user control.

## Key numbers
- 2,050 entries; 65 memory-bearing participants within 80 donors; 84 detected explicit commands(§§3–4.1).

## Methods and limits
- Donation selection; regex initiation proxy; model-classified sensitivity; token-overlap provenance; small mitigation test. No independent retained-data or adversarial-inference evaluation.

## Bibliographic page fallback — 2026-10-14

The prescribed final-DOI lookup (`10.1145/3774904.3792671`) again returned HTTP 404. Following the full-text role’s fallback, bibliography is now `bib: page`: the author-hosted camera-ready PDF was downloaded again and its cover/reference block directly confirms the title, nine authors, WWW ’26/ACM, 2026, 12 pages, the printed DOI and CC BY 4.0 licence. The arXiv identifier is retained as the other version, not substituted for the final edition. A failed DOI lookup does not establish retraction status; `retracted: unknown` records that limit. No claim of registry verification is made.

<!-- codex-1-current-inbox-2026-10-14-6 -->
## Import check — current inbox, 2026-10-14

Two draft fact quotations were rechecked in their original context; the exact sampled passages and extraction paths are recorded in the current importer receipt. Pinned arXiv v3; final conference companion retained. The final DOI helper still returns404. The existing Facts, attribution and evidence limits remain the basis of this note; this check does not independently reproduce the study.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2602.01450\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Dash, Abhisek","Das, Soumi","Kirsten, Elisabeth","Wu, Qinyuan","Karnam, Sai Keerthana","Gummadi, Krishna P.","Holz, Thorsten","Zafar, Muhammad Bilal","Zannettou, Savvas"]. Previous issued: "2026". Previous publisher: "Proceedings of the ACM Web Conference 2026". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
