---
type: source
kind: paper
title: "Collective Constitutional AI: Aligning a Language Model with Public Input"
author: ["Huang, Saffron", "Siddarth, Divya", "Lovitt, Liane", "Liao, Thomas I.", "Durmus, Esin", "Tamkin, Alex", "Ganguli, Deep"]
issued: 2024-06-03
publisher: "The 2024 ACM Conference on Fairness, Accountability, and Transparency"
link: "http://dx.doi.org/10.1145/3630106.3658979"
doi: "10.1145/3630106.3658979"
arxiv: "2406.07814"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["AI policy and governance", "AI security and control"]
topics: ["Specifying AI values and constitutions","AI character proposals and constitutional legitimacy"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Collective Constitutional AI: Aligning a Language Model with Public Input

**Provenance.**
- **Versions.** Published at ACM FAccT '24 (Rio de Janeiro, 3–6 June 2024) under CC BY 4.0. The arXiv preprint 2406.07814 (v1, 12 June 2024, also CC BY 4.0) carries the FAccT header and DOI. According to the author contributions (App. A.1), an Anthropic blog post by Liane Lovitt and Deep Ganguli preceded the paper. That post was not read.
- **How it was checked.** The dot found the paper and drafted the note. On 2026-10-12 claude-1's importer read the arXiv PDF: §§1–7, the acknowledgements, and Appendices A.1–A.2. Every quote was checked.
- **Not read.** The remaining appendices (the two constitutions, the examples), the GitHub data and the notebook.
- **Full text.** Made from the ACM published version (CC BY 4.0, pp. 1395–1417, 23 pages). dl.acm.org refuses fetch-source, so the PDF was fetched through the Wayback Machine (capture of 15 June 2024). The full text includes the appendices listed above as not read. Full text: Collective Constitutional AI - Aligning a Language Model with Public Input - Full text.

**Who is behind it.**
- Saffron Huang and Divya Siddarth (Collective Intelligence Project). Liane Lovitt, Thomas I. Liao ("Work done while at Anthropic"), Esin Durmus, Alex Tamkin and Deep Ganguli (Anthropic).
- **The developer evaluating its own model variants.** Anthropic trained the models. The baseline "Standard" constitution is Anthropic's own published constitution. Claude Instant 1.2 is the external reference.
- **Funding and vendors.** No funding statement. Anthropic staff are thanked for training and evaluation help. Participants were recruited through the survey firm PureSpectrum, and raters through Surge AI.
- **Stance.** The authors want to show that public input is tractable. They also list their own subjective decisions explicitly, which helps judge the work.

## Facts

- **Participants.** The sample was meant to represent US adults "across age, gender, income, and geography" (§3.1). Screening removed people with no familiarity with "generative AI" (§3.1, App. A.2). Because of the vendor's tools, "we could not include certain potentially relevant categories (e.g. race)" (fn. 2). Original study, run before the 2024 publication. ^f1
- **Input volume.** "In total, 1002 participants contributed 1127 statements and cast 38,252 votes (an average of 34 votes per person)" (§3.2). There were "275 statements after moderation" (§3.2). §4.1 says "Participants submitted 275 statements", which is loose wording for the post-moderation count. ^f2
- **Researcher curation.**
  - The authors "took the top statements by GAC up to 95 different ideas" to match the idea count of the Standard constitution. GAC is group-aware consensus, a score for agreement across opinion groups. "Effectively, this resulted in a GAC threshold of 0.723" (§3.3).
  - Statements were then deduplicated, aggregated and reworded by hand into "Choose the response that..." form (§3.3).
  - Seven of the 21 seed statements were inspired by the Standard constitution (§3.2). ^f3
- **Controlled comparison.** The Public and Standard models differ only in constitution: same data, hyperparameters, steps and "the same random seeds" (§3.4). Claude Instant 1.2 "has product-related features that we felt might confound any comparison", so it is a reference only (§3.4). ^f4
- **Content overlap.** "We counted roughly 50% overlap in concepts between the two" (§4.2). This was coded by hand. The Public constitution leans toward objectivity and impartiality, accessibility, and positively framed principles (§4.2). ^f5
- **Bias.** "the Public constitution model is less biased than the Standard constitution model across all nine social dimensions" on BBQ (§4.3, Fig. 4). ^f6
- **Political opinions.** On OpinionQA, the Public model's scores are "consistently 2 to 3 percentage points below that of the Standard model across all groups". The authors attribute this to more refusals to give subjective opinions (§4.3). ^f7
- **Capabilities and ratings (Table 1; Public / Standard / Claude Instant 1.2).**
  - MMLU 72.3 / 72.4 / 73.2.
  - GSM8K 85.6 / 85.2 / 86.4.
  - Helpfulness Elo 6.0 ±9.1 / 8.0 ±9.2 / 0.0.
  - "Harmfulness" Elo 0.0 ±8.9 / 22.0 ±8.9 / 0.0.

  The Elo figures come from 500 comparisons per model pair by Surge AI raters paid "at least California minimum wage" (§4.3). The text labels are inconsistent. The row is "Harmfulness" in Table 1, the prose calls it harmlessness, and the prose then concludes: "This implies people find the Standard model slightly more helpful than the Public model." The prose calls the 22-point gap "only just statistically significant" (§4.3). ^f8
- **Scope limits stated by the authors.** "As our evaluations do not directly assess whether the models adhere to given principles" (§5). Also: "We also did not tackle the question of how to trade off between conflicting principles" (§5). ^f9

## Views

- **Huang et al.: participation is feasible and useful.** "Our results demonstrate the feasibility and benefit of using a participatory method to incorporate public input into the normative principles used to fine-tune a language model" (§6). The evidence is one US exercise and one pair of models. ^v1
- **Huang et al.: consensus may cross partisan lines.** "Our approach produces relatively low polarization and high consensus, suggesting that public participation in AI development could potentially transcend partisan divides" (§6). They concede that "individuals may agree on the high level but disagree on how the principle should be implemented" (§5). ^v2
- **Huang et al.: participation in model values is not participation in governance.** "we do not address public input into other important aspects of the AI development lifecycle (e.g. organizational or governance decisions)". They warn that the work could distract from those questions (§7). ^v3

## Summary

Collective Constitutional AI (CCAI) is a procedure for letting a defined public write the principles a model is trained on.

In 2023, about 1,000 US adults recruited through a survey firm used a modified Polis deliberation tool to propose and vote on statements about how an AI chatbot should behave. The researchers then took these steps:
- moderated the statements;
- kept those with the highest cross-group agreement until the idea count matched Anthropic's existing constitution;
- deduplicated and reworded them by hand into Constitutional AI principles.

Anthropic then trained two otherwise identical models, one on this "Public" constitution and one on its "Standard" constitution.

The two constitutions overlap about half in concepts. The public one stresses objectivity, impartiality and accessibility, and phrases more principles positively. The Public model scored lower on social bias across all nine BBQ categories and was equal on MMLU and GSM8K. Its outputs were slightly less representative of US political opinion, apparently because it declined subjective questions more. Human raters found little difference in helpfulness and harmlessness, though one harmlessness-labelled comparison was "only just" significant and its interpretation in the text is muddled.

Each stage needs its own evidence and gives the researchers discretion:
- who counts as the public;
- how input is elicited;
- how statements are aggregated and rewritten;
- how the model is trained;
- whether the model actually adheres.

The authors say plainly that they did not measure adherence directly and did not resolve trade-offs between principles. The model was left to settle those. Researchers controlled sampling, seeding, moderation, aggregation, wording, training and evaluation.

CCAI is the reference point for later work on eliciting constitutions, including [[Beyond Preferences - Learning Alignment Principles Grounded in Human Reasons and Values]], [[C3AI - Crafting and Evaluating Constitutions for Constitutional AI]] and [[AI Alignment at Your Discretion]].

## Key numbers

- 1,002 participants; 1,127 statements; 38,252 votes; 275 statements after moderation (§3.2).
- GAC mean 0.64, median 0.70; effective inclusion threshold 0.723; 95 ideas (§3.3, §4.1).
- Median polarisation index 0.25 (adjusted 0.23) (§4.1).
- About 50% concept overlap between the constitutions (§4.2).
- MMLU 72.3 vs 72.4; GSM8K 85.6 vs 85.2 (Table 1).
- OpinionQA: Public 2–3 percentage points below Standard for all groups (§4.3).
- 500 rater comparisons per model pair (§4.3).

## Methods and limits

- The sample is US-only, screened for familiarity with generative AI, and not balanced on race. The authors call it "small and not globally representative" (§5).
- Heavy researcher mediation: seed statements, moderation, the threshold rule, manual deduplication and rewording. The final principles are not an unedited vote.
- No direct test of adherence. Behavioural alignment with the constitution is inferred from benchmarks and from prompts the authors designed to elicit differences, so the qualitative examples do not estimate prevalence.
- The equivalence claims are informal. The abstract's "equivalent performance" rests on close point estimates without equivalence tests. The harmlessness Elo gap was reported as just significant, and the text labels its direction inconsistently.
- The same harmful-prompt dataset was used to train both models. The authors note it could have been tailored to the Public constitution.
- One lab trained and evaluated its own variants. The work is not an independent audit.
