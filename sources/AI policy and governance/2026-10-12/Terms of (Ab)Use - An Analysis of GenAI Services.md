---
type: source
kind: paper
title: "Terms of (Ab)Use: An Analysis of GenAI Services"
author: ["Pandit, Harshvardhan J.", "Blankvoort, Dick A. H.", "Shaaban, Adel", "Luccioni, Sasha", "Birhane, Abeba"]
issued: 2026-03-19
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.18964"
arxiv: "2603.18964"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["AI policy and governance"]
topics: ["Law-following AI and legal benchmarks"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Terms of (Ab)Use: An Analysis of GenAI Services

**Provenance.**
- An arXiv preprint: v1 dated 19 March 2026; v2, which is the version read, dated 20 March 2026.
- The paper states: "Peer-reviewed, to be presented at ACM Conference on Fairness, Accountability, and Transparency (FAccT) 2026". The ACM version was not checked.
- Supplementary materials and updates are at https://aial.ie/research/terms-of-abuse; that site was not read.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the main text (§§1–6), the acknowledgements and Appendix A (the list of documents analysed), and checked every quote.
- Not read: the codebook (Appendix B) and the full findings (Appendix C). The archived contracts were not audited.

**Who is behind it.**
- Harshvardhan J. Pandit, Dick A. H. Blankvoort, Adel Shaaban and Abeba Birhane (AI Accountability Lab, Trinity College Dublin), and Sasha Luccioni (Hugging Face).
- The lab "is supported by grants from the John D. and Catherine T. MacArthur Foundation, the AI Collaborative of the Omidyar Group, Luminate Foundation, European AI & Society Fund, and Bestseller Foundation".
- **Explicit consumer-rights advocacy.** The authors submitted their preliminary findings to the EU's Digital Fairness Act consultation and plan to work with civil-society groups (§6). The legal readings are the authors' own arguments, not decided law.
- Anthropic's Claude is one of the six services analysed.

## Facts

- Scope: six consumer services, two from each of three groups: big tech (Gemini, Copilot), "emergent non-US providers" (Mistral's Le Chat, DeepSeek) and new prominent providers (ChatGPT, Claude). The study covers the consumer side from an EU perspective and "excluded enterprise services and features" (§3.1). This is a purposive sample. ^f1
- Snapshot date: "we only used archived copies of terms and documents as found on 6th November 2025. In total, we identified and annotated 21 documents" (§4). Claude, Le Chat and ChatGPT "updated their terms, usage policies, or privacy policies after 20th November 2025", and those updates were not analysed (Updates, after §6). Treat company-level findings as of November 2025. ^f2
- Inclusion rule: linked documents were included only if "clearly mentioned as being ‘part of the terms’". For example, OpenAI's privacy policy was excluded because it "does not form part of these Terms" (§3.1). Something missing from this corpus may still be disclosed elsewhere. ^f3
- Method: a codebook of "59 questions grouped under 5 sections" (§3.2), applied by "6 unique pairs of 4 annotators which resulted in 12 total annotations" (§3.3).
  - Discrepancies were resolved by one annotator with legal experience. No reliability statistic is reported.
  - The per-service counts the paper gives for its "57 cases" add up to 58, and those for its "29 cases" add up to 28 (§3.3). ^f4
- Warranty disclaimers: the Abstract says "All terms in our analysis contained language that explicitly discards assurances regarding the quality, availability and appropriateness of the service, regardless of whether the service is free or paid". Table 2 also marks all six. But §4.4 says "All terms except Google included a warranty disclaimer". This is an internal inconsistency. ^f5
- Training on user data: "All providers, except Google, explicitly asserted that the user inputs and outputs would be used for training GenAI models by the provider ... and the only option provided to users was to opt-out" (§4.3). Google's privacy policy, which King, Klyman et al. report contains the training language, was out of scope.
  - For Claude: "even if the user opts out, if the user gives feedback (e.g. by clicking the thumbs up/down buttons in chat), their conversations would be used for training" (§4.3). ^f6
- Liability for outputs: all terms said the user was "solely responsible for ensuring all outputs produced through the service met requirements and prohibitions" (§4.2). ^f7
- Jurisdiction: DeepSeek "was the only service that stated only the laws of China applied regardless of the consumer’s location" (§4.4). ^f8
- Not studied: "advertisements, marketing such as on websites", and information given in the service interfaces (§5.3, limitation 3). ^f9

## Views

- **Pandit et al.: the terms leave consumers unable to comply.** "consumers suffer from lack of necessary information, significant imbalance of power, and have responsibilities they cannot materially fulfil without violating the terms" (Abstract). The argument is that users carry liability for outputs shaped by training, hidden system prompts and filtering they cannot see or control. ^v1
- **The authors: the terms are probably unfair under EU law.** The terms "are likely to not be in good faith and are imbalanced, thereby making them potentially unfair for consumers" (§1). On DeepSeek's China-only law clause they go further: it "is thus unfair within the meaning of UCTD" (§5.2.3). This is the paper's firmest legal conclusion. ^v2
- **The authors: regulators should act.** For example, "Consumer protection authorities should investigate the nature of GenAI services and the extent to which consumers can fulfil assigned responsibilities in terms" (§5.1.2). They also say regulation may be needed to limit how liability is shifted, and they call for studies of marketing claims against the disclaimers. ^v3
- **The authors: the disclaimers imply a dilemma.** "either these services or their providers are not capable of achieving sufficiently good qualities, or that the providers use these statements to avoid responsibilities" (§5.2.3). This is rhetorical. Standard boilerplate disclaimers have other explanations, and statutory consumer rights can apply regardless. ^v4

## Summary

The authors read and coded the consumer terms of six major chatbot services, as archived in November 2025, from the standpoint of an EU consumer. They used a 59-question codebook and two independent annotations per service. The common pattern:
- Providers describe no specific features or quality, and disclaim accuracy and fitness for purpose.
- They can change the service without notice.
- They make users solely responsible and liable for both inputs and outputs, under threat of suspension or termination.
- They train on inputs and outputs by default with opt-out only, while most forbid users from training on outputs.
- DeepSeek alone applies Chinese law.

The authors argue these terms likely breach EU "good faith" and "significant imbalance" tests under the Unfair Contract Terms Directive. They recommend that consumer authorities investigate, that providers redraft their terms, and that regulators consider new rules on liability shifting and output-use restrictions.

This is a documented snapshot of how frontier labs push risk onto users by contract, and a reusable coding method. Its limits:
- It analyses documents only. It does not show consumer harm, consumer understanding or how courts would enforce the terms.
- It deliberately excludes marketing, which the authors themselves say is central to the consumer-law analysis.
- The tables and the prose sometimes disagree, so check specific provider-level claims against the paper's text before reuse.

## Key numbers

- 6 services; 21 documents; snapshot of 6 November 2025 (§4).
- Codebook: 59 questions in 5 sections (§3.2).
- 4 annotators in 6 pairs, giving 12 annotations; 57 one-sided and 29 conflicting discrepancies as stated, though the listed per-service counts sum to 58 and 28 (§3.3).
- All providers except Mistral split their terms across several documents (§4.5).

## Methods and limits

- Documents only, from one EU consumer perspective; implementation in member states was excluded.
- Purposive sample of six providers. Contract snapshots are from November 2025, and three providers updated their terms afterwards.
- No inter-annotator reliability statistic.
- Internal inconsistencies between the tables and the prose:
  - Table 3 marks "Underlying model user access" for all six, while §4.2 says users "had no access to the underlying models".
  - Table 4 marks human moderation as absent for Claude, Copilot and ChatGPT, while §4.3 says the terms of Anthropic, Microsoft and OpenAI "mentioned human involvement in review of inputs and outputs".
  - The warranty-disclaimer count differs between the Abstract and Table 2 on one side and §4.4 on the other (f5).
  - The discrepancy totals do not add up (f4).
- The legal conclusions are the authors' arguments under the UCTD and UCPD. They were not checked by a specialist here.
