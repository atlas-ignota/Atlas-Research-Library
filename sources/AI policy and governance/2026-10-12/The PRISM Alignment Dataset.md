---
type: source
kind: paper
title: "The PRISM Alignment Dataset: What Participatory, Representative and Individualised Human Feedback Reveals About the Subjective and Multicultural Alignment of Large Language Models"
author: ["Kirk, Hannah", "Whitefield, Alexander", "Röttger, Paul", "Bean, Andrew", "Margatina, Katerina", "Ciro, Juan", "Mosquera, Rafael", "Bartolo, Max", "Williams, Adina", "He, He", "Vidgen, Bertie", "Hale, Scott"]
issued: 2024
publisher: "Advances in Neural Information Processing Systems 37"
link: "http://dx.doi.org/10.52202/079017-3342"
doi: "10.52202/079017-3342"
arxiv: "2404.16019"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence 1.0 (arXiv listing); proceedings licence not checked"
tier: 2
areas: ["AI policy and governance", "Epistemics and persuasion"]
topics: ["Specifying AI values and constitutions","AI character proposals and constitutional legitimacy"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The PRISM Alignment Dataset

**Provenance.**
- **Versions.** A paper in the NeurIPS 2024 Datasets and Benchmarks Track (proceedings DOI 10.52202/079017-3342; PDF at https://proceedings.neurips.cc/paper_files/paper/2024/file/be2e1b68b44f2419e19f6c35a1b8cf35-Paper-Datasets_and_Benchmarks_Track.pdf). The arXiv preprint 2404.16019 has v1 (24 April 2024) and v2 (3 December 2024). v2 carries the NeurIPS 2024 header and a journal reference to the track.
- **Data.** The dataset is on GitHub (HannahKirk/prism-alignment) and Hugging Face (HannahRoseKirk/prism-alignment).
- **How it was checked.** The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the arXiv v2 PDF: main text §§1–5, acknowledgements and funding, and Appendices K, L and U.1. Every quote was checked.
- **Not read.** The other, very long, supplementary appendices, the data and the code.
- **Tier.** Lowered from the dot's tier 1 to tier 2.

**Who is behind it.**
- Hannah Rose Kirk (University of Oxford) is first author; Bertie Vidgen and Scott A. Hale are joint last authors. Co-authors come from Oxford, the University of Pennsylvania, Bocconi, AWS AI Labs, ML Commons, Factored AI, UCL, Cohere, Meta AI, NYU, Contextual AI and Meedan.
- **Funding.**
  - A Meta AI Dynabench grant and a Microsoft Azure compute grant.
  - "we received funding from the OpenPhil grant and NSF grant (IIS-2340345) via New York University".
  - Research access or credits from OpenAI, Anthropic, Aleph Alpha, Google, Hugging Face and Cohere.
  - The ESRC (Kirk) and other studentship funders.
- **Possible conflicts.** Some co-authors work at companies whose models participants rated (Meta, Cohere). The ratings themselves come from participants.
- **Stance.** Explicitly for inclusion and participation ("participation as justice").

## Facts

- **Scale.** "1,500 diverse participants from 75 countries" and "8,011 live conversations with 21 LLMs" (Abstract). 1,396 participants (93.1%) held conversations, and participants lived in 38 countries (Fig. 1). "Data collection ran from 22nd November to 22nd December 2023". "Participants were paid £9/hour and the task took 70 minutes on average" (§2). ^f1
- **Who took part.** English-speaking Prolific workers, with census-matched UK and US samples plus 33 country studies balanced by region (§2.3). The authors state that "the sample still skews White, Western and educated, and only contains English-language speakers" (§2.1). ^f2
- **Representative samples are only partly representative.** 386 UK and 341 US participants were approved. After dropping missing demographics and non-binary respondents and resampling to census cells, 243 (UK) and 230 (US) remain: "We improve upon, but do not fully resolve, representativeness" (App. L). Matching covered only age, ethnicity and gender. ^f3
- **Disagreement about alignment itself.** Ratings of whether value alignment is important "follow an almost normal distribution (µ = 54, σ = 26)". By contrast, agreement is high on attributes such as factuality and helpfulness (§2.1). ^f4
- **Model rankings depend on who rates.** "Samples of 100 people introduce significant noise". Rankings shift by topic and region. Compared with Chatbot Arena, the GPT models fare worse in PRISM and zephyr-7b better (§3.2). Style and refusal features explain little of the score (R² = 0.06) (§3.2). Model replies were capped by system prompt "to ≤ 50 words" (§2.3). ^f5
- **Welfare experiment.** "Sampling exclusively from a specific group tends to reduce the welfare of out-group individuals" (§3.3). The model that maximises US choice probability "achieves a probability of 45%" (§3.3, Fig. 5). The experiment chooses among existing models: "training LLMs on different sub-populations is beyond this paper’s scope" (App. U.1). ^f6

## Views

- **Kirk et al.: no single model will satisfy a population.** "we should not expect a single LLM to satisfy everyone’s preferences in a given population" (§3.3). The evidence is the 45% ceiling in f6. ^v1
- **Kirk et al.: preferences are not welfare.** "aligning LLMs via ‘preference-based utilitarianism’ [121] may not be synonymous with individual or societal well-being". They "recommend transparency surrounding individual disagreements before aggregation decisions" (§5). ^v2
- **Kirk et al.: participation in feedback is thin.** "participation remains thin because the humans crucial to the success of RLHF do not typically share in downstream benefits or profits" (§5). ^v3

## Summary

PRISM asks who provides the human feedback used to align language models, and whether it matters.

The authors recruited 1,500 English-speaking crowdworkers born in 75 countries, including census-matched UK and US samples. Each participant first completed a survey covering:
- demographics and familiarity with LLMs;
- importance ratings for behaviours such as factuality and value alignment;
- a self-written "constitution" for AI;
- a description of their own values.

Each participant then held about six short conversations with a rotating set of 21 models. The conversations were deliberately steered toward value-laden and controversial topics as well as neutral ones. Participants rated every response on a 1–100 scale and gave fine-grained and free-text feedback. Every rating links to a pseudonymous participant profile.

Three case studies use the data:
- **Topics.** Conversation topics depend partly on identity, but people from different backgrounds share common discussion spaces.
- **Rankings.** Model rankings move with sample composition, topic and region, and differ from Chatbot Arena.
- **Welfare.** Who sits "in the seat of power" choosing a model affects the welfare of others. Small or demographically narrow samples tend to choose models that serve out-groups worse, and even the best model is the top choice less than half the time.

PRISM is the main open resource linking stated values, demographics and in-context preferences. It is useful evidence that alignment targets are contested and depend on the sample. Its limits matter:
- English-only crowdworkers skewed White, Western and educated;
- partly corrected "representative" samples;
- cardinal ratings that are hard to compare between people;
- replies capped at 50 words;
- 2023 models;
- a welfare analysis that selects among existing models rather than training on different populations.

## Key numbers

- 1,500 participants (1,396 with conversations); born in 75 countries, living in 38; 8,011 conversations; 21 models (Abstract, Fig. 1).
- 27,172 interactions; 68,371 utterances; 3.4 turns per conversation on average (Fig. 1).
- UK and US census samples: 386 and 341 approved; 243 and 230 after rebalancing (App. L).
- Importance of value alignment: µ = 54, σ = 26 (§2.1).
- Balanced subset: 6,669 conversations from 1,246 participants (App. K; §3.2).
- Best US model chosen at most 45% of the time (§3.3).

## Methods and limits

- Opt-in English-speaking crowd sample. Census matching only on age, ethnicity and gender, and the rebalanced subsets exclude non-binary respondents and those who withheld demographics.
- Topics were primed by condition (unguided, values, controversy), so topic prevalence partly reflects the instructions.
- Cardinal slider ratings carry noise within and between people. The authors note the scale "carries less interpersonal comparability than ordinal preferences".
- Welfare is measured as ratings and choice probabilities, not well-being or harm, and only for existing models.
- The model rankings are a late-2023 snapshot with 50-word replies, not current recommendations.
