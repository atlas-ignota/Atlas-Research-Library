---
type: source
kind: post
title: "Speed-up calculator: How much will automating AI R&D speed up AI software progress, absent a software intelligence explosion?"
author: ["Davidson, Tom", "Houlden, Tom"]
issued: 2026-07-21
publisher: "Forethought"
link: "https://newsletter.forethought.org/p/speed-up-calculator-how-much-will"
accessed: 2026-10-12
tier: 3
areas: ["AI capabilities and trajectory"]
topics: ["Automating AI research and the intelligence explosion"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Speed-up calculator: How much will automating AI R&D speed up AI software progress, absent a software intelligence explosion?

**Provenance.** A short post on Forethought's newsletter dated 21 July 2026. It announces a calculator tab in the companion simulator, https://thoulden.github.io/Accelerated_AI_Progress/. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole post and the companion page's text, including the derivation under "How this is calculated" and the parameter table. The calculator was not run. Davidson's input values are in an image in the post, which could not be read in this session. The simulator page describes itself as a companion to Davidson and Houlden's "How quick and big would a software intelligence explosion be?", which is not in the library.

**Who is behind it.** Tom Davidson and Tom Houlden. Forethought is an organization. The authors previously argued that a software intelligence explosion (SIE) is possible. This post deliberately looks at the case without one. No funding statement; it is a short tool announcement.

## Facts

- **Core assumption.** "The calculator assumes that training and inference compute continues to grow at a constant exponential rate after automation" (post). ^f1
- **Headline output.** Davidson's "quick best-guess inputs" (in an image not read here) "resulted in a 3.3x speed-up in software progress". If software accounts for half of total AI progress, "the total AI progress speeds up by 0.5 + 0.5 × 3.3 = 2.1x" (post). This is a conditional scenario output, not an empirical estimate. ^f2
- **Derivation (companion page, step 2).** After automation, researcher quality scales with the software stock and with training compute raised to γ, and researcher numbers scale with inference compute. Researcher growth is therefore g_L = (1 + γ)·g_C + g_S, and "The trailing g S term is the automation feedback". When r_cog ≥ 1 the balanced path breaks down, which is "outside this calculator’s no-SIE scope" (companion, steps 2 and 4). ^f3
- **A wording mismatch.** The post summarizes the new rate of researcher growth as γ × g_C. The companion derivation has (1 + γ)·g_C plus a separate software-feedback term g_S. The post's shorthand leaves out researcher quantity. This is the checker's comparison, also raised by the dot. ^f4

## Views

- **Davidson and Houlden: automation speeds things up without an explosion.** Following Ryan Greenblatt, they write that "automating AI R&D will speed up AI progress even if there’s no SIE". The speed-up comes from faster growth in researcher quantity and quality, tied to compute, and from the software feedback loop. That loop speeds progress in proportion to 1/(1 − r_cog) even when r_cog < 1 (post). No confidence is stated for the 3.3x figure beyond calling the inputs "quick best-guess". ^v1
