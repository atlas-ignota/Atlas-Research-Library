---
type: source
kind: report
title: "AI-Assisted Political Persuasion: Evidence from 75 Online Campaign Conversations in the 2026 UK Local Election"
author: ["Siregar, Moses H.", "Bryden, John", "Campaign Lab"]
issued: 2026-06
publisher: "Campaign Lab"
link: "https://campaignlab.uk/wp-content/uploads/2026/06/AI-Assisted-Political-Persuasion_-Evidence-from-75-Online-Campaign-Conversations-in-the-2026-UK-Local-Election.pdf"
accessed: 2026-10-12
tier: 3
areas: ["Epistemics and persuasion"]
topics: ["Durability and behavioral transfer of AI persuasion"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AI-Assisted Political Persuasion: Evidence from 75 Online Campaign Conversations in the 2026 UK Local Election

**Provenance.** A 22-page pilot report dated "June 2026" on Campaign Lab's website. It has no DOI and is not peer reviewed. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF text and checked every quote. The regression tables and figures are images in the PDF, so their coefficients were not checked beyond what the prose states. The conversation data are not public.

**Who is behind it.**
- Moses H. Siregar and John Bryden of Campaign Lab, which describes itself as "a progressive community of politically-minded progressive data scientists, researchers and campaigners" (About, p. 22).
- The pilot "made use of technology developed by Categorum AI", an AI text-categorisation platform (About, p. 22). Some outcome variables were coded with AI assistance.
- This is a first-party evaluation: the team built, deployed and assessed its own tool for one councillor candidate. The candidate, party and ward are not named, and neither is the LLM, which was reached "via the OpenRouter API" (p. 3). No funding statement appears.

## Facts

- Design: "The AI chatbot was present in all conversations. The candidate intervened in 19 conversations, representing 25.3% of the dataset" (Findings, p. 10). There is no conversation without AI, so the report studies variation in AI quality and in candidate follow-up, not the effect of the chatbot itself. As of the May 2026 local elections; original data. ^f1
- Outcome: persuasion is "an observable conversation-level outcome rather than as an assumed private attitude change", scored from -3 to +4 (Outcome Variables, p. 7). The authors note that "the persuasion score is an interpretive outcome derived from the conversation text" (Analytical Strategy, pp. 9–10). Votes and attitudes were not measured. ^f2
- Selection: candidate intervention "was not randomly assigned". Service requests predicted it strongly: they "increase the log odds of candidate intervention by 4.39, corresponding to an odds ratio of approximately 80.5" (Model C, p. 14). ^f3
- Associations reported: one point of AI quality goes with "a 1.03-point increase in persuasion score", and candidate intervention with "a 0.69-point increase" (Model D, p. 15). The candidate coefficient loses significance when "No, thanks" responses are excluded (p. 15–16) and is "only marginally significant in the ordinal specification" (Robustness Check, p. 20). ^f4
- Refusals: of the Facebook-ad (Phase 2) responses, "more than 70% of user responses were 'No, thanks.'" The candidate then followed up personally, with only "qualitative indications that some users reconsidered their position" (Model A, p. 12). ^f5
- Validation: a "manual audit of a small random subset of conversations" found the AI-assisted coding "broadly reliable", with "occasional overcoding" of some variables. A larger manual or intercoder check is left to future work (Robustness Check, pp. 20–21). ^f6

## Views

- **Siregar and Bryden: a staged, hybrid model.** "The strongest conclusion is not that AI chatbots directly persuade voters on their own, but that high-quality AI engagement can strengthen campaign communication when embedded within a hybrid system that routes the right conversations to human candidates at the right moment" (Executive Summary, p. 4). They call the evidence "exploratory and associational" (p. 4). ^v1
- **The authors: refusal works as a reverse funnel.** A "No, thanks" can identify residents "who may require direct human contact rather than automated persuasion" (p. 4). The support is qualitative. ^v2
