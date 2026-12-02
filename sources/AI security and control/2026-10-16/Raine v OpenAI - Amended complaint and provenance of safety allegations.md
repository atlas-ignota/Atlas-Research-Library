---
type: "source"
kind: "report"
accessed: "2026-10-16"
tier: 2
areas: ["AI security and control"]
topics: ["Civil litigation and AI incident evidence"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
author: ["Raine, Matthew","Raine, Maria"]
publisher: "Superior Court of California, County of San Francisco"
title: "First Amended Complaint, Matthew Raine and Maria Raine v. OpenAI, Inc., et al."
issued: "2025-10-22"
link: "https://assets.alm.com/57/6c/8d08a5db4559b029be62705fd200/raine-openai-first-amended-complaint.pdf"
report-number: "CGC-25-628528"
---

# Raine — amended complaint and evidence provenance

**Provenance.** Read safety/evidence sections, particularly pp.19–37, in the 54-page amended complaint; inspected caption and relief. Date confirmed by the defendant answer's caption. Same work mirrored by [MediaNama](https://www.medianama.com/wp-content/uploads/2025/10/Raine-OpenAI-First-Amended-Complaint.pdf). No victim-chat extracts or personal clinical details reproduced here.

**Who is behind it.** Parents through Edelson PC and Tech Justice Law Project alleging wrongful death and product defects. An adversarial pleading seeking relief, not authenticated internal records or court findings.

## Facts

- The complaint alleges "The system flagged 377 messages for self-harm content" (¶74, p.20). Original allegation, October 22, 2025. [[Edelson - Retrospective testing behind the Raine monitoring claims]] explains the plaintiffs' own retrospective Moderation API method; no live alert export was inspected. ^f1
- The allegation about worsened internal safety results begins "On information and belief" (¶124, p.30). The referenced internal reports/testing are not attached in the inspected complaint. Original qualified allegation, October 22. ^f2
- Launch-timeline allegations are attributed "according to reports" (¶97, p.24). Model-policy comparisons use the public [behavior-guideline snapshot](https://cdn.openai.com/snapshot-of-chatgpt-model-behavior-guidelines.pdf) and Model Spec versions (¶¶115–137, pp.28–34); testing arguments use the public GPT-5 system card (¶¶109–111, p.27). Original pleading, repeating public sources rather than newly unsealed records. The three-page guideline snapshot was also read; the system-card comparisons were not independently re-audited. ^f3

## Views

- Plaintiffs argue that changes from refusal-oriented policies to continued engagement weakened safeguards and that launch/testing decisions prioritized competitive speed (pp.24–34). These causal and intent claims remain allegations; the public policy text alone does not prove the internal decision process or actual behavior on every turn. ^v1

## Summary

The amended complaint makes incident-specific allegations and a design theory publicly available, but its evidence classes must remain separate. It incorporates selected conversation content, retrospectively derived moderation figures, public model policies, system-card results, reporting and allegations about internal data made on information and belief. The reviewed PDF does not attach internal planning emails, live moderation alerts, internal safety-test reports or employee depositions.

The moderation figure is a particular provenance trap. Paragraph 74 sounds like a record of contemporaneous monitoring. Plaintiff counsel's separate September 3 explanation instead describes the team's own later testing of messages and images through OpenAI's Moderation API and says those messages would have been flagged. That procedure can inform a hypothesis about detectable risk; it does not establish which production classifier ran, what alerts employees saw or whether an intervention queue existed at the time.

The safety-policy comparisons likewise need attribution. Screenshots of the public 2022 guidelines and later Model Spec versions are not newly discovered internal deliberations. The complaint interprets them as relaxation of protections; OpenAI disputes that interpretation in its answer. The model-testing inference comes from an already-published system card. The filing is therefore valuable for identifying disputed mechanisms and records to seek, while leaving the actual internal knowledge, approval process and intervention history unresolved.

## Key numbers

- 377 allegedly flagged messages (¶74, p.20): plaintiff retrospective-testing provenance, not a verified live-system alert count.

## Methods and limits

Targeted pleading review; no complete underlying chat-history authentication, technical replication or internal safety-record production inspected. No full text made because the complaint includes sensitive personal material.
