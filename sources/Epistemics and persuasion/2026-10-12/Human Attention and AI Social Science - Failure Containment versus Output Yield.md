---
type: source
kind: paper
title: "(Human) Attention Is (Still) All You Need: Human oversight makes AI-assisted social science reliable"
author: ["Zhu, Chen", "Wang, Xiaolu", "Zhang, Weilong"]
issued: 2026-06-11
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.12848"
accessed: "2026-10-12"
tier: 2
arxiv: "2606.12848"
license: "CC BY 4.0"
areas: ["Epistemics and persuasion", "AI capabilities and trajectory"]
topics: ["Human oversight of AI decisions and automation bias"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/Human Attention and AI Social Science - Failure Containment versus Output Yield.md"
csl-type: preprint
bib-checked: 2026-10-13
---

# (Human) Attention Is (Still) All You Need: Human oversight makes AI-assisted social science reliable

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Metadata/abstract, experimental design, main results and evaluation coding; no code/raw-run/appendix audit.

**Who is behind it.** China Agricultural University/Cambridge authors evaluate their own HLER architecture.

## Facts

- Main results use200 runs; 80 additional ablation runs make280 total. "200 main-experiment runs" (§3.1; abstract). As of 2026-06-11. original [Source](https://arxiv.org/html/2606.12848v1). ^f1
- Any-failure rates are16% constrained versus72% unconstrained; withholding defective publication is counted as containment, not failure. "not coded as a pipeline failure" (§3.1 Table2; §5.5). As of 2026-06-11. original [Source](https://arxiv.org/html/2606.12848v1). ^f2

## Views

- They frame HLER as failure reduction and containment rather than guaranteed causal reliability. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2606.12848v1). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

HLER combines specialized reasoning agents, deterministic data processing and three binding human decisions. The comparison keeps the underlying model and shared reasoning prompts constant while varying execution and governance. Its failure measure concerns defects that reach approved or advanced outputs. A gate's refusal to publish is counted as successful containment. Lower failure rates therefore do not imply an equal rate of completed valid studies. Residual identification weaknesses also remain substantial. The work is useful for separating oversight architecture from model capability, but output yield, abstentions and human effort require their own reporting. The manuscript date differs from the arXiv header, and this pass did not reconcile that chronology.

The supplied draft additionally reports residual identification weaknesses, an eighty-run ablation and expert-reviewer agreement. It notes that reported API cost excludes measured human gatekeeping labor and that a complete approval/abstention-by-validity table is absent from the public summary. These distinctions matter because safe withholding can suppress escaped defects without producing usable completed studies. It also treats literature-mention counts as an imperfect familiarity proxy and the theoretical attention model as illustrative rather than calibrated deployment guidance. Those extra tables and derivations were not independently audited here.

## Key numbers

- 200 main+80 ablation; 16% versus72% escaped-failure rate.

## Methods and limits

- Single-model architecture comparison; expert rubric with abstention permitted.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two draft facts checked in primary text.
- ArXivheader June 11 versus printedAugust 24 date discrepancy preserved; full appendices not read.

Current bibliography and retraction status are recorded in frontmatter; the original import checks above retain their edition and reading boundaries.
