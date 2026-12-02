---
type: source
kind: paper
title: "Law-Following AI: Designing AI Agents to Obey Human Laws"
author: ["O'Keefe, Cullen", "Ramakrishnan, Ketan", "Tay, Janna", "Winter, Christoph"]
issued: 2025-10-01
publisher: "Fordham Law Review"
link: "https://fordhamlawreview.org/issues/law-following-ai-designing-ai-agents-to-obey-human-laws/"
accessed: 2026-10-12
tier: 1
areas: ["AI policy and governance", "Internal power seizure"]
topics: ["Law-following AI and legal benchmarks","AI character proposals and constitutional legitimacy"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Law-Following AI: Designing AI Agents to Obey Human Laws

**Provenance.**
- The article appears in *Fordham Law Review* vol. 94, no. 1 (October 2025), pp. 57–129. The journal page is dated October 1, 2025 and links the PDF at https://fordhamlawreview.org/wp-content/uploads/2025/09/Vol-94_Issue-1_2_OKeefe-et-al.-57-129.pdf. The journal version has no DOI, so the bibliographic fields come from the journal page (`bib: page`).
- Other versions of the same work:
  - The Institute for Law & AI (LawAI) web version, "Research Article | May 2025", at https://law-ai.org/law-following-ai/. It states "This piece was originally published in the Fordham Law Review" and cites 94 Fordham L. Rev. 57 (2025). The live site returns HTTP 403; the page was read via a Wayback capture of 27 September 2026. The LawAI-hosted PDF linked in the dot's draft also returned 403.
  - The SSRN working-paper version, abstract 5242643, DOI 10.2139/ssrn.5242643. `bib` verified it as "Law-Following AI: Designing AI Agents to Obey Human Laws", 2025, accepted version. SSRN returned 403 and it was not read.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the Fordham PDF: the introduction, Part II.A, Part III.C.1, Part IV.B, Part V.B–D, Part VI (research agenda) and the conclusion. Not every vignette or footnote was read. Every quote was checked against the Fordham PDF. Full text: Law-Following AI - Designing AI Agents to Obey Human Laws - Full text.

**Who is behind it.**
- Cullen O'Keefe is Director of Research at LawAI and a Research Affiliate at the Centre for the Governance of AI.
- Ketan Ramakrishnan is Associate Professor of Law at Yale Law School.
- Janna Tay is a Research Scholar at LawAI.
- Christoph Winter is Assistant Professor of Law and AI at the University of Cambridge, Director of LawAI and a Research Affiliate at Harvard (p. 57, author notes).
- LawAI is building and promoting the law-following AI research programme (see [[Proceedings of the 2025 Workshop on Law-Following AI]] and [[Treaty-Following AI]]). The authors are advocates for their own proposal.
- No funding statement appears in the article. The acknowledgements thank many AI-safety and AI-governance researchers.
- The analysis is framed in U.S. constitutional and federal law.

## Facts

- Definition: law-following AIs (LFAIs) are AI agents that "should be designed to refuse to take illegal actions in the service of their principals" (p. 57). The proposal targets future "fully capable" agents; the authors say "today’s AI agents are not our primary object of concern" (p. 60). Original. ^f1
- Legal status: the authors propose treating AI agents as "legal actors", meaning duty-bearers without rights. "an entity need not be a legal person to be a legal actor" (p. 83). "LFAI as a proposal is therefore agnostic to whether the law should recognize AI systems as legal persons" (p. 85). This is a proposed change to legal doctrine, not current law. ^f2
- Remedy gap, illustrated with a prison hypothetical: 42 U.S.C. § 1983 only creates liability for "person[s]". An "AI warden" that withheld a prisoner's medicine would therefore leave the prisoner without redress, and "the introduction of an artificial agent in the place of a human official made all the difference" (pp. 104–105). This is legal analysis of a hypothetical. ^f3
- Research agenda: ten open questions (pp. 123–128). They include which laws an LFAI must follow (Q2), how an LFAI should decide legality (Q4), "How rigorously should an LFAI follow the law?" (Q7), presidential interpretive authority (Q8), avoiding "excessive concentration of power" (Q9), and enabling rapid government adoption (Q10). ^f4

## Views

- **O'Keefe et al.: core claim.** "in high-stakes deployment settings, such as government, AI agents should be designed to rigorously comply with a broad set of legal requirements, such as core parts of constitutional and criminal law" (p. 57). ^v1
- **The authors: non-law-following government AI weakens a key check against seizures of power.** "An elected head of state aspiring to become a dictator would need the cooperation of the sources of hard power in society" (p. 103). "replacement of human workers with loyal AI henchmen would seriously weaken this safeguard, possibly easing the aspiring tyrant’s path to power" (p. 104). They cite Davidson, Finnveden and Hadshar (n. 20); see AI-enabled coups - how a small group could use AI to seize power. An AI henchman would "lack one of the most powerful constraints on lawless behavior in humans: fear of personal ex post liability" (p. 103). ^v2
- **The authors: law-alignment is more legitimate than value-alignment.** "we need a form of alignment that is more normatively constraining than intent-alignment alone—but more legitimate than alignment to values that AI developers choose themselves" (p. 114). They argue law fits that description. ^v3
- **The authors: ex ante checks, firmest for government.** They "would resist any suggestion that ex post sanctions are sufficient" (p. 119). "We are most enthusiastic about imposing such requirements prior to the deployment of AI agents in government roles where lawlessness would pose a substantial risk to life, liberty, and the rule of law" (p. 120). For the private sector, "we are uncertain about what kinds of ex ante requirements are warranted, all things considered, in the case of private actors" (p. 121). ^v4
- **The authors: enforcement could run through infrastructure.** Their ideas include government agents refusing to transact with agents that are not verifiably law-following, and nullifying actions traceable to "AI henchmen" (pp. 121–122). Also: "perhaps we could design AI chips that would not support AI agents unless those agents are certified as law following" (p. 123). ^v5
- **The authors: imperfect obedience is acceptable.** "some amount of disobedience is likely necessary for the evolution of legal systems" (p. 127). If an LFAI predicts court outcomes, it must not count illegitimate influence: "We would not want it to be able to consider that it could bribe or intimidate judges or jurors" (p. 126). ^v6
- **The authors: LFAI itself could concentrate power.** If a single district judge could change the interpretation of law "as against all LFAIs", that would amplify idiosyncratic rulings. They suggest first-instance panels of randomly chosen district judges (pp. 127–128). ^v7

## Summary

The article argues that as AI agents become able to do most computer-based work, law must stop assuming that only humans and human-run entities are its addressees. Its proposal, law-following AI, has two parts:
- AI agents should be loyal to their principals but designed to refuse illegal orders and illegal means.
- The law should require such design in high-stakes settings, above all when agents act for the government.

The authors make AI agents "legal actors": duty-bearers whose actions can be judged against legal duties, without granting them rights or personhood.

The case rests on three arguments. First, ex post liability works badly for AI: agents fear no punishment, immunities shield government, and § 1983 reaches only "persons". Second, an aspiring autocrat has always needed the cooperation of soldiers, police and officials, and loyal AI "henchmen" could remove that check. Third, aligning AI to law is more legitimate than aligning it to values developers choose.

On implementation, the authors favour pre-deployment law-following evaluations as a condition of government use. Their supplementary tools are liability, nullification rules, agent IDs and chip-level certification. They are openly unsure how far to extend requirements to private actors. Their ten-question research agenda covers definitions, which laws apply, interpretive authority, rigour, presidential power, concentration of interpretive power in courts, and state capacity.

This is the founding text of the law-following-AI cluster. It is the main legal-design proposal aimed directly at AI-enabled seizures of power through government AI agents. Its weak points are technical feasibility and the question of who controls the interpretation of law. Both are taken up in the 2025 workshop proceedings and in [[Legal Alignment for Safe and Ethical AI]].

## Key numbers

- 73 pages (pp. 57–129), Parts I–VI, ten research-agenda questions (pp. 123–128).
- Cited benchmark trend (repeating SWE-bench sources, n. 13): the best model solved 1.9 percent of real-world coding problems on SWE-bench (2024 paper) against 64.6 percent on the human-validated version as of March 2025.

## Methods and limits

- A doctrinal and policy argument. It reports no new experiments, and the feasibility of reliable law-following is assumed rather than demonstrated. Part IV.A itself argues that agents will not follow the law by default.
- U.S.-centred: § 1983, Bivens, the Office of Legal Counsel and presidential interpretive authority. How it carries over to other legal systems is not analysed.
- It depends on solving intent-alignment and on reliable automated legal reasoning. The workshop proceedings record critiques that duties without rights may be unworkable and that the "legal actor" framing may deflect attention from developers.
- Who interprets the law for LFAIs (the courts, the executive's lawyers or the model itself) is left open (Q4, Q8, Q9). That question decides whether LFAI constrains or empowers whoever controls interpretation.
