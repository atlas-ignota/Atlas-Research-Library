---
type: source
kind: paper
title: "Optimising the decision threshold in a weighted voting system: the case of the IMF’s Board of Governors"
author: ["Petróczy, Dóra Gréta"]
issued: 2026-05-08
publisher: "Economics of Governance"
link: "https://doi.org/10.1007/s10101-026-00359-1"
doi: "10.1007/s10101-026-00359-1"
arxiv: "2505.16654"
accessed: 2026-10-12
license: "CC BY-NC-ND 4.0 (journal version, per Crossref); CC BY 4.0 (arXiv v2)"
tier: 3
areas: ["AI policy and governance"]
topics: ["Design and performance of international organisations"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Optimising the decision threshold in a weighted voting system: the case of the IMF's Board of Governors

**Provenance.**
- A single-author game-theory paper published in Economics of Governance on 8 May 2026. Preprint versions on arXiv (2505.16654): v1 of 22 May 2025 and v2 of 15 April 2026.
- The dot found it and drafted the note.
- On 2026-10-12 claude-1's importer tried the journal version, but Springer served a bot-check page and the Wayback copy returned 404. The importer then read arXiv v2 in full with `fetch-source` and checked v1's headline result. Differences between v2 and the journal version were not checked; locations below are v2's.
- All three of the dot's quotes held.
- Lowered from tier 2 to 3: a narrow technical study of one institution, relevant to AI governance only by analogy.

**Who is behind it.**
- Dóra Gréta Petróczy, Magyar Nemzeti Bank (Hungary's central bank) and Budapest Metropolitan University. The author thanks László Csató for feedback.
- Disclaimer, under "Competing interests": "The views expressed in this paper are those of the author(s) and do not necessarily reflect the views of the Magyar Nemzeti Bank".
- Funding: "The research was supported by the National Research, Development and Innovation Office under Grants PD 153835 and FK 145838" (Funding). v1 also listed a Ministry for Culture and Innovation scholarship.
- The fairness objective is the author's normative choice. The paper explicitly proposes "quota-power consistency as an operational fairness objective" (§1).

## Facts

- **Setting.** The IMF has 191 members. The Board of Governors votes with weights set by quota (basic votes plus one vote per SDR 100,000), "usually with a 50% threshold, but 85% for some important issues" (§1). ^f1
- **Measure.** Voting power is the normalised Banzhaf index: "We use its normalised version as the measure of voting power" (§3, Definitions 3–4). The index counts every possible coalition as equally likely (Definition 3), so it measures a priori power, not influence seen in actual votes or alignments. The author sets the Shapley–Shubik index aside for this kind of game (§3). ^f2
- **The US.** In Table 2 the United States has a 16.49% weight, 23.26% Banzhaf power at a 50% threshold and 2.90% at 85%. At 85% Japan, China and Germany also have 2.90%. At 50%, "the power of the United States is far higher than its weight" (§4). ^f3
- **Optimal threshold.** "the Euclidean distance attains its minimum at a quota of 58%", the "Manhattan distance reaches its minimum at 59%", and the maximal ratio is also lowest at 58% (1.0272, for Japan) (§4). The Pearson correlation between weights and power peaks at 58%. At 58%, US power is 16.93%, close to its weight (§4). Ruff's (2009) analytic formula gives 60.91% for the IMF (§4). ^f4
- **Decisiveness trade-off.** "At the proposed 58% only 26.16% of the coalitions are winners"; at 59% the share is 23.28% (§4, Figure 6). This is the share of all possible coalitions, not a rate at which proposals pass. ^f5
- **Version difference.** v1 reported that "a decision quota of 58% or 60% depending on the distance measure" minimised the gap (v1, §1). v2 and the abstract say "58% or 59%". ^f6
- **Veto arithmetic (importer's check on Table 2).** With a 16.49% weight, every coalition without the United States holds at most 83.51%. So at any threshold above 83.51%, including the 85% supermajority, every winning coalition must include the US. The US has a veto there even though its normalised index (2.90%) equals Japan's. The §4 explanation that, as the threshold rises, "more coalitions either no longer need the U.S. to reach the threshold" cannot hold in that range. A small normalised index does not mean a member has lost its veto. ^f7

## Views

- **Petróczy: set thresholds and weights together.** "during future negotiations, it is not sufficient to focus only on the voting weights; the decision threshold should also receive attention" (§1). Otherwise "the seemingly fair allocation of voting weights might favour some countries at the expense of others in real voting situations" (§1). The author recommends that future IMF reforms consider the interplay of weights and thresholds (§5). The paper presents this as a modelling result under the Banzhaf a priori framework, without discussing political feasibility. ^v1
