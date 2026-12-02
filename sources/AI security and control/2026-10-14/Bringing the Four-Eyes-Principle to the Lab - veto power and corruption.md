---
type: source
kind: paper
title: "Bringing the Four-Eyes-Principle to the Lab"
author: ["Schikora, Jan Theodor"]
issued: 2011
publisher: "Universitätsbibliothek der Ludwig-Maximilians-Universität München (Munich Discussion Paper No. 2011-3)"
link: "https://epub.ub.uni-muenchen.de/id/eprint/12160"
doi: "10.5282/UBM/EPUB.12160"
report-number: "Munich Discussion Paper No. 2011-3"
accessed: 2026-10-14
tier: 2
areas: ["AI security and control"]
topics: ["Protected stop-work authority under production pressure"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Bringing the Four-Eyes-Principle to the Lab: veto power and corruption

**Provenance.** An economics working paper, Munich Discussion Paper 2011-3, dated 17 February 2011 on its title page. I read the full text in the [LMU repository PDF](https://epub.ub.uni-muenchen.de/12160/1/The4EP_Schikora.pdf) through `fetch-source` on 2026-10-14. The escalation reader sub-agent found it while looking for experiments on second reviewers. `bib` verified the DOI, but it spells the author "Schickora" (repository metadata); the paper's byline reads "Schikora", which I use. A journal version may exist; I did not search for one.

**Who is behind it.** A doctoral researcher (Munich Graduate School of Economics) thanking Martin Kocher, an experimental economist. Conventional lab economics with student subjects; no advocacy stake.

## Facts

- **Design.** "All 8 sessions ... Each session was conducted with 24 subjects (a total of 192 participants)". Ten periods of a three-stage corruption game. In the team treatments, two officials decide jointly. If they still disagree after a second choice and a one-minute chat, "the corruption-unfriendly choice is taken". The paper says "This rule reflects the veto-power of officials who do not want to support a corrupt transaction" (§2.2; §4). Original experiment, 2011. ^f1
- **Two officials with a veto produced more corruption than one.** Mean corrupt success was 0.25 in both single-official treatments (IDT1, IDT2), against 0.47 (TDT1) and 0.42 (TDT2) with two officials (§5.1, Table 1). ^f2
- **The veto was usually given up.** Where the two officials initially disagreed, the final decision went the corrupt way in "72.6%" of cases in TDT1 and "52.70%" in TDT2. Assuming independent decisions, the author "would expect 100% of transactions without initial consent to fail because of the veto power" (§5.3, Tables 3–4). Based on 160 and 240 transactions, from 16 and 12 groups. ^f3
- **Summary statement.** "in most cases initial disagreement between jointly deciding officials leads to a successful corrupt transaction despite the veto-power of non-corrupt officials" (§6). ^f4

## Views

- Schikora: introducing the four-eyes principle "increases corrupt behaviour, casting doubt on its usefulness as a general recommendation" (Abstract). He explains this by persuasive-argument theory: in chat, the profit-maximizing motive "crowds out altruistic arguments" (Abstract; §6). His confidence rests on significant Mann-Whitney comparisons across sessions. ^v1

## Summary

The experiment models the four-eyes principle as giving each of two officials a formal veto over a corrupt act. If either refuses after discussion, the safe choice is imposed. One might expect two officials to be safer than one, but they were less safe. Corrupt success nearly doubled, and when one official initially refused, the pair still ended up corrupt in most such cases. The refusing official changed their choice after seeing the partner's choice or, if the pair were still split, after a one-minute chat. The paper's content analysis of the chats is summarized as the profit motive crowding out altruistic arguments; I did not check the per-category message counts.

The relevance is structural. A protected right to refuse (a veto that wins by default) did not hold when the refuser faced a peer's contrary preference and a short persuasion window. That parallels an agent asking again or arguing after a human's "no". It is also a caution that adding a second reviewer can dilute rather than strengthen refusal. The incentives here are adversarial (bribes), unlike most agent-approval settings, and the persuader is a human peer, not an AI.

## Key numbers

- 192 participants; 8 sessions; 10 periods (§4).
- Corrupt success 0.25 / 0.25 (single official) vs 0.47 / 0.42 (pair with veto) (Table 1).
- Initially disagreeing pairs ending corrupt: 72.6% (TDT1), 52.7% (TDT2) (Tables 3–4).

## Methods and limits

- A student lab game with monetary bribes; no professional reviewers, AI agents or real consequences, though some sessions modelled the externality as a charity donation reduction.
- The veto holder could change their own vote. The test is whether people keep using a veto, not whether a veto can be overridden.
- Persuasion came from a peer who shared in the bribe. Transfer to an AI agent's re-requests, or to escalation to a superior, is inference.
- A 2011 working paper; I did not check for later peer-reviewed publication or replications.
