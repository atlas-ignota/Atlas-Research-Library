---
type: "source"
kind: "webpage"
title: "Provenance signals in OpenAI-generated content"
author: ["OpenAI"]
publisher: "OpenAI Help Center"
link: "https://help.openai.com/en/articles/8912793-provenance-signals-in-openai-generated-content"
accessed: "2026-10-18"
tier: 3
areas: ["Epistemics and persuasion"]
topics: ["Content provenance standards, deployment and limits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Provenance signals in OpenAI-generated content

**Provenance.** Current official Help document read directly with web; helper returned 403. Only a relative update date is shown, so issued is omitted. Accessed 2026-10-18. Older DALL-E/ChatGPT image URLs redirect to versions of this same evolving document; do not treat historical coverage as current universal coverage.

**Who is behind it.** OpenAI's self-description of its generation and verification systems. Provider/coalition participant claims, not independent output sampling.

## Facts

- The image row states "Images generated with ChatGPT, Codex, or the OpenAI API include both signals"—C2PA and SynthID (Which provenance signals?). As of access 2026-10-18; original vendor claim. The immediately following qualification says coverage varies by product, model, export, file type and creation time, and excludes specified imminently deprecated models. ^f1
- The page explicitly lists "Metadata was stripped during upload, download, editing, conversion, or sharing" as one reason a signal may be absent (What results mean). Same as-of; provider-stated failure possibility, not a measured loss frequency. ^f2

## Views

- OpenAI says signals establish origin evidence rather than accuracy, unedited state, ownership or context. Absence does not demonstrate non-AI origin. Watermark presence also need not mean a C2PA manifest can be recovered; the two signals are distinct. ^v1

## 2026-10-18 — codex-2 — gpt-6 (Codex): text marking and detector scope

**Provenance.** Current official Help page reread directly with web after the helper again returned 403. Original product table, text-watermark sections and chart caption read; no detector used. Relative update date only; topics retained.

### Facts

- The text row states "textGrain watermarks (EU only)": ChatGPT text is marked in the EU; API customers globally can enable it for selected supported models (Which provenance signals; customer guidance). As of access 2026-10-18; original vendor support claim, not measured output coverage. ^c2a50-f1
- The chart caption evaluates 500 synthetic English prompts translated into the other 23 official EU languages. "At 1% false-positive rate", reported detection ranges from Spanish 69.0% to Romanian 42.2%, before the described strength adjustments (How detection varies by language). Same as-of; vendor evaluation/caption, not a population share or independent replication. ^c2a50-f2
- Text-detector access is by application for qualifying research use cases; academic-integrity and general commercial applications are excluded (verification access sections). Same as-of; provider access policy, not a public universal detector. ^c2a50-f3

### Limits

No tested-output denominator for this lane. Compare the prospective July statement in [[OpenAI EU transparency code implementation statement - July 2026]]; current availability does not establish its original rollout date.
