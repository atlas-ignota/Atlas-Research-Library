---
type: source
kind: paper
title: "Conversational Inoculation to Enhance Resistance to Misinformation"
author: ["Szabó, Dániel", "Yang, Chi-Lan", "Visuri, Aku", "Oppenlaender, Jonas", "Sekar, Bharathi", "Yatani, Koji", "Hosio, Simo"]
issued: 2026-04-13
publisher: "Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems"
link: "http://dx.doi.org/10.1145/3772318.3790954"
doi: "10.1145/3772318.3790954"
arxiv: "2601.22394"
accessed: 2026-10-12
license: "CC BY-NC-ND 4.0"
tier: 3
areas: ["Epistemics and persuasion"]
topics: ["AI dialogues against misinformation and conspiracy beliefs"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Conversational Inoculation to Enhance Resistance to Misinformation

**Provenance.** A CHI 2026 paper (Barcelona, 13–17 April 2026), also posted on arXiv (v1, 29 January 2026). bib was run on both: the arXiv record's DOI field reads "10.1145/3772318.379095", one digit short of the ACM DOI 10.1145/3772318.3790954 printed in the paper. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the arXiv PDF in full (which carries the CHI licence and reference format) and checked every quote. The ACM version, the code (github.com/Crowd-Computing-Oulu/mindfort) and the data were not opened.

**Who is behind it.** HCI researchers at the University of Oulu (Szabó, Visuri, Oppenlaender, Sekar, Hosio) and the University of Tokyo (Yang, Yatani). Funding: the Research Council of Finland (including its Strategic Research Council), JSPS Bilateral Collaboration and JST ASPIRE (Acknowledgments). No competing-interests statement appears. The authors built and evaluate their own system (MindFort, chatbot "Forty", GPT-4o).

## Facts

- Sample and design: 65 Prolific participants were recruited, "excluding four who failed an attention check, resulting in a final sample of 61 participants" (§4.1). Each did four lessons (three health topics and one on nature) under four conditions in Latin-square order: chatbot dialogue, reading a supportive essay, writing refutations, and no treatment (control) (§3.2.3, §3.5). ^f1
- Timing: "we implemented no delay between inoculation and the strong counterattitudinal attack, although the increased resistance is typically more pronounced after a delay" (§3.2.2). The outcome is self-rated certainty on a 15-point scale immediately after reading a persuasive misinformation essay. ^f2
- Direct comparisons: the chatbot condition beat control (p = .001), but comparisons of Chatbot with Reading (p = .07) and with Writing (p = .08) "showed no significant difference" (§4.2.1, Bonferroni-corrected Wilcoxon tests). A mixed model with participant and topic random effects found no treatment significantly different from control (§4.2.4, Table 1). ^f3
- Adjusted comparison: after subtracting each participant's control-condition change ("Inoculation Effectiveness", Eq. 2), "The Chatbot condition showed higher Inoculation Effectiveness compared to both the Reading condition (p = .004) and the Writing condition (p = .033)" (§4.2.2). Checker's note: the same control score is subtracted from both conditions, so the paired Chatbot–Reading difference should equal the unadjusted one in f3; the paper does not explain why the p-values differ (outliers were removed by ±1.5 × IQR before analysis, which may differ between the two analyses). ^f4
- Linguistic analysis: Table 2 reports lower "Analytic" scores than a reference corpus for participants, for the chatbot and for whole conversations, yet the Discussion says the LIWC analysis "confirmed that the experimental dialogues were significantly more analytical and cognitively demanding" (§4.4.2, Table 2; §5.3). ^f5

## Views

- **Szabó et al.: conversational inoculation is a valid alternative, not yet a superior one.** "This establishes Conversational Inoculation not necessarily as more effective, but certainly as a valid method alternative already now" (§5.1). In their conclusion they also say it "outperformed them both" when controlling for baseline susceptibility (§6). ^v1
- **The authors on their limits.** They name the missing delay between treatment and attack, the narrow topic set, the small sample, and a passive control: "we cannot strictly isolate the specific effects of the refutation content from the general engagement effects of interacting with a chatbot" (§5.5). They propose multi-bot designs that separate the attacker and helper roles. ^v2
