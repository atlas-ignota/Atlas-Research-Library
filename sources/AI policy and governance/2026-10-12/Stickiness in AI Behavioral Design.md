---
type: source
kind: post
title: "Stickiness in AI Behavioral Design"
author: ["Tillman, James"]
issued: 2026-05-13
publisher: "Forethought"
link: "https://www.forethought.org/research/stickiness-in-ai-behavioral-design"
accessed: 2026-10-12
tier: 3
areas: ["AI policy and governance", "AI security and control", "Internal power seizure"]
topics: ["AI character proposals and constitutional legitimacy"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Stickiness in AI Behavioral Design

**Provenance.** A Forethought research essay dated 13 May 2026. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole web text and checked every quote. The footnotes are collapsed on the page and were not captured, so they were not read. The experiments it links to were not read either. Related notes: Tillman's later What should go in a model spec (Forethought, June 2026; shared vault) and [[AGI and Lock-in]].

**Who is behind it.**
- James Tillman is listed as a Research Fellow on Forethought's About page.
- Forethought is an Oxford research nonprofit "funded by generous donations from private individuals", and one of the library's organisations.
- The essay mixes descriptive claims with a normative view that the author calls disputed (v4).

## Facts

- **Specs describe themselves as provisional.** "OpenAI writes that their model spec aims to apply “0-3 months ahead of the present.”" Anthropic's constitution notes that it "is likely to change in important ways in the future" (opening). Both quotations repeat the companies' own documents; neither original was read here. ^f1
- **Taxonomy.** Tillman names four inertial forces: "direct inertia, institutional inertia, user-and-developer inertia, and norm-setting inertia" (Kinds of Inertia). The taxonomy is original. Their sizes are not estimated. ^f2
- **Evidence cited for direct inertia.** Experiments are said to show that a teacher model's intentions pass to a student model "even when every case of these intentions being actually carried out is removed" (Direct Inertia). This repeats studies in a footnote that was not read. ^f3

## Views

- **Tillman: today's spec choices will shape far more capable models.** "My thesis is that the behavioral targets that spec authors set for present LLMs will have a large influence on the behavior of future, more powerful LLMs." Overall, "significant stickiness is plausible through several distinct channels" (introduction). ^v1
- **Tillman: inertia peaks in a fast takeoff.** In a software intelligence explosion, supervisors would likely carry the previous spec forward "as a conservative default when they are making decisions under stress". Tillman gives reasons to doubt that AI help would make rewriting the spec easy (Institutional Inertia). ^v2
- **Tillman: public norms can block power grabs, but their strength is unknown.** If model impartiality becomes common knowledge, "it becomes harder for a company to create, or a government to demand, a model without impartiality". But "It seems to me currently undetermined how substantial this kind of inertia will be" (Norm-Setting Inertia). ^v3
- **Tillman: prepare to change, and watch for formative moments.** Tillman recommends "(1) building transition infrastructure for high-consequence behaviors, which it might be important to change in the future, and (2) identifying “wet cement” moments, that one should be wary not to sleepwalk into" (Recommendations). Transition infrastructure means alternative specs, datasets, RL environments, evaluations and limited deployments.
  - The main example is preparing to turn corrigibility down, which rests on a view the author flags as uncertain: "This is a disputed thesis, one that I might be wrong about".
  - The wet-cement examples are behaviour toward people other than the model's principals, and the use of ambient knowledge about users. ^v4
- **Tillman: users and downstream software lock behaviour in.** Tillman cites user attachment, asserting that "it was hard for OpenAI to drop GPT-4o for this reason". The essay also points to downstream systems that assume current refusal behaviour (User-and-Developer Inertia). ^v5
