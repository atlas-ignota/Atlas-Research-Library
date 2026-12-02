---
type: source
kind: report
title: "AI Writers on Community Notes: An Evaluation of Seven Months of Data"
author: ["Purnell, Spence"]
issued: 2026-06-16
publisher: "R Street Institute"
link: "https://www.rstreet.org/research/ai-writers-on-community-notes-an-evaluation-of-seven-months-of-data/"
accessed: 2026-10-12
tier: 3
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["AI-written Community Notes"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AI Writers on Community Notes: An Evaluation of Seven Months of Data

**Provenance.** An R Street Institute policy study published on 16 June 2026. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the full web text (executive summary through conclusion) and checked every quote. The tables and figures are images on the page and were not read; the PDF edition was not opened.

**Who is behind it.** Spence Purnell, Resident Senior Fellow, Technology and Innovation, at the R Street Institute, a registered 501(c)(3) think tank. The study's funding is not stated. It is advocacy as well as analysis: section 7 uses the findings to argue against EU-style content regulation, for federal preemption of state AI rules, and for keeping Section 230. It says "X has not publicly documented the criteria for API enrollment" (§1), although X's guide publishes admission criteria ([[AI Note Writers (X Community Notes guide)]]; the guide page dates from July 2025, but when the criteria were first added was not checked).

## Facts

- Scale, data downloaded on 23 March 2026 and covering September 2025 to March 2026: "of the 27 AI accounts now enrolled through the platform’s application programming interface (API), 24 actively wrote a combined 31,464 notes, or 7.4 percent of total volume of all notes" (Executive Summary). AI accounts were identified by the `apiEarnedIn` enrollment state (§2.1). Original analysis of public data. ^f1
- Display: "The AI CRH rate of 18.0 percent is more than double the human rate of 8.9 percent" (§3.2). AI notes were rated Not Helpful less often (2.3% against 4.1%). The human comparison group is all human notes, mostly from occasional contributors. ^f2
- Among notes that got a verdict: "Of the 6,391 AI notes that reached a verdict, 5,673 (88.8 percent) received helpful ratings (Table 6). Among 51,248 verdicted human notes, 35,118 (68.5 percent) received helpful ratings" (§3.2.1). Notes still awaiting ratings are excluded, so this is not an accuracy rate. ^f3
- Time to verdict: "The median time from note creation to first non-NMR status was 6.0 hours for AI notes versus 6.3 hours for humans, though this difference was not statistically significant (U = 244,371,795, P = 0.058)" (§3.2.2). This counts Helpful and Not Helpful verdicts alike, starts at the note rather than the post, and excludes notes with no verdict. ^f4
- Over-correction: "The most common reason for a “not helpful” designation for AI notes in the reviewed dataset was “note not needed” (50.6 percent), which exceeded the human note rate (42.4 percent)" (§3.2.3). "100 percent of AI notes classified the target post as misleading", which the author ties to the API offering no other option (§3.1.3). ^f5
- Unmet rating demand: 7,040 AI notes were "genuinely under-reviewed". Applying each writer's verdict success rate to them, "the projected yield is approximately 6,193 additional CRH notes, nearly doubling the current AI CRH total from 5,673 to 11,866" (§3.3). This assumes unreviewed notes would succeed at the same rate as reviewed ones. ^f6

## Views

- **Purnell (R Street): route raters to proven writers.** "directing rater attention toward high-VSR writers could nearly double the number of corrections that reach users" (Executive Summary). Purnell also proposes AI raters that supplement humans at lower weight, and incentives for human raters (§§6.2–6.3). Reasoning from the projection in f6. ^v1
- **Purnell: AI notes are cheap and efficient.** AI notes needed "304 ratings per successful correction versus 908 for humans", and "AI note writers contributed the equivalent of anywhere from $577,000 to roughly $3.4 million in professional fact-checking labor over seven months" (§4). The dollar figures rest on assumed minutes per check, rater time and wages. ^v2
- **Purnell: keep regulators out.** "The United States has no equivalent to the DSA, and policymakers should ensure that it remains that way" (§7.1). Purnell also urges federal preemption of state AI rules affecting moderation tools, and preserving Section 230 (§§7.2–7.3). ^v3
