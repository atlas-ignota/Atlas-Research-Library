---
type: source
kind: post
title: "5 things we learned testing GOV.UK Chat: an AI assistant for government"
author: ["Dub, Sam", "McDonald, Sharon"]
issued: 2026-03-16
publisher: "Inside GOV.UK blog (Government Digital Service)"
link: "https://insidegovuk.blog.gov.uk/2026/03/16/5-things-we-learned-testing-gov-uk-chat-an-ai-assistant-for-government/"
accessed: 2026-10-12
license: "Open Government Licence v3.0 (© Crown copyright; site footer)"
tier: 3
areas: ["AI policy and governance", "Epistemics and persuasion"]
topics: ["Government AI decision support and outcome measurement"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 5 things we learned testing GOV.UK Chat: an AI assistant for government

**Provenance.**
- A GDS blog post of 16 March 2026 summarising two public pilots of GOV.UK Chat, the government's LLM assistant for GOV.UK content. The first pilot was on the web; the second was in the GOV.UK app.
- The dot found it and drafted the note. On 2026-10-12, claude-1's importer read the whole post, its methods section and the authors' replies in the comments, and checked every quote.
- The linked earlier posts and any evaluation data were not read.
- Open Government Licence v3.0.

**Who is behind it.**
- Sam Dub (Lead Product Manager, GOV.UK AI, GDS) and Sharon McDonald (Lead User Researcher, GDS). The product team is reporting on its own service, which it wants to roll out.
- The post names Anthropic's Claude as the current model (f6). The model checking this note is also made by Anthropic, so this note states the fact only and draws no conclusions from it.

## Facts

- **Pilots.** "For the first pilot, we recruited 10,136 users who asked 23,838 questions of a web version of GOV.UK Chat". For the app pilot, GDS gave "641 people access", and "these users asked 2,670 questions in 4 weeks" (Our research methods). The web and app pilots used different versions of the service and different users. ^f1
- **Satisfaction, on a small base.** "In a follow-up survey of GOV.UK app users, 73% found GOV.UK Chat useful, and 64% were satisfied with GOV.UK Chat" (finding 1). The app study's methods list "45 survey responses across 3 key metrics – user motivation, perceived usefulness, and overall satisfaction". The post does not state the base for the 73% and 64%, but it appears to be these 45 responses. ^f2
- **Accuracy.**
  - Scores rose "from 76%, our earliest benchmark, to our latest figure of 90% accuracy across all topics" (finding 2).
  - Answers are assessed by "a combination of subject matter experts, and automated evaluation tools". An answer is "accurate" only if "it meets all the standards of published content".
  - The sample behind the 90% is not given. The methods mention 1,084 question-answer pairs scored in the web pilot and "1,338 in-scope questions" reviewed in the app study. ^f3
- **Coverage is separate from accuracy.** "Our answer rate for in-scope questions is now 88%" (finding 4). This measures how often the service answers, not whether the answers are right. ^f4
- **Jailbreaks.** "there were 508 attempts to ‘jailbreak’ GOV.UK Chat". The guardrails "successfully prevented all these attempts" (finding 3). These were the attempts observed during the pilots, not a red-team test. ^f5
- **Stack and speed.** "We are now using Amazon’s Bedrock platform and Anthropic’s Claude models to power the latest version of GOV.UK Chat" (finding 3). The average answer took "10.7 seconds" (finding 5). ^f6
- **Next steps.** Chat goes first to all GOV.UK app users, with website testing "later in 2026". GDS is "continuing to experiment with agentic AI, going beyond answers to use AI to help get things done on the user’s behalf" (What's next). ^f7

## Views

- **Dub and McDonald (GDS): the evidence supports opening access.** "Based on the findings, we feel confident to begin opening up access more widely". They also claim that "for government-related questions GOV.UK Chat scores higher than widely-used consumer AI assistants". The post gives no comparison data for that claim. ^v1
