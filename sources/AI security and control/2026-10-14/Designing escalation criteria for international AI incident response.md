---
type: source
kind: paper
title: "Designing escalation criteria for international AI incident response: criteria, triggers, and thresholds"
author: ["Gomez, Francesca", "Ball, Matthew", "Harre, Michael", "Preston, Lydia", "Schwab, Josephine", "Machado, Caio"]
issued: 2026-04-25
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.23183"
arxiv: "2604.23183"
csl-type: preprint
accessed: 2026-10-14
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI security and control"]
topics: ["AI incident reporting regimes and precedents","Rogue AI incident response planning"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Designing escalation criteria for international AI incident response

**Provenance.** Found through escalation-threshold searches. Read v2's main text, impact statement, acknowledgements and appendices; v1's framework section and selected incident/citation passages. Bibliography verified with the supplied Node bib helper. Its title and author order follow the abstract metadata/v1; the v2 HTML has a different title and order, recorded below. No fetch-source run; a later permitted lane should preserve both editions.

**Who is behind it.** Gomez, Ball, Harré, Preston and Schwab list Arcadia Impact AI Governance Taskforce; Machado lists The Future Society. Practitioner governance analysis, not a regulator-adopted protocol. No funding statement located. The arXiv listing reports acceptance to the ICML TAIGR workshop, not main-conference acceptance. The authors disclose LLM writing/editing assistance and claim substantive analysis was their own.

## Facts

- The framework contains "eight criteria" (v2 §3, Table 1): causation, scope, immediate escalation, incident clustering, harm category/severity, cross-border propagation, irreversibility and near misses. As of v2, May 19, 2026; original proposed design. ^f1
- Its immediate gate covers CBRN assistance, weight exfiltration and loss of developer control, "regardless of confirmed harm" (v2 Table 1). V1 §4.3 C3 specifies expert-level weapon assistance, dangerous-weight exfiltration without confirmed containment, or absence of confirmed intervention/correction/shutdown ability. Same edition dates; original proposed triggers, not enacted duties. ^f2
- The walkthrough uses "Ten incidents" (v2 §4.1) and structured variations. It supplies classifications rather than measured response performance; "No new data was collected" (v2 Impact statement). May 19, 2026; original description of method. ^f3

## Views

- Gomez and coauthors argue that harm-based thresholds can miss the interval when intervention is still possible; clustering and pre-harm triggers address different blind spots. They regard data access and agreed definitions as prerequisites for thresholds, and recommend tabletop validation (v2 §§5–7). No calibrated confidence or predictive-accuracy estimate. ^v1
- The authors recommend monitoring ongoing harms against tolerances, rather than treating their continued existence as an endless emergency (v2 §5.4). Their proposal requires comparable categories, continuous data and established baselines before setting the tolerance. ^v2

## Summary

This work asks when an AI incident should move from national handling into international coordination. It is a candidate design for the missing trigger logic in emergency-response proposals, rather than evidence that a particular evaluation agreement has adopted thresholds. The longer first edition gives detailed gate questions; the shorter second edition focuses on how apparently complete criteria can still miss relevant incidents.

The framework first checks AI causation and scope, then bypasses normal harm assessment for selected urgent conditions. This could detect an emergency before casualties are observable. Remaining gates examine shared-root-cause incidents together, assess severity, ask whether international coordination is needed for containment, distinguish levels of reversibility, and retain systemic near misses as alerts. V2 describes severity level 4 or higher combined with cross-border propagation as another escalation route; these ordinal levels are design labels, not empirically calibrated catastrophe probabilities.

The strongest contribution is the dependency argument. A threshold cannot work if the relevant actor lacks the data, if harm categories lack usable definitions, or if many small incidents only become severe after aggregation. That makes a simulated decision test at least as important as choosing a plausible-looking numerical cutoff.

**Library interpretation.** An IAPS council rehearsal could ask evaluators, developers and public authorities to classify the same time-stamped partial evidence independently. Disagreement would reveal missing data, ambiguous gates or different responsibilities. This would test whether a council can be convened and a stop decision reached while intervention remains possible. The paper itself does not demonstrate that outcome or assign operational stop credentials.

## Key numbers

- Eight criteria, with harm category and severity split into sub-gates (v2 Table 1; ^f1).
- Ten selected incidents and structured variants; no new empirical data (v2 §4.1, Impact statement; ^f3).
- Twenty-seven candidate dimensions considered (v2 Appendix B).
- Severity levels 4–5 enter the severe/catastrophic route (v2 §3); no measured sensitivity, specificity or latency attached.

## Methods and limits

- Literature-derived criteria and author-led walkthroughs, not blinded classification, a live exercise or a causal evaluation. The authors acknowledge assessor judgment and limited case coverage (v2 §7).
- Edition discrepancy: v2 §4.2 says the state-sponsored cyber case triggers immediate escalation; v1 Appendix E says it does not meet C3 and reaches escalation through severe harm. These are incompatible gate assignments for the named case; do not treat the case labels as a validated test set.
- Legal mapping needs correction before operational use. V2 §5.1 cites SB53 §1107(d)(1)–(4) for incident definitions; the chaptered text places Labor definitions at §1107(c) and developer-reporting definitions at Business and Professions §22757.11(d). The latter weight-exfiltration clause requires death or bodily injury, while the Labor definition also includes property loss. Directly checked in [chaptered statutory text reproduced by LegiScan](https://legiscan.com/CA/text/SB53/2025); see [[California SB 53 - Frontier frameworks and whistleblower protections#^f5]]. The official current consolidated-code route failed, so this is an enacted-text comparison.
- V1's approximately 30/60/90-day clustering windows (§4.3 C4) are proposed settings, not measured optima. The full first-edition literature review and all cited original incidents were not read; repeated incident totals are not adopted here as independent facts.
- No evidence that a developer, evaluator or government accepted these gates in an agreement. No authority to halt training/inference, notification clock, restart condition or cross-border enforcement mechanism is supplied.

## Other versions

- [V1, April 25, 2026](https://arxiv.org/html/2604.23183v1): title matches verified metadata; detailed criteria and appendices. Read selectively.
- [V2, May 19, 2026](https://arxiv.org/html/2604.23183v2): HTML title is *Stress-testing AI incident escalation: design patterns that drive systematic under-detection*. Main text and appendices read. Abstract landing metadata still carries the earlier title/abstract; preserve that mismatch rather than creating a second source note.
- ArXiv-issued DOI on the landing page: https://doi.org/10.48550/arXiv.2604.23183 .

## Library full text — 2026-10-14

Read the library full text. Complete ten-page v2 conversion under CC BY 4.0. The PDF/landing-title mismatch and v1/v2 analysis differences remain explicit.

## 2026-10-17 — codex-2 — gpt-6: explicit IHR notification analogy

**Provenance.** Re-read v2 §3 Key design choices and §5.1 through validated fetch-source HTML text; bib again returned the existing v1 title/author record. Existing edition discrepancy and topics retained.

### Facts

- V2 §3 describes its pre-harm gate as "drawing on the WHO IHR’s “always notify” list". Section 5.1 states "Our framework implements analogous logic at Criterion 3." Original proposed design, v2 May 19, 2026; analogy, not validated transfer. ^f-c2-20261017-ihr
- The proposed "pre-harm triggers" gate concerns CBRN assistance, weight exfiltration and loss of developer control before confirmed downstream harm (§3/§5.1). It specifies escalation logic, without establishing an enacted reciprocal state duty or tested international channel. Same edition; original proposal. ^f-c2-20261017-scope

### Views

- Authors argue automatic triggers avoid waiting for confirmed harm; other incidents receive composite assessment. Later validation is still needed; no performance estimate added. ^v-c2-20261017-analogy

## 2026-10-17 — codex-2 — gpt-6: severity ladder and edition-specific response triggers

**Provenance of addition.** Read v1 Criterion 5b and v2 §3, Table 1 and §§4.2–5 through validated original HTML copies. Serial bib lookup for arXiv 2604.23183 matched the existing title/author record and returned bib verified, retracted false. Existing topics, edition mismatch and previous legal-mapping caveats retained.

### Facts

- V1 Criterion 5b explicitly adopts a five-level MIT severity ladder, applied per harm category: 1 "Negligible", minimal/no discernible effect; 2 "Minor", limited/easily remedied; 3 "Substantial", significant and requiring intervention; 4 "Severe", serious and potentially lasting; 5 "Catastrophic", widespread and potentially irreversible, including deaths/infrastructure failure/societal disruption. Original framework description, 25 April 2026; it attributes the underlying ladder to CSET/MIT. The detailed original MIT numeric matrix was not recovered in this run. ^f-c2-severity-20261017-1
- V1 asks whether **any single harm category** reaches 4–5, then says "Escalate". For linked incidents, it uses aggregate cluster harm. Levels 1–3 continue to propagation/irreversibility/near-miss gates and therefore do not necessarily imply no response (Criterion 5b). Original proposed trigger, v1. ^f-c2-severity-20261017-2
- V2 §3 instead states severity "Level 4+" **with cross-border propagation** reaches escalation. Immediate C3 pre-harm triggers remain an independent route; lower-severity cross-border/systemic near-miss signals can reach alert, while scope/causation exclusions or no passing gate reach discard. Original proposed trigger, 19 May 2026. This differs materially from v1’s severity-alone gate and should not be presented as one unchanged algorithm. ^f-c2-severity-20261017-3

### Views

- Authors find that diffuse psychological/manipulation harms can score 3 in several categories without any category reaching 4, and the per-category design lacks cross-category aggregation (v2 §4.2, Severity scale gaps). This is their own author-led stress-test diagnosis, not measured sensitivity/specificity or a revision-rate dataset. ^v-c2-severity-20261017-1

### Methods and limits

Ten selected walkthroughs and constructed variations do not establish response accuracy, adoption, inter-rater reliability or how often initial ratings change. The incompatible v1/v2 gate descriptions and v2’s tensions between claimed aggregate escalation and per-category under-detection should remain visible before operational use.
