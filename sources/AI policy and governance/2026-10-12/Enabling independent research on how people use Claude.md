---
type: source
kind: post
title: "Enabling independent research on how people use Claude"
author: ["Handa, Kunal", "Zhang, Miranda", "Nicholas, Gabriel", "McCain, Miles", "Heller, Ryan", "Huang, Saffron", "Millar, Thomas", "Wang, Suzanne", "Carter, Shan", "Julapalli, Mo", "Kearney, Matt", "Pollack, Sarah", "Shen, Judy", "Jagielski, Matthew", "Zhang, Shaoyi", "Whitney, Heather", "Rathi, Ankur", "Keenan, Aisling", "Saunders, David", "Eaton, Jake", "Carr, Sylvie", "Clark, Jack", "Stern, Michael", "Ganguli, Deep", "Anthropic"]
issued: 2026-08-26
publisher: "Anthropic"
link: "https://www.anthropic.com/research/enabling-independent-research"
accessed: 2026-10-12
tier: 3
areas: ["AI policy and governance", "Epistemics and persuasion", "The field"]
topics: ["External access to frontier AI models and usage data"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Enabling independent research on how people use Claude

**Provenance.**
- A post by Anthropic's Societal Impacts team, dated 26 August 2026. It comes with a separate PDF appendix, "Appendix to 'Enabling independent research on how people use Claude'" (August 2026): https://www-cdn.anthropic.com/files/4zrzovbb/website/8a665c85eec3a63b4d86287b9255657016f50e29.pdf.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole post and the whole appendix and checked every quote.
- Not read: the aggregate data released on Hugging Face, the expression-of-interest form, the 2024 Clio paper, and the Oxford and METR writeups (the post says these were not yet public).
- The extracted appendix text has no page numbers, so locations below are given by section heading. The page numbers in the dot's draft could not be checked and were dropped.

**Who is behind it.**
- 24 Anthropic staff. Kunal Handa led the project and wrote the post; Deep Ganguli and Jack Clark gave guidance.
- **A lab describing its own data-access programme.** Anthropic ran every query, reviewed every output, held review rights over the write-ups and funded the runs ("We funded all Anthropic Insights runs", appendix). It has an interest in presenting the programme as real independent oversight and as safe for privacy.
- The privacy audit was done by a third party (the AI Security and Privacy Lab at Imperial College London), but its results are reported here by Anthropic, not by the auditors.
- Partners were the Stanford SALT Lab, the Oxford Human Information Processing (HIP) Lab and METR. They were chosen partly because they were "groups we had existing relationships with and trusted to iterate quickly with the rough edges of a pilot" (appendix). One METR participant, Joel Becker, is listed as "now at Anthropic".

## Facts

- Scope: each group analysed "roughly 250,000 Claude.ai or Claude Code conversations from April-May 2026" (post, "What the researchers learned"). That is about 250K Claude.ai conversations each for Stanford and Oxford and about 250K Claude Code conversations for METR. "No data from Team, Enterprise, or API customers was included in the pilot". Claude Code data came only from consumer users who had opted in to model-improvement use (appendix, "Additional details on our external research partnerships"). As of 2026; original. ^f1
- Access model: "researchers never accessed raw conversations, only aggregated outputs after the same legal and privacy review as our internal work" (post, "What our team learned"). Partners saw only Claude-written cluster descriptions and counts. ^f2
- Review rights: "our contractual review rights were limited to user privacy, information that could help people violate our usage policies, Anthropic’s confidential information, and research accuracy" (post).
  - The appendix says the accuracy review covered "how they described the study methodology, Anthropic Insights, and the output data", and "We requested some corrections, concerning descriptions of Anthropic Insights’ methodology".
  - It also says "the final judgment of what data to share rested with our Societal Impacts team" (appendix). ^f3
- Redactions: "Less than 5% of categories and conversations were affected in each study" (post).
  - By study (appendix): Stanford, 1.9% of clusters and 4.28% of conversations; Oxford, 3.33% and 3.85%; METR, 1.8% and 2.96%.
  - The Oxford figure "excludes a facet that we removed entirely from Oxford’s outputs, because we strongly suspected a misphrased prompt caused the Anthropic Insights to output misleading cluster descriptions" (appendix, footnote 1). The headline under-5% figure is therefore not a ceiling on all data withheld. ^f4
- Question validation: partners tested their questions on the public WildChat dataset. "But WildChat skews toward casual and creative use, unlike Claude traffic, so some questions that performed well on WildChat produced misleading categories once applied to actual Claude conversations" (post). ^f5
- Measurement limits stated in the appendix's guidance for interpreting clusters:
  - The clustering prompt says "clusters that clearly describe harmful behavior are slightly preferred".
  - Clusters "cannot be used to make strong claims about the prevalence of different harms".
  - "Facets that ask Claude to judge model behavior or user emotional state were not validated in the original paper" (footnote 2). ^f6
- Privacy audit: the Imperial red-teamers had "two weeks to try to reidentify users or otherwise violate the threat model".
  - "The red-teamers were unable to reidentify any users or find any violation of our threat model".
  - However, they "were able to link one cluster to the use of a popular open source project with a high degree of confidence".
  - Anthropic says that "In future studies we plan to raise these minimums substantially" (appendix, third-party privacy audit). ^f7
- Early partner results, as summarised by Anthropic (post):
  - SALT Lab: "over half of Claude conversations involved people delegating consequential tasks to AI". This repeats the SALT writeup; see [[Human-AI Collaboration at Scale - Task Criticality, Agency, and Friction across 250,000 Conversations]].
  - Oxford HIP Lab: "Claude being warm went together with people being more positive". Their writeup was not public.
  - METR's productivity results are described as preliminary. ^f8

## Views

- **Anthropic: a first, and a model for oversight.** "We believe this is the first time external researchers have run public independent studies on an AI company's own usage data" (post). It adds: "Real oversight needs external researchers asking their own questions of real-world usage data and publishing what they find independently" (post, "Looking forward"). This is a self-assessment by the data holder. ^v1
- **Anthropic: privacy and independence were both achieved, at a cost.** "Protecting our users’ privacy and the researchers’ independence were both paramount, and we achieved both" (post). Anthropic also says the pilot was "slow for an AI lab’s normal research speed and resource intensive to run", which makes scaling hard. On whether outside researchers can run independent studies without compromising user privacy, it says "so far the answer seems to be yes" (post). ^v2
