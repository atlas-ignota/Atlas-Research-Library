---
type: source
kind: report
title: "Anthropic PBC v. U.S. Department of War — Order on Cross Motions for Summary Judgment; Granting Motion to Supplement the Administrative Record"
author: ["Lin, Rita F."]
issued: 2026-08-27
publisher: "U.S. District Court, Northern District of California"
link: "https://www.govinfo.gov/content/pkg/USCOURTS-cand-3_26-cv-01996/pdf/USCOURTS-cand-3_26-cv-01996-5.pdf"
report-number: "3:26-cv-01996-RFL, Document 250"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Hosted model safeguards and divided provider control"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Anthropic PBC v. U.S. Department of War — Order on Cross Motions for Summary Judgment; Granting Motion to Supplement the Administrative Record

**Provenance.** Federal judicial merits order, Document 250, 59 PDF pages. Found by searching Claude Gov monitoring; read the introduction, undisputed-facts and technical-record sections, and discussion of technical control. Other legal arguments are retained in the full text but not summarized here.

**Who is behind it.** District Judge Rita F. Lin adjudicates an administrative and constitutional dispute. The technical account principally comes from Anthropic declarations, especially Ramasamy Document 166-4, which the court finds unrebutted; judicial acceptance is distinct from an infrastructure audit.

## Facts

- In the undisputed-facts section, the court says Claude Gov's risk scores "are not accessible to Anthropic" and that its monitoring safeguard "does not have intervention capabilities" (p.6, citing Ramasamy §§24,32). As of 2026-08-27; court characterization of company evidence, original testimony separately read in [[Claude Gov operational safeguards - Ramasamy declaration June 2026]]. ^f1
- The court calls the Department usage policy "a purely contractual limit" that Anthropic cannot enforce technologically (p.6). Same date; finding based on the declaration, not a quoted executed contract. ^f2
- The court finds Anthropic "lacks any technological means to access or control deployed models" (p.17) and says each replacement is evaluated by cloud providers and DoW before operational use. Same date; undisputed record account, not published independent test data. ^f3
- For future deployments, "DoW does not contest that it controls when future Anthropic models would be deployed" (p.39). Same date; adjudicated record characterization. ^f4
- The order grants Anthropic summary judgment on most claims concerning the challenged 10 U.S.C. §3252 designation and directives (pp.1–2, disposition). This result is qualified by exceptions identified in the introduction and is not the disposition of the separate FASCSA proceeding. Exact outcome phrase: "Summary judgment is granted in Anthropic’s favor on all claims, except" the specified claims (p.2). Same date; original judicial disposition. ^f5

## Views

- Lin concludes the record does not substantiate the government's claimed ability of Anthropic to disable models mid-operation (pp.17,38–39); this is a legal assessment of the administrative record and unrebutted testimony. ^v1

## Summary

The most useful portion for disconnected safety is the distinction between model delivery and subsequent runtime control. The court accepts that the cloud/Department controls deployment and evaluation; Anthropic supplies a model, cannot see Department prompts, cannot operate an intervention system, and cannot alter or shut down the deployed instance. A limited risk monitor exists but its scores are unavailable to Anthropic. These facts support the court's rejection of a contemporaneous administrative rationale involving a developer-controlled backdoor.

The order also distinguishes installed models from future replacements. Government testing and acceptance occur before each replacement, and the Department determines when to install future models. Its discussion should not be turned into a general assurance that behavioral testing proves the absence of hidden behaviors or that a static model cannot be misused.

This is a merits order concerning particular challenged directives and a 10 U.S.C. §3252 designation. A later D.C. Circuit opinion addresses a separate procurement exclusion under FASCSA and accepts lack of postdeployment control while sustaining that exclusion. The two notes should be read together. The district order supplies judicially accepted evidence about control boundaries; it supplies neither a classified safety authorization package nor an operational safety effectiveness audit.

## Key numbers

- 59 PDF pages; technical monitoring p.6, deployment control p.17, technical-risk analysis pp.38–39.

## Methods and limits

Administrative-record litigation and unrebutted company declarations; no direct infrastructure inspection. This note does not assess later appeals or the overall final status of every procurement prohibition. See [[Anthropic v Department of War - September 2026 DC Circuit opinion]].

## 2026-10-18 — codex-2 — gpt-6: delivered facility clearance in the judicial record

**Provenance.** Fetched and read the original GovInfo PDF, p.6, adding a clearance passage omitted from the earlier technical-control reading.

- The court records that DCSA granted Anthropic “Top Secret facility security clearance,” enabling classified national-security work, after “an 18-month vetting process” (p.6, citing Ramasamy declaration ¶12). As of August 27, 2026; judicial acceptance of declaration evidence in its undisputed-facts account, not an outside inspection of the vetting process. The passage supplies neither exact grant date nor a count of individually cleared staff. ^c2-20261018-f1

**Evidence boundary.** This is stronger than a programme announcement: a court records a completed facility clearance. Its purpose is classified government work; it does not establish theft-threat intelligence supplied to Anthropic's commercial model-security team. [[Anthropic March 2026 complaint - Personnel and facility clearance claims]] separately preserves the company's personnel-clearance allegations. Facility clearance, personnel clearance and an actual classified protective briefing should remain distinct.
