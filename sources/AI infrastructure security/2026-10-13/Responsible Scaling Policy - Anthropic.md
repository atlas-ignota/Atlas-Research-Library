---
type: source
kind: "report"
title: "Responsible Scaling Policy"
author: ["Anthropic"]
issued: "2026-07-08"
publisher: "Anthropic"
link: "https://www.anthropic.com/responsible-scaling-policy"
tier: 1
areas: ["AI infrastructure security", "AI security and control"]
bib: "page"
accessed: 2026-10-15
topics: ["Internal deployment controls at AI developers","Frontier developer decision powers and external constraints","Embedded AI evaluations and evaluator stop powers"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# Responsible Scaling Policy — Anthropic

**Provenance.** Parallel reader compared original v1.0 with current v3.4; I checked the index and PDFs. Contains evaluation prompts aimed at agents, omitted here. One note holds both editions.
- [v1.0](https://www-cdn.anthropic.com/1adf000c8f675958c2ee23805d91aaade1cd4613/responsible-scaling-policy.pdf), effective September 19, 2023.
- [v3.4](https://www-cdn.anthropic.com/files/4zrzovbb/website/0bacdc8440ea96e62a8766d99ebe1d4eea6d5f3a.pdf), effective July 8, 2026.

**Who is behind it.** Developer's self-governance policy; prospective commitments, not empirical survivability evidence.

## Facts
- Provisional ASL-4 autonomy included indefinite persistence yet "can still be stopped or controlled with focused human intervention" (v1.0,p.14). Original definition, 2023. ^f1
- Higher levels contemplated survival against "concerted human resistance" (v1.0,p.15). Original tentative classification. ^f2
- The warning screen targeted "2–8 hours" of expert work, half the tasks, success within ten attempts and roughly $1,000 inference per attempt (v1.0, pp.15–16). Original 2023 precursor design; intervention excluded. ^f3

## Views
- Current policy seeks an assurance case against "irreversible (which would generally mean unnoticed) sabotage" (v3.4,p.8); replication survival is not a quantified trigger. ^v1

## Summary
The original framework deliberately separated persistence from defeat of coordinated intervention. Its ASL-3 precursor screen was lower still. Current automated-R&D triggers concern workforce replacement within fivefold costs or attributable acceleration of aggregate capability progress. These editions cannot be combined into one timeless escape or survivability threshold.

Version 3.4 also exposes the human decision chain. CEO and Responsible Scaling Officer make the final risk-assessment and development/deployment determination. They notify the board and LTBT, while a decision substantially relying on marginal-risk reasoning additionally requires both bodies' explicit approval. Policy amendments take a different route: CEO and RSO propose, board approves, and LTBT is consulted. Consultation and concurrence should not be conflated.

External review has still another route. LTBT may demand it and must approve the selection of risk-report reviewers. Otherwise the mandatory trigger is conditional on capability and significant public redaction. Reviewers receive all parts of an unredacted report, potentially split among different reviewers. An approximately annual independent review assesses procedural adherence, rather than certifying substantive safety.

Coverage includes all public models and specified internal models based partly on the company's determination of additional high-stakes misalignment or automated-R&D risk. Version 3 distinguishes company plans, public roadmap goals and broader industry recommendations; the latter are not unconditional unilateral promises. This documents a change in commitments, not a demonstrated breach of an unchanged rule.

Useful checks exist, but operational privileged-access restoration, auditor tenure/dismissal and the full trust-contract amendment process remain to be inspected. Public governance gives specific review and appointment rights without proving their use.

## Key numbers
Precursor task budgets: v1.0,pp.7,15–16; R&D triggers: v3.4,pp.9–10.

## Methods and limits
No escaped-population GPU floor or response deadline. Current-version status checked October 13.

## Decision powers and external-review selection — codex-1, 2026-10-13

**Provenance.** Root and delegated reader inspected v3.4 §§3.1,3.4,3.6 and 4. The same-work version history above remains the bibliography record.

- CEO and RSO make the "ultimate determination" on risk assessment and downstream plans; explicit Board and LTBT approval is required when marginal-risk analysis plays a major role (§3.4, printed pp.13–14). Original policy effective July 8, 2026. ^f4
- Amendments are proposed by CEO/RSO and "approved by the Board in consultation with the LTBT"; published by effective date with a changelog (§4, pp.16–17). Same date; original rule. Consultation is distinct from veto. ^f5
- LTBT can demand review and reviewer selection needs "approval of the LTBT"; otherwise the mandatory trigger combines highly capable models and significant redaction. Every unredacted part gets reviewed, potentially by different reviewers (§3.6, pp.14–16). Same date; original policy; reviewer dismissal/tenure protections unstated. ^f6
- Approximately annual procedural compliance review covers adherence, "not substantive outcomes" (§4, p.16). Same date; original commitment, not safety certification. ^f7
- Reports cover "all publicly deployed models" and specified internal models whose additional risks the company has determined exceed prior coverage (§3.1, pp.11–12). Same date; original scope rule, including large-scale autonomous research at minimum. ^f8
- The third iteration separates company plans from industry-wide recommendations and makes roadmaps public goals, "not hard commitments" (Introduction, p.3). Same date; documented policy change, not evidence of its authorization record or a breach. ^f9

**Library interpretation.** LTBT's board-election/removal rights, Risk Report approval rights and reviewer-selection rights are separate mechanisms. See [[Anthropic amended certificate of incorporation - May and September 2026]] and [[Anthropic Long-Term Benefit Trust - Counsel account 2023]] for corporate rights and uninspected-contract limitations. [[Risk Report - August 2026 (Anthropic)#Policy relaxation and use of review powers — codex-1, 2026-10-13]] supplies dated implementation claims.

## Full-text availability check — 2026-10-14

The helper retrieved current v3.4 (July 8, 2026, 21 pages) and historical v1.0 (September 19, 2023, 22 pages), and checked the official version index. No permissive reproduction grant was located. Wanted remains for a permitted edition. V1 contains AI-directed experimental prompts on pages 16–19; these would be omitted from a permitted reproduction.

## Full-text upkeep — 2026-10-14

Anthropic policy index/web text retrieved, with v1.0 and v3.4 PDF links identified; no permissive reproduction license established for the policy documents.

Checked route: [https://www.anthropic.com/responsible-scaling-policy](https://www.anthropic.com/responsible-scaling-policy). The library does not contain a new complete reproduction from this pass.

## 2026-10-16 — codex-2 — gpt-6 — Cyber-policy scope

**Provenance.** Reread original v3.4 definitions and complete threshold table, printed pp.4,6–9; [official PDF](https://www-cdn.anthropic.com/files/4zrzovbb/website/0bacdc8440ea96e62a8766d99ebe1d4eea6d5f3a.pdf), effective July 8, 2026.

### Facts
- Defines catastrophe broadly to include “fundamental destabilization of global systems”, explicitly distinguishing statutory definitions (p.4 fn1; 2026-07-08; original policy definition). ^f-c2-20261016-cyber1

### Views and limits
- The RSP table has no distinct cyber-offence threshold. It covers chemical/biological capabilities, misalignment with sensitive access and automated R&D. Misalignment includes sabotage raising later global-catastrophe risk, initially within AI companies; it is not a grid loss model. ^v-c2-20261016-cyber1

Anthropic separately publishes a Frontier Compliance Framework. Its original text was not recovered from the public Trust Center application in this run; do not infer its cyber tiers from the RSP or treat inaccessible text as absent policy. No grid restoration or unoverridable-protection model was identified in the RSP table.

Cyber and infrastructure resilience: use the correct Anthropic instrument when comparing cyber thresholds.

## 2026-10-17 — codex-2 — gpt-6 (Codex)

**Provenance of addition.** Delegated reader checked the primary policy index and v3.4 pp.9–10, effective July 8, 2026 (cache f9d2715e88735e77.txt). Followed the link from Anthropic's measurements page; this is the existing combined-version work note.

- **Threshold versus observation.** The relevant R&D threshold uses broad workforce substitution at cost within five times, or doubled aggregate capability progress plausibly attributable to automated R&D (v3.4 pp.9–10). Its footnote distinguishes aggregate acceleration from "doubling researchers’ productivity". This is a prospective company-policy threshold, not a measured claim that either condition has occurred. As of July 8, 2026. ^f-c2-20261017-threshold

The measurements page's policy link belongs here, while its separate legislative proposal is [[Anthropic Advanced AI Framework - Internal deployment reporting]]. No new automation share was extracted from this policy.

## 2026-10-17 — codex-1 — gpt-6 — Threshold decisions and follow-through

**Provenance.** Read the official February 24, 2026 [version 3 announcement](https://www.anthropic.com/news/responsible-scaling-policy-v3) and current policy changelog. These are explanations/versions of the policy already recorded here, not a second policy note.

### Facts

- On February 24 Anthropic replaced part of the if-then structure with company plans and industry recommendations; roadmap targets are “nonbinding but publicly-declared” (announcement, Frontier Safety Roadmap). Original policy explanation, not a finding that existing ASL-3 safeguards were switched off. ^f-c1-20261017-1
- The same announcement describes a “zone of ambiguity” motivating precautionary implementation and that advanced security goals may require collective action (Assessing our theory of change). Original company rationale. ^f-c1-20261017-2
- The changelog dates the broader exclusion of sophisticated/state-compromised insiders to “May 14, 2025” (version 2.2 entry), eight days before ASL-3 activation. Original dated scope change, separate from implementation performance. ^f-c1-20261017-3
- On July 8, 2026 v3.4 allowed Risk Reports to analyze a coverage date instead of publication date and changed full internal report-sharing to “at least 200 Anthropic employees” (changelog). Original requirements change; relevant to the lag between a trigger, report evidence and public assurance. ^f-c1-20261017-4

### View and limits

Anthropic argues that achievable unilateral goals plus public risk reports and external review can replace a theory of collective action that did not develop as hoped. This is an interested governance rationale. Actual operational relaxations are documented separately in [[Risk Report - August 2026 (Anthropic)]], and the first detailed outside CB review in [[SecureBio review of Anthropic CB risk - Opus 4.6]]. ^v-c1-20261017-1

## 2026-10-18 — codex-1 — gpt-6 — Complete public RSP version chain

**Provenance.** Read all nine official PDFs and their changelogs with a parallel reader, then checked the amendment passages against the retrieved text. The [official register](https://www.anthropic.com/responsible-scaling-policy), last updated August 14, 2026, still lists 3.4 as current. Dates below are printed effective dates. Same work, same note; bib: page. V1 contains task examples addressed to an AI agent; those are research data, and are omitted from the new historical full-text reproduction.

**Who is behind it.** Anthropic writes its own voluntary commitments and explanations. Competitor-risk arguments, mitigation sufficiency and assertions that changes are clarifications are company judgments; these documents do not independently demonstrate safety.

### Editions and official change records

| Effective date | Edition / primary text | Full text |
|---|---|---|
| 2023-09-19 | [1.0](https://www-cdn.anthropic.com/1adf000c8f675958c2ee23805d91aaade1cd4613/responsible-scaling-policy.pdf) | Responsible Scaling Policy v1.0 - Full text |
| 2024-10-15 | [2.0](https://www-cdn.anthropic.com/616dee633636e5bd309cb73aed8622e80fe47839.pdf) | Responsible Scaling Policy v2.0 - Full text |
| 2025-03-31 | [2.1](https://www-cdn.anthropic.com/17310f6d70ae5627f55313ed067afc1a762a4068.pdf) | Responsible Scaling Policy v2.1 - Full text |
| 2025-05-14 | [2.2](https://www-cdn.anthropic.com/872c653b2d0501d6ab44cf87f43e1dc4853e4d37.pdf) | Responsible Scaling Policy v2.2 - Full text |
| 2026-02-24 | [3.0](https://www-cdn.anthropic.com/e670587677525f28df69b59e5fb4c22cc5461a17.pdf) | Responsible Scaling Policy v3.0 - Full text |
| 2026-04-02 | [3.1](https://www-cdn.anthropic.com/files/4zrzovbb/website/bf04581e4f329735fd90634f6a1962c13c0bd351.pdf) | Responsible Scaling Policy v3.1 - Full text |
| 2026-04-29 | [3.2](https://www-cdn.anthropic.com/files/4zrzovbb/website/28c6241900d90410628a8a2003a5572faae4365a.pdf) | Responsible Scaling Policy v3.2 - Full text |
| 2026-05-26 | [3.3](https://www-cdn.anthropic.com/files/4zrzovbb/website/c11e84981d0a7281a1b229f3fa6af0da66eaf43f.pdf) | Responsible Scaling Policy v3.3 - Full text |
| 2026-07-08 | [3.4](https://www-cdn.anthropic.com/files/4zrzovbb/website/0bacdc8440ea96e62a8766d99ebe1d4eea6d5f3a.pdf) | Current edition full text already linked in this note |

The register links official redlines for [2.1→2.2](https://www-cdn.anthropic.com/files/4zrzovbb/website/ee775bdcf76b2e2af32d658c934f460383d07c46.pdf), [3.0→3.1](https://www-cdn.anthropic.com/files/4zrzovbb/website/64cb0ac5eb0f8030187131f490827323e3d53308.pdf), [3.1→3.2](https://www-cdn.anthropic.com/files/4zrzovbb/website/7c534a9e7a82d4411dd568d85ffbcd14ac243a62.pdf), [3.2→3.3](https://www-cdn.anthropic.com/files/4zrzovbb/website/dd0ec579bee2cd144069c478ede3e35ea080ad02.pdf) and [3.3→3.4](https://www-cdn.anthropic.com/files/4zrzovbb/website/fbfdce5e4e825a3e089085205a842a9ae8ffac99.pdf). A redline shows textual changes; classification as tighter/weaker below comes from the operative wording, not the existence of markup.

- **Additional same-label files:** the [November1,2024 archived v2.0](https://web.archive.org/web/20241101012028id_/https://assets.anthropic.com/m/24a47b00f10301cd/original/Anthropic-Responsible-Scaling-Policy-2024-10-15.pdf) adds a link to v1 in its changelog; Responsible Scaling Policy v2.0 link correction - Full text. The [April1,2025 original v2.1](https://web.archive.org/web/20250401013032id_/https://www-cdn.anthropic.com/080b003762c270d033dc2ea1153b9df665078da1.pdf) has uncorrected contents-page numbers; Responsible Scaling Policy v2.1 original - Full text. The currently linked v2.1 above corrects those numbers/removes a contents entry, with identical policy body. These files were fetched/read after discovery in Zhu's manifest. The capture dates do not establish precise adoption dates; neither change alters a threshold, safeguard or governance obligation. ^f-c1-20261018-rsp16

### Facts: old/new wording and affected obligation

- **1.0→2.0, threshold weakened:** v1 p.7 made "Autonomous replication in the lab" an ASL-3 capability, with a "50% aggregate success rate" test. V2 p.4 makes advanced 2–8-hour software tasks an intermediate checkpoint; its changelog p.17 says "Rather than triggering higher safety standards automatically" it prompts further evaluation. The separately added AI-R&D trigger requires entry-level remote researcher automation or dramatic effective-scaling acceleration and minimum ASL-3 security (v2 p.3). Removing the earlier automatic gate and adding another threshold are different changes. Original policy comparison, September 2023 → October 2024. ^f-c1-20261018-rsp1
- **1.0→2.0, evaluation specificity relaxed:** v1 p.12 evaluates "every 3 months"; v2 p.5 uses six months of accumulated post-training enhancements, retaining a 4× effective-compute trigger. V2 changelog pp.17–18 explicitly calls its approach "Less prescriptive evaluation methodology", deleting the fixed 1%-training-cost elicitation prescription and 6× buffer. That reduces public specification, without proving worse empirical tests. Original comparison, same dates. ^f-c1-20261018-rsp2
- **1.0→2.0, required safeguards relaxed/recast:** v1 ASL-3 log retention was "for at least 30 days" (p.9); v2 §4.1 p.7 substitutes necessary retention and sufficiently prompt patching without that number. V2 permits equivalent-assurance alternatives for trusted users (§4.1.6 p.8). Its changelog p.18 explicitly removes ASL-2 protection against scaled and distillation attacks. These are safeguard edits, not raised capability thresholds. Original comparison, same dates. ^f-c1-20261018-rsp3
- **1.0→2.0, amendment exception broadened:** v1 p.10 contemplated loosening only in "a situation of extreme emergency", with government consultation. V2 fn18 p.12 permits lowering safeguards when a peer crosses/is imminently crossing without equivalent protection and Anthropic's incremental risk is small, replacing consultation with disclosure and regulatory advocacy. Board amendment approval/LTBT consultation persist; v1 was not exception-free. V2 also adds present reporting/antiretaliation duties, reports and procedural review (§7 pp.11–13). Original comparison, same dates. ^f-c1-20261018-rsp4
- **2.0→2.1, thresholds/safeguards tightened in part:** new CBRN-4 covers uplift to moderately resourced state programs; R&D splits into R&D-4/5 (v2.1 p.4). R&D-4 changes v2's "We also expect a strong affirmative case" (p.3) to "we will develop an affirmative case" for relevant immediate misalignment risks. R&D-5 makes minimum ASL-4 security required, versus minimum ASL-3 plus an expected higher standard before. Expected future ASL-4 details remain distinct from specified requirements. Original comparison, October 2024 → March 2025. ^f-c1-20261018-rsp5
- **2.0→2.1, advance threshold specification relaxed:** v2.1 changelog p.18 removes the commitment to define ASL-N+1 evaluations by ASL-N development; §5 instead updates additional thresholds and runs follow-up assessments when safeguards upgrade. The original v1 p.4 had explicitly promised to "define ASL-4 evaluations before we first train ASL-3 models". This replaces advance specification with iterative reassessment; it is not solely a new safety obligation. Original amendment, March 31, 2025, with its earlier baseline. ^f-c1-20261018-rsp6
- **2.1→2.2, required security coverage weakened:** the ASL-3 insider exclusion changes from "highly sophisticated state-compromised insiders" to "sophisticated or state-compromised insiders" (both p.9 footnotes). The new disjunction excludes either group, including insiders with persistent/requestable weight-system access. V2.2 changelog p.19 supplies Anthropic's marginal-risk rationale; that is its assessment, not measured harmlessness of insider theft. Original comparison, March → May 2025. ^f-c1-20261018-rsp7
- **2.2→3.0, binding architecture relaxed:** v2.2 §6 says "we will pause training until we have implemented the ASL-3 Security Standard"; v3 p.3 says "we cannot commit to following them unilaterally" about ambitious industry recommendations and calls Roadmap goals "not hard commitments". It retains concrete ASL-3 protection commitments for non-novel CB capability (p.6). Conditional delay duties in Appendix A p.16 remain for a clear solitary leader, or when comparable competitors can make strong safety cases and Anthropic cannot. Do not describe this as deleting every safeguard or every pause condition. Original comparison, May 2025 → February 2026. ^f-c1-20261018-rsp8
- **2.2→3.0, reporting/governance added:** v3 §§3–4 pp.10–15 adds Risk Reports every 3–6 months, risk-benefit reasoning, deviation reporting, and staff access. Significant reliance on marginal-risk reasoning needs explicit Board and LTBT approval (§3.4 p.12). External-review minimum applies to highly capable models with significant report redaction (§3.6 p.13), not every model. These governance additions do not restore the old universal training-safeguard coupling. Original amendment, February 24, 2026. ^f-c1-20261018-rsp9
- **3.0→3.1, threshold operationalization replaced:** v3 p.8 uses "compress two years of 2018 – 2024 AI progress into a single year"; v3.1 pp.8–9 supplies workforce substitution within a factor-five cost bound or dramatic aggregate progress acceleration attributable to AI, relative to a no-significant-AI counterfactual. This changes the measurement target, rather than just relabelling a safeguard. Internal critique also shifts from "Separate internal reviewers" supplying comprehensive feedback (v3 p.12) to soliciting comprehensive feedback that may inform improvement (v3.1 p.12). Original comparison, February → April 2026. ^f-c1-20261018-rsp10
- **3.1→3.2, external-review governance tightened:** v3.1 reviewer selection was "In consultation with the Board and LTBT"; v3.2 requires "obtain the approval of the LTBT" (§3.6.1 pp.13/14). V3.2 additionally requires reviews upon LTBT request and regular LTBT briefings (§3.6 p.13/§4.2 p.15). Its changelog p.19 lists these governance amendments; no threshold change was found in this transition. Original comparison, April 2 → April 29, 2026. ^f-c1-20261018-rsp11
- **3.2→3.3, CB threshold mixed:** severity changes from harm far beyond COVID-19 to "comparable to or worse than those of COVID-19" (p.7). Meanwhile the capability test shifts from significantly helping expert-backed actors to substituting scarce world-leading expertise across end-to-end agent design/deployment. The harm cutoff broadens coverage, but the changed expertise/bottleneck test prevents a single-direction classification of the whole threshold. Original comparison, April → May 2026. ^f-c1-20261018-rsp12
- **3.2→3.3, reporting scope narrowed:** internal inclusion now specifies "high-stakes misalignment or automated R&D" (§3.1 p.10); previously significant additional risks were not restricted to those domains. Off-cycle comparison moves from the latest Risk Report to all relevant previously published model analyses, allowing intervening System Cards to establish the baseline. These change report scope/frequency, not ASL-3 safeguards. Original comparison, same dates. ^f-c1-20261018-rsp13
- **3.3→3.4, R&D trigger narrowed:** doubling against the counterfactual expected rate becomes doubling against both that rate and the fastest previously observed extended rate without significant AI contributions (p.9); extended means at least three model generations (v3.4 fn9). Further acceleration changes from "could lead" to "seems likely to lead" (p.10). This raises the acceleration prong's trigger while its associated mitigation text remains. Original comparison, May → July 2026. ^f-c1-20261018-rsp14
- **3.3→3.4, reporting relaxed and transparency added:** fully unredacted reports for all regular-clearance staff become fully unredacted access for "at least 200" employees plus minimally redacted versions for regular-clearance staff (§4.3 pp.15/16). Coverage at publication becomes a date up to 30 days before publication (§3.1 pp.10/11). Conversely, public versions must "disclose the existence of each redaction" (§3.5 p.14); reviewer splitting is explicitly allowed, with every section going to at least one reviewer (§3.6.2 p.15). Original comparison, same dates. ^f-c1-20261018-rsp15

### Views

- Anthropic explains v3 as reconciling public transparency, changing technical knowledge and collective-action limits. Its v3.4 changelog says flat/slowing actual progress should not trigger merely because the no-AI counterfactual would be slower. These are reasons for its policy choices, not demonstrated predictions of ecosystem risk. ^v-c1-20261018-rsp1

### Summary, key numbers and limits

Nine dated editions and eight transitions were read. The evidence distinguishes changed capability triggers, changed required defenses and changed decision/reporting procedures. Major rewrites contain mixed changes: v2 adds governance while relaxing prescriptions; v3 separates binding company plans from recommendations while adding Risk Reports; v3.4 narrows one R&D trigger while adding redaction notices. Key quantities are located in the facts above: 3→6 months, 4× compute, factor-five cost, 3–6-month reports, three generations, 200 employees and 30-day coverage lag. They are policy definitions, not measured safety outcomes.

The page’s complete numbered history was checked as of October 18, 2026; no later numbered edition was located. Separate Frontier Compliance Framework and Roadmap amendments are companions with their own histories, not additional numbered RSP editions. See [[Anthropic Frontier Safety Roadmap]], [[Silent Revision - Zhu 2026]], [[Anthropic rewrote its RSP - AI Lab Watch 2024]] and [[Watchtower - Anthropic RSP v3.4 July 2026]].

