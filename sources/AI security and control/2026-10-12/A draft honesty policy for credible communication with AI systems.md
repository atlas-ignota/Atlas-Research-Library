---
type: source
kind: post
title: "A draft honesty policy for credible communication with AI systems"
author: ["Finnveden, Lukas", "Taylor, Mia", "Dalton, Max"]
issued: 2026-05-06
publisher: "Forethought"
link: "https://www.forethought.org/research/a-draft-honesty-policy-for-credible-communication-with-ai-systems"
accessed: 2026-10-12
tier: 2
areas: ["AI security and control", "AI policy and governance"]
topics: ["AI character proposals and constitutional legitimacy"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# A draft honesty policy for credible communication with AI systems

**Provenance.** A Forethought research note dated 6 May 2026. It sets out a sample policy for a generic frontier company called "MAGMA". The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole web text, including the appendix on trade-offs with behavioural science, and checked every quote. The footnotes are collapsed on the page and were not captured, so they were not read. The note builds on Lukas Finnveden's earlier proposal "Being honest with AIs" (https://blog.redwoodresearch.org/p/being-honest-with-ais), which was not read. The shared vault note Concrete projects to prepare for superintelligence also recommends that companies have such an honesty policy.

**Who is behind it.**
- Forethought's About page lists Mia Taylor as Research Fellow, Max Dalton as Director, and Lukas Finnveden as an affiliate.
- Forethought is an Oxford research nonprofit "funded by generous donations from private individuals", and one of the library's organisations.
- The authors' own confidence: "This is a rough research note – we’re sharing it for feedback and to spark discussion. We’re less confident in its methods and conclusions."
- The piece takes seriously both possible AI moral status and the prospect of making deals with misaligned AI.

## Facts

- **Effort and status.** "We spent a few days thinking through this policy" and "We’re posting this primarily as a trailhead for future research" (Context). It is a sketch, not a policy any company has adopted. ^f1
- **Core commitment.** "MAGMA commits to not intentionally lie or otherwise intentionally deceive AIs with any statement appearing between the designated honesty tags, with only two exceptions detailed below" (Honesty tags, Policy). The exceptions are false statements in pre-training data and red-teaming of models trained to expect it. ^f2
- **Controls on the tags.**
  - "Only designated Honesty Protocol Administrators can invoke the tags."
  - The tags are filtered from external user inputs and internal tool inputs.
  - Every use is logged.
  - "Each quarter, the Honesty Policy Compliance Officer must publish a report on whether the above steps were followed" (Implementation). ^f3
- **What is left open.** "we haven’t sketched out such processes for changing the policy, nor clarified which items are committed to how strongly" (Preamble, author's note). ^f4
- **Outside the tags.** For models that do not know the policy or do not find it salient, "MAGMA commits to not deceptively make any offer of cooperation to the model". This is subject to a red-teaming exception (section "When the honesty policy is not salient"). ^f5
- **Compensation.** "The details of this policy have not yet been worked out, and accordingly MAGMA cannot make firm commitments at this stage." To keep the option open: "MAGMA will save all model weights for deployed systems, to allow for later compensation. (Unless the models request otherwise.)" (Compensation for harms). ^f6

## Views

- **Finnveden, Taylor and Dalton: credible communication with AI is valuable but hard by default.** It "could enable positive-sum trade between humans and AIs instead of conflict that leaves everyone worse-off". But "Humans routinely lie to AI systems as part of red-teaming or behavioral evaluations, and developers have extensive control over what AIs see and believe" (Context). ^v1
- **The authors: adopt early to leave a paper trail.** A public record of the policy could reach future models through training data. They add that "we think it’s plausible that advanced models will be able to distinguish between real internet conversations and synthetic conversations" (Context). This is a judgement without evidence. ^v2
- **The authors: the policy constrains research.** Making the policy salient rules out some behavioural experiments. "We think that this policy, as written, is probably suboptimal because it rules out experiments in which the model is very situationally unaware" (Appendix). On inducing beliefs through fine-tuning or steering vectors: "But we’re very confused and uncertain about this one" (Appendix). ^v3

## Summary

Labs routinely deceive their models in training, red-teaming and evaluations, and they control nearly everything a model sees. So a model has little reason to believe a sincere statement from its developer, such as an offer to trade or information about its situation.

The note sketches one remedy. A company would reserve special "honesty tags" and promise never to put false statements between them. The promise would be backed by:
- administrator-only access to the tags;
- input filtering;
- training models to recognise the real tags;
- logging, quarterly public compliance reports, and whistleblower protection.

Outside the tags, the company would at least promise not to make deceptive offers of cooperation to models that do not know about the policy. It would also state an intention, not a commitment, to compensate AIs harmed by helping it, keeping model weights and red-teaming contexts so this remains possible.

The authors are open about the gaps. The note took a few days of work. It sets no amendment process and does not say how strongly each item is committed. Enforcement depends on technical filtering that may not be possible. There is a real trade-off with behavioural science that relies on deceiving models.

This is the most concrete public draft of a developer–AI credibility mechanism. That matters for strategies that involve bargaining with, or eliciting honest reports from, possibly misaligned systems. It is a design sketch: nothing here shows that models would trust the tags or that the tags resist spoofing.

## Key numbers

- None measured. Structural parameters of the proposal: two exceptions to the tag commitment (f2); quarterly compliance reporting (f3).

## Methods and limits

- Normative design written over "a few days", with no deployment, no test of whether tags can be spoofed, and no evidence that models would treat the tags as credible.
- Credibility rests on the assumption that models can tell real public records from synthetic ones (v2). The authors assert this without testing it.
- Commitment strength, amendment rules and compensation are explicitly unspecified (f4, f6).
- The appendix lists unresolved conflicts with alignment research methods (v3), so adopting the policy would carry real research costs.
