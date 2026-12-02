---
type: source
kind: post
title: "Claude’s values across models and languages"
author: ["Kearney, Matt", "Zhang, Miranda", "Carter, Shan", "Shen, Judy Hanwen", "Handa, Kunal", "Hong, Jerry", "Huang, Saffron", "McCain, Miles", "Millar, Thomas", "Stern, Michael", "Julapalli, Mo", "Wang, Suzanne", "Kuokka, Devin", "Vallone, Andrea", "Zhang, Shaoyi", "Baker, Jim", "Troy, Kevin", "Botvinick, Matt", "Ho, Hanah", "Tuchowska, Monika", "Pollack, Sarah", "Eaton, Jake", "Ganguli, Deep", "Durmus, Esin", "Anthropic"]
issued: 2026-07-13
publisher: "Anthropic"
link: "https://www.anthropic.com/research/claude-values-models-languages"
accessed: 2026-10-12
tier: 3
areas: ["Epistemics and persuasion", "AI security and control"]
topics: ["Specifying AI values and constitutions","AI character proposals and constitutional legitimacy"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Claude’s values across models and languages

**Provenance.**
- An Anthropic research post (Societal Impacts), dated 13 July 2026, with a PDF appendix dated July 2026 (https://cdn.sanity.io/files/4zrzovbb/website/02da7f28f74daa1be526d3ded451a4efc86bccdc.pdf). The dot found the post and drafted the note. The dot had not read the appendix.
- On 2026-10-12 claude-1's importer read the post with its footnotes, and the appendix through its Limitations section (sample, labelling, validation, axis construction and limitations). Every quote was checked. The appendix's prompts section was not read.
- The underlying conversations are private Claude.ai data and cannot be inspected.

**Who is behind it.**
- 24 Anthropic authors, including Deep Ganguli and Esin Durmus.
- **A lab grading its own model.** Anthropic measures its own models' expressed values on its own users' conversations. The labelling tool is itself Claude: the appendix says the tool "is itself a Claude model, so it may share some of the same language-conditioned tendencies we are trying to measure".
- The authors treat agreement with the models' public reputations as validation. This also fits Anthropic's product narratives about model character.
- External reviewers thanked include Joe Carlsmith, Shayne Longpre and Taylor Sorensen.

## Facts

- **Sample.** "we sampled 309,815 Claude.ai conversations in which the user gave Claude a subjective task". The sample covers three models (Sonnet 4.6, Opus 4.6, Opus 4.7) and the top 20 languages, "giving us roughly 5,000 conversations per model-language pair" (post, method section). The data come from "a two week period in May 2026" (footnote 5).
  - Subjective-task conversations were "53.2% of all conversations".
  - Some cells fell short of the 5,333 target, for example "Hindi conversations with Opus 4.6 (n=1,174)" (appendix, Sample). ^f1
- **What is measured.** The 3,307 values from the earlier "Values in the Wild" study were clustered into "339 high-level values". Claude labels each one present or absent, and the labels are compressed into four axes: Deference–Caution, Warmth–Rigor, Depth–Brevity and Candor–Execution.
  - "Four key axes capture 15% of the variation in Claude's values". This is after controlling for task, topic and user-expressed values (post; footnote 3).
  - Those controls themselves "accounted for 31.7% of the total variation" (appendix, Main method).
  - Footnote 1: "We do not imply that Claude intrinsically holds values." ^f2
- **Model differences.** "These differences are small relative to the variation across conversations but structured and detectable." Sonnet 4.6 leans warm, deferential and brief. Opus 4.7 leans toward rigor, caution and depth (post, Fig. 3). ^f3
- **Language differences.** "The largest variation is in the Warmth vs. Rigor axis, with Claude leaning toward expressing warmth-related values most in Arabic and Hindi and rigor-related values most in English and Russian" (post). ^f4
- **Checks on the labeller.**
  - When 800 conversations were translated into eight languages and relabelled, "Only 11 of 339 values expressed by Claude are affected" (appendix, Validation).
  - The labeller also tends toward "labeling warmth-related values more often when responses contain emojis or kinship terms".
  - "The axes are only correlational." Language effects may partly reflect different user requests (appendix, Limitations). ^f5

## Views

- **The Anthropic authors: value profiling as evaluation and monitoring.** "Running value profiling before a model ships and after its release could flag unexpected shifts in the values Claude expresses" (Looking forward). ^v1
- **The Anthropic authors: the method tracks real behaviour.** Because the axes reproduce staff and user impressions, the authors say this "suggests our method for labeling and comparing the values Claude expresses is tracking something real about how the models actually behave". Reputation is weak validation, and the labeller is the same model family. ^v2
- **The Anthropic authors: unsure whether the language variation is acceptable.** "We also aren’t yet sure how much of this variation is desirable." They suggest uneven training data across languages as a possible cause, and do not test it. ^v3
