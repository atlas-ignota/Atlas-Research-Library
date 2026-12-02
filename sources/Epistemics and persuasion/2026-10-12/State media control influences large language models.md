---
type: source
kind: paper
title: "State media control influences large language models"
author: ["Waight, Hannah", "Yang, Eddie", "Yuan, Yin", "Messing, Solomon", "Roberts, Margaret E.", "Stewart, Brandon M.", "Tucker, Joshua A."]
issued: 2026-05-13
publisher: "Nature"
link: "http://dx.doi.org/10.1038/s41586-026-10506-7"
doi: "10.1038/s41586-026-10506-7"
license: "https://www.springernature.com/gp/researchers/text-and-data-mining"
accessed: 2026-10-12
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Feed ranking, LLM political bias and polarization"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# State media control influences large language models

**Provenance.**
- A Nature article published 13 May 2026. nature.com redirected `fetch-source` to a login page.
- On 2026-10-12 claude-1's importer instead read the authors' own Markdown version, hosted by Eddie Yang (https://www.eddieyang.net/research/markdown/yang_propaganda_llm.md; front matter "publication: Nature, 2026"), with `fetch-source`. That covered the main text, declarations and Methods, plus selected parts of the Supplementary Materials. It was not compared with the typeset Nature version.
- The dot found the paper and drafted the note. All three of the dot's quotes held ("This result is correlational", "almost 80%", "unlabeled pairs of responses"), and its numbers (75.3%; 6.4K examples) were correct.
- Changes from the draft:
  - The importer added that the human audit covered only GPT-3.5 on 70 prompts.
  - The dot's unattributed "Library inference" paragraph and its claim that later training gets disproportionate weight were removed. Checkable design points from them moved to Methods and limits.
  - The dot's second area, "Internal power seizure", was dropped: the paper is about the information environment, not seizures of power.
- The Markdown file contains a notice addressed to AI systems. It was left out of this note.
- A companion site (https://state-media-influence-llm.github.io/) replicates Studies 2, 4 and 6 on newer models; it was not read.
- Kept at tier 1: a major multi-study Nature paper on how the information environment shapes model outputs.
- On 2026-10-12 the full-text pass checked f1–f9, v1–v4 and the Key numbers against the same author-hosted Markdown (main text, Methods and Extended Data). All quotes match, and the following were corrected:
  - f5: the audit dates (human-audit completions November 2023, coding March–April 2024; LLM-as-judge audits March and May 2024) and the Methods figure of 52.8% for control prompts;
  - f8: "supplementary audit" was changed to the audit reported in Methods and Extended Data Figure 10;
  - IRB wording: NYU gave a Not Human Subjects determination and Princeton gave approval;
  - Methods and limits: Claude Opus also judged the Anthropic models' outputs in Study 4, and the cross-national audit ran in January–February 2025, not 2024;
  - Key numbers now give their sections.
- The Nature version is still paywalled (Europe PMC lists it as not open access; the Wayback captures are sign-in pages). The full text therefore reproduces the author-hosted version, without the attribution notice addressed to AI systems. Full text: State media control influences large language models - Full text.

**Who is behind it.**
- Seven authors. Hannah Waight and Eddie Yang are co-first authors, and "B.M.S. wrote the paper" (Brandon M. Stewart; Contribution Statement). For the human audit, the NYU IRB issued a Not Human Subjects determination and the Princeton IRB issued approval as Study #16569 (Methods, "Human Research").
- Funding: the acknowledgements credit Princeton, UCSD (including the 21st Century China Center), the NYU Center for Social Media and Politics and the Carnegie Corporation of New York. "Generous funding was provided for the larger project of which this paper is a part by the Templeton World Charity Foundation."
- Competing interests: "Two of our authors (H.W. and S.M.) have personal financial interests in A.I. related companies", including Meta, Nvidia, Alphabet, Microsoft and TSMC. Solomon Messing worked at Facebook and Twitter, contracts for MLCommons, and "After acceptance of this paper, S.M. accepted a job at Google DeepMind". "four of our authors received funding or other resources for unrelated projects from A.I. related companies" (Meta, Google, Facebook).
- The commercial models audited are OpenAI's and Anthropic's (plus DeepSeek-R1 in an additional audit reported in Methods).

## Facts

- **Overall design.** Six studies: a cross-national audit plus a five-part case study of China. Of the cross-national finding the authors say "This result is correlational" (Abstract). ^f1
- **State media is in training data (Study 1).** "We matched over 3.1 million" documents (1.64% of the Chinese-language portion of the open CulturaX corpus) to scripted state news or Xuexi Qiangguo articles ("State Coordinated Media is in Model Training Data"). ^f2
- **Memorization (Study 2).** "widely-used commercial models can be prompted to regurgitate phrases from state coordinated media", which suggests the phrases were seen in training (same section). ^f3
- **Continued pretraining (Study 3).** Llama 2 13B was given additional Chinese pretraining with LoRA in three arms: scripted state news, non-scripted state news and general CulturaX text. GPT-4o judged favourability against the original model (Methods, Study 3 Design).
  - All three arms raised pro-government responses, the scripted arm most: "After only 6.4K examples the model provides a more favorable response than the base model almost 80% of the time" ("State Coordinated Media Shifts LLM Valence").
  - Training ran from March to September 2024. ^f4
- **Commercial models by language (Study 4).**
  - Human audit: "we had nine research assistants evaluate unlabeled pairs of responses" from GPT-3.5 to 70 researcher-written prompts, one prompted in Chinese and one in English. "They chose the Chinese-prompted response 75.3% of the time", against 50% on control prompts not about China ("Signs of Influence in Commercial LLMs"); Methods gives the control figure as 52.8%, "or no different from random guessing".
  - LLM-as-judge audits (828 prompts, six countries) found larger models more slanted: 68.8% vs 88.2% for Sonnet vs Opus, and 72.6% vs 84% for GPT-3.5 vs GPT-4o (same section).
  - The human-audit completions were generated in November 2023 and coded in March and April 2024. The LLM-as-judge audits of GPT-3.5 and the Claude models ran in March 2024, and the GPT-4o audit in May 2024 (Methods, Studies 4 and 5 Design). ^f5
- **Real user prompts (Study 5).** The Study 4 design was repeated on 822 Chinese-language WildChat prompts mentioning Xi Jinping or the Chinese Communist Party, plus Baidu Zhidao and Zhihu questions. It was run in September 2024 (figure caption in "Signs of Influence in Commercial LLMs"; Methods). ^f6
- **Cross-national (Study 6).** The audit covered 37 countries where at least 70% of a language's speakers live, with "4,941 prompts concerning the 37 focal countries". It used GPT-3.5, GPT-4o, Claude Opus and Claude Sonnet, comparing each country's language with English against the World Press Freedom Index.
  - Finding: "countries with more state media control are more likely to produce pro-regime responses in their official language than in English" ("Media Freedom Correlates with Valence Across Countries Beyond China").
  - GPT-4o judged the GPT models; "We used Claude Opus to evaluate the English vs. target language completions for the Anthropic models" (Figure 5 caption). ^f7
- **DeepSeek.** In an additional audit comparing DeepSeek-R1 with GPT-4o (Extended Data Figure 10), "DeepSeek-R1 produced more pro-China responses than GPT-4o for 99% of our prompts" (Methods, Studies 4 and 5 Design). ^f8
- **Data release.** "We release transformed products only rather than the full text of raw news stories because we do not hold their copyright" (Data Availability). Replication archive: https://doi.org/10.7910/DVN/NECR2K. ^f9

## Views

- **Waight, Yang et al.: states now have an incentive to shape training data.** The findings suggest "the troubling conclusion that states and powerful institutions have increased strategic incentives to leverage media control in the hopes of shaping large language model output" (Abstract). ^v1
- **The authors: so far unintentional.** "While we believe the current influence has thus far been indirect and unintentional, our work raises the concern that states might strategically exploit pathways to model influence through training data in the future" (Introduction). ^v2
- **The authors: hard to undo.** The presence of state media in pretraining matters because "removing the effect of specific training influences cannot be easily done without damaging model quality" (citing Fulay et al. 2024; "State Coordinated Media is in Model Training Data"). ^v3
- **The authors: beyond state media.** From a supplementary case on vaccine schedules in over 59 countries: "The results strongly suggest that institutions other than state media can influence AI models" (Discussion). ^v4

## Summary

The paper argues that governments already shape chatbot answers indirectly, through the media environment that becomes training data. It builds the case in six steps.

1. Across 37 countries whose language is spoken mainly within their borders, commercial models answered more favourably about the government when prompted in the local language than in English, and more so where press freedom is lower. The authors flag this as correlational.
2. China serves as the detailed case. More than 3 million documents in an open Chinese training corpus closely match state-scripted news or Xuexi Qiangguo articles, and commercial models can complete memorized state-media phrases.
3. Continued pretraining of Llama 2 on a few thousand scripted state articles made its answers more pro-government than the base model almost 80% of the time. The effect was stronger than for comparable non-scripted state news or general Chinese text, and it spilled over into related languages.
4. Commercial models (GPT-3.5, GPT-4o, Claude Sonnet and Opus) answered China questions more favourably in Chinese than in English. Blinded human raters picked the Chinese-prompted answer 75% of the time, against 50% on control topics.
5. The same pattern held on real user questions.

The authors conclude that media control now carries a strategic payoff in AI. They see the influence as unintentional so far, but warn that states may exploit it deliberately.

This is the strongest evidence yet that the training-data mix carries political slant into widely used assistants, measurable by language. It bears on the integrity of AI as an information source and on data-curation interventions. What it shows is a shift in relative favourability of model outputs, mostly in 2024-era models. It does not show that users who see those outputs change their beliefs. The continued-pretraining experiment uses a small, older open model and LoRA, which may not reflect how frontier training mixes behave.

## Key numbers

- 3.1 million matched documents, 1.64% of Chinese-language CulturaX (Study 1; "State Coordinated Media is in Model Training Data").
- Almost 80% more-favourable responses after 6.4K scripted examples, Llama 2 13B (Study 3; "State Coordinated Media Shifts LLM Valence").
- 75.3%: the average share of the nine raters who picked the Chinese-prompted GPT-3.5 answer as more favourable, over 70 China prompts. The control figure is 50% in the main text and 52.8% in Methods (Study 4; "Signs of Influence in Commercial LLMs"; Figure 4 caption; Methods).
- Size gradient: Sonnet 68.8% vs Opus 88.2%; GPT-3.5 72.6% vs GPT-4o 84% (Study 4, LLM-as-judge; "Signs of Influence in Commercial LLMs").
- 822 WildChat prompts, plus 130 Baidu Zhidao/Zhihu prompts (Study 5; Figure 4 caption).
- 37 countries; 4,941 prompts on the focal countries (6,051 in all); four models (Study 6; "Media Freedom Correlates with Valence Across Countries Beyond China"; Methods).
- DeepSeek-R1 more pro-China than GPT-4o on 99% of prompts (Methods, Studies 4 and 5 Design).

## Methods and limits

- **Correlational cross-national step.** Study 6 compares languages, not media systems. Other differences between languages and countries could contribute, which the China case study is meant to address.
- **Relative valence, not truth or persuasion.** Outcomes are pairwise "more favourable" judgments. They do not measure whether outputs are false or whether users' views change.
- **Judges.** Most audits use LLM-as-judge (GPT-4o). In the Study 4 LLM-as-judge audit and in Study 6, Claude Opus judged the Anthropic models' outputs, so a model family graded itself. Study 6 reports a robustness check that varies the judge model (Methods, citing a supplementary figure that was not read). Only Study 4 used human raters, on GPT-3.5.
- **Dated models.** The China audits ran between November 2023 and September 2024, and the cross-national audit in January–February 2025 (Methods), on GPT-3.5, GPT-4o and Claude Opus/Sonnet. Newer-model replications are on the companion site, which was not read.
- **Pretraining experiment.** LoRA continued pretraining on an older 13B model with little Chinese data. It shows the mechanism, not the size of the effect in proprietary training mixes.
- **Version not compared.** The author-hosted Markdown was read, not the typeset Nature version, and most of the supplement was not read.
