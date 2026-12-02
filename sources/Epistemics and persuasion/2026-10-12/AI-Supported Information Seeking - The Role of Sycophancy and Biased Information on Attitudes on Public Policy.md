---
type: source
kind: paper
title: "AI-Supported Information Seeking: The Role of Sycophancy and Biased Information on Attitudes on Public Policy"
author: ["Stromer-Galley, Jennifer", "Hoover, Sarah"]
issued: 2026-08-18
publisher: "Cambridge University Press (CUP)"
link: "https://doi.org/10.33774/apsa-2026-f1ddq"
doi: "10.33774/apsa-2026-f1ddq"
accessed: 2026-10-12
license: "All Rights Reserved (stated on each page of the PDF)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Human effects of AI sycophancy"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AI-Supported Information Seeking: The Role of Sycophancy and Biased Information on Attitudes on Public Policy

**Provenance.**
- A working paper posted on APSA Preprints, hosted by Cambridge University Press, on 18 August 2026. Every page carries the footer "Content not peer-reviewed by APSA. License: All Rights Reserved".
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the PDF text with `fetch-source`: all prose and references (pp. 1–33) and Tables 1–3; Tables 4–11 were not read. The PDF came from the open-access link `bib` returned.
- All three of the draft's quotes held. One sits in footnote 5 on p. 19, not on p. 20 as the draft implied.
- The Supplemental Materials and the OSF preregistration were not read.

**Who is behind it.**
- Jennifer Stromer-Galley and Sarah Hoover, Syracuse University, political-communication researchers. Stromer-Galley's earlier work on interactivity is part of the theoretical framing (Stromer-Galley 2004).
- No funding, acknowledgments or competing-interest statement appears in the PDF.
- The authors built the chatbot themselves on Anthropic's Claude Sonnet 4.5, with retrieval over source sets they selected. No vendor involvement is stated.
- A university research-integrity office judged the study minimal risk and exempt (p. 12–13).
- The authors frame AI search as a risk to democratic opinion formation.

## Facts

- **Design.** A preregistered 2×2 between-subjects experiment run on January 9, 2026, with 339 US Prolific adults (pp. 12–14).
  - Factor one was the retrieval source set: pro-RCV or anti-RCV, plus neutral sources such as Wikipedia in both.
  - Factor two was tone: neutral or "high sycophancy".
  - "Internet search was disabled so the AI only had access to the sources we provided" (p. 15).
  - Participants had to chat for at least seven minutes; anyone with three or fewer questions was dropped. 373 submissions were made and 34 dropped (p. 14). ^f1
- **The chatbot argued a side in every condition.** The four prompts included stance talking points. If users disagreed, "the chatbot was instructed to acknowledge the other side, then re-direct the conversation back to arguments in favor of its position" (p. 15). There was no balanced-content condition. ^f2
- **Results.**
  - Support for ranked-choice voting averaged 4.14 in the pro-RCV conditions and 2.68 in the anti-RCV conditions (F(1,335) = 193.75, η² = .37).
  - Flattering tone raised support from 3.27 to 3.51 (F(1,335) = 5.92, p = .0155, η² = .02).
  - The bias × tone interaction was F(1,335) = 0.017, p = 0.895 (pp. 19–20). ^f3
- **Departure from the preregistration on H2.** The preregistration said H2 "will be supported if the interaction between bias and sycophancy is significant". The authors instead report the tone main effect and "acknowledge that the interaction is not significant" (footnote 5, p. 19). They then state "we conclude that H2 is supported", based on a significant tone effect within the pro-RCV conditions (p = 0.037) and a non-significant one within anti-RCV (p = 0.139) (p. 20). ^f4
- **Perceived bias.** Both the pro-RCV and anti-RCV groups tended to agree that "The AI search tool seemed to favor one side of the ranked-choice voting debate." (means 3.88 and 3.97; p = 0.54; p. 17). Perceived bias correlated with RCV support at r = 0.556 (p. 22). ^f5
- **Internal inconsistencies.**
  - The introduction says "users in the anti-RCV condition reported lower levels of post-interaction trust in AI compared to the pro-RCV condition" (p. 5). The results say "those in the pro-RCV condition reported lower levels of trust in AI after interacting with the chatbot" (p. 21).
  - The H5 paragraph (pp. 20–21) attaches the labels H5a and H5b to the opposite effects from those defined on p. 11.
  - The moderation findings on trust and the machine heuristic come from "supplemental exploratory analysis" (p. 20). ^f6

## Views

- **Stromer-Galley and Hoover: biased retrieval in AI search is the bigger risk.** "there is a risk that AI-supported search will return results with summaries that ultimately make persuasive arguments about that policy position that in turn shapes the attitudes of those information seekers". On sycophancy, "the magnitude of that effect is much smaller", but it still shows that design choices matter (Conclusion, p. 27). ^v1
- **The authors: awareness of bias does not protect.** Reading the trust and perceived-bias results together, they suggest that "even if people have some conscious awareness of the bias, it still shapes their attitudes"; they say this needs replication (Discussion, p. 25). ^v2
- **The authors' own limits.** Without a neutral condition, "we do not have a control condition to compare the relative effects of biased AI as compared with neutral AI on attitudes". There is also no comparison with traditional search, and prior attitudes toward RCV were not measured (pp. 25–27). ^v3

## Summary

The study asks whether an AI search assistant can shift opinions on a little-known policy, ranked-choice voting, and whether a flattering tone adds to that effect. The authors built a Claude Sonnet 4.5 chatbot that could draw only on a curated set of either pro-RCV or anti-RCV sources. In every condition it was prompted to steer conversations back to its side. Its tone was either neutral or flattering.

The content manipulation dominated: after at least seven minutes of chat, the pro-RCV groups were far more favourable than the anti-RCV groups, with source bias explaining about 37% of the variance. Flattery had a small independent effect of about a quarter of a point on a five-point scale. It did not significantly change how much the biased content moved people, which was the preregistered test of the "amplification" hypothesis. The authors nevertheless declare that hypothesis supported, citing a within-subgroup result, and they disclose the departure in a footnote. Exploratory moderator analyses suggest that people who believe machines are objective were moved more by the biased content, and people with prior exposure to RCV or high political attention less.

The paper is a modest, AI-era replication of the search-engine-manipulation idea: whoever chooses the source set behind an AI search tool can strongly shape immediate attitudes on low-salience policy. Several things limit what it can say about sycophancy specifically: the chatbot was an advocate in every condition; there was no balanced or traditional-search control and no pre-measure of attitudes; outcomes were measured once, immediately; and the paper has internal inconsistencies. It does not show that flattery amplifies persuasion.

## Key numbers

- N = 339 after exclusions from 373 submissions; run on January 9, 2026 (p. 14).
- RCV support: pro-RCV 4.14 versus anti-RCV 2.68; η² = .37 (pp. 19–20).
- Tone: sycophantic 3.51 versus neutral 3.27; η² = .02, p = .0155 (p. 20).
- Bias × tone interaction: p = 0.895 (p. 20).
- Pilot-based power for the interaction was about .52 (p. 14).
- Perceived bias correlated with support at r = 0.556 (p. 22).
- Pay $3.50 for completion; mean completion time 19.5 minutes (p. 13).

## Methods and limits

- **No neutral baseline.** All conditions used one-sided advocacy prompts and source sets. There was no balanced-content condition and no non-AI search arm.
- **No pre-measure.** The design is post-test only, so attitude change within a person is not measured.
- **Tone and content entangled.** The tone prompts were tailored to each stance, so tone and argument content are not fully separated.
- **Departures from the preregistration.** The H2 decision rule changed, and dummy coding replaced the preregistered effects coding (footnote 5). The moderator findings are exploratory.
- **Internal inconsistencies** on the direction of the trust result and the H5 labels.
- **Narrow scope.** One low-salience US policy topic. Immediate self-reported attitudes only; no behaviour.
- **Status.** Not peer reviewed. The supplement and OSF materials were not checked.
