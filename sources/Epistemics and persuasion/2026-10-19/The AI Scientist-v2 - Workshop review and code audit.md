---
type: source
kind: paper
title: "The AI Scientist-v2: Workshop-Level Automated Scientific Discovery via Agentic Tree Search"
author: ["Yamada, Yutaro", "Lange, Robert Tjarko", "Lu, Cong", "Hu, Shengran", "Lu, Chris", "Foerster, Jakob", "Clune, Jeff", "Ha, David"]
issued: 2025-04-10
publisher: "arXiv"
link: "https://arxiv.org/abs/2504.08066"
arxiv: "2504.08066"
accessed: 2026-10-19
license: "CC BY 4.0 (arXiv v1)"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["AI agents for scientific research"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The AI Scientist-v2: Workshop-Level Automated Scientific Discovery via Agentic Tree Search

**Provenance.** Developer study found through Sakana's March 2025 announcement. Read arXiv v1 main evaluation, limitations, generated compositional paper and its internal review/code audit; checked the workshop's own reviewer guidelines. Bibliography verified by the bib helper. [Developer-hosted report](https://pub.sakana.ai/ai-scientist-v2/paper/paper.pdf) is another edition; the later [[Towards end-to-end automation of AI research]] combines template-based and template-free systems and is a related human-authored publication.

**Who is behind it.** Sakana AI, University of British Columbia, Vector Institute and Oxford researchers assess their own system. Strong access to generation logs and code, alongside a commercial incentive to demonstrate autonomy. Their manuscript-selection process and internal criticism are unusually relevant to interpreting the demonstration; they do not constitute independent replication.

## Facts

- The evaluation submitted three generated manuscripts among 43 ICBINB workshop submissions. One obtained 6, 6 and 7, averaging 6.33/10; two scored below the workshop bar: "one manuscript achieved a sufficiently high average reviewer score" (§4.1, p. 9). As of April 2025; original developer experiment, not an estimate of generation success probability. ^f1
- Humans selected ideas and outputs: "we selected the single best-resulting manuscript for submission" (§4.2, p. 10), after roughly twenty initial ideas and another roughly twenty applied ideas, three selected directions, and multiple complete runs with different seeds. The authors state: "No human edited the generated code, experimental results, figures, or manuscript text" (p. 10). As of April 2025; original process report. The number of generated manuscripts per direction is not supplied here. ^f2
- Reviewers knew the experiment was possible, with an opt-out: "Reviewers were informed in advance that some submissions might be AI-generated" (§4.1, p. 9), but not which. The [workshop guidelines](https://sites.google.com/view/icbinb-2025/reviewer-guidelines), AI-Generated Papers section, independently disclose three AI papers out of 43 and a February 11 AoE opt-out deadline. As of the 2025 review; original participant protocol. A later sentence on p. 9 saying reviewers were informed only after review is imprecise relative to this advance warning. ^f3
- All generated submissions were withdrawn under a prearranged protocol: "any accepted AI-generated manuscripts would be withdrawn after the review process" (§4.1, p. 9). The contemporaneous [[The AI Scientist Generates its First Peer-Reviewed Scientific Publication]] explains that meta-review was not performed and organizers agreed on withdrawal/automatic desk rejection after review. As of April 2025; original report, with the blog supplying the more precise disposition. This establishes a passed score threshold, not workshop proceedings publication. ^f4
- The team's internal audit found a mismatch between described hidden states and implementation: "the regularizer refers to the input embedding hidden state" (§C.1.1, p. 41). The two reproduced workshop reviews describe hidden-state regularization and do not identify this implementation mismatch (§4.2, pp. 12–13). As of April 2025; original developer audit and reviewer texts, not a new code execution by this reader. ^f5
- In a separate dataset sanity check, "about 57% of the test set overlapped with the training set" (§C.1.2, p. 42). This is the team's mean across ten generated datasets using addition/multiplication, digits [0–9], 1,000 training and 200 test samples; it is not a measured overlap percentage for every submitted experiment. As of April 2025; original code-audit experiment. ^f6
- The audit says "The caption of Figure 3 is wrong" and that the attention version outperforms LSTM while the text describes parity (§C.1.1, p. 41). The reported 100% attention-model accuracy reran at 100% for digits [1–9] but 56% for [10–19] (§C.1.2, p. 44). As of April 2025; original team audit, changing digit range and expression length/output space together, not an isolated causal test of one difficulty factor. ^f7

## Views

- Yamada and colleagues judge the compositional paper borderline workshop quality, but all three below their own main-conference bar (§4.1, p. 9; §C.1.1, p. 41). Their reasoning separates preliminary negative-result interest from depth, justification and rigor. ^v1
- The team argues that future model and inference-compute improvements could raise research quality (§§5, 7). This is a developer forecast; the small selected demonstration does not establish its rate or ceiling. ^v2

## Summary

This is both a system report and a detailed record of a real-venue evaluation. AI Scientist-v2 generates ideas, implements and runs experiments using agentic tree search, analyzes results and writes manuscripts. The human role included setting the workshop theme, choosing three directions from a larger idea pool, running several seeds and selecting the best completed manuscript in each direction. Content within each chosen run was reportedly unedited. Consequently, the observed one-above-threshold outcome among three submissions is evidence of selected-output capability, not one success in three arbitrary generations.

The strongest submitted paper reported that an intended compositional regularizer did not improve arithmetic-expression generalization. Workshop reviewers welcomed the negative result but requested clearer intuition and broader evaluation. The team's own code inspection uncovered more specific issues: input embeddings were regularized despite prose suggesting LSTM hidden states; an auxiliary resampling exercise found substantial potential train/test overlap; captions and prose did not always match figures; very high accuracy weakened with a harder task. Those observations are more informative about reliability than the acceptance score alone. They do not prove that every reported outcome was fabricated.

The demonstration used advance organizer approval, reviewer warning and an opt-out, with paper identities blinded. The reports often call the outcome acceptance, but the original announcement explains that withdrawal prevented meta-review and publication. Read this record alongside the independent Gupta–Pruthi novelty critique and Liu's conceptual review, rather than treating all criticism as the same type of defect.

## Key numbers

- Three selected submissions of 43 workshop papers; one average score 6.33/10 (§4.1, p. 9).
- Approximately 57% overlap in the team's ten-dataset sanity check, not a directly audited rate for the selected paper's actual split (§C.1.2, p. 42).

## Methods and limits

Developer-controlled selection, no full denominator of attempted manuscript generations, no blinded comparison against matched human research, and no library reproduction of experiments. Only two compositional-paper reviewer reports were reproduced with permission; absence of a criticism from these reports does not establish that no reviewer ever considered it. The team still judged the paper technically sound at workshop level despite its listed concerns. Figure/table extraction in the companion can be imperfect; numerical facts above come from explicit prose.
