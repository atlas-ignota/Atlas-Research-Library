---
type: "source"
kind: "report"
title: "The Singapore Consensus on Global AI Safety Research Priorities"
author: ["Bengio, Yoshua","Maharaj, Tegan","Ong, Luke","Russell, Stuart","Song, Dawn","Tegmark, Max","Xue, Lan","Zhang, Ya-Qin","Casper, Stephen","Lee, Wan Sie","Mindermann, Sören","Wilfred, Vanessa","Balachandran, Vidhisha","Barez, Fazl","Belinsky, Michael","Bello, Imane","Bourgon, Malo","Brakel, Mark","Campos, Siméon","Cass-Beggs, Duncan","Chen, Jiahao","Chowdhury, Rumman","Seah, Kuan Chua","Clune, Jeff","Dai, Juntao","Delaborde, Agnes","Dziri, Nouha","Eiras, Francisco","Engels, Joshua","Fan, Jinyu","Gleave, Adam","Goodman, Noah","Heide, Fynn","Heidecke, Johannes","Hendrycks, Dan","Hodes, Cyrus","Hsiang, Bryan Low Kian","Huang, Minlie","Jawhar, Sami","Jingyu, Wang","Kalai, Adam Tauman","Kamphuis, Meindert","Kankanhalli, Mohan","Kantamneni, Subhash","Kirk, Mathias Bonde","Kwa, Thomas","Ladish, Jeffrey","Lam, Kwok-Yan","Sie, Wan Lee","Lee, Taewhi","Li, Xiaojian","Liu, Jiajun","Lu, Chaochao","Mai, Yifan","Mallah, Richard","Michael, Julian","Moës, Nick","Möller, Simon","Nam, Kihyuk","Ng, Kwan Yee","Nitzberg, Mark","Nushi, Besmira","hÉigeartaigh, Seán O","Ortega, Alejandro","Peigné, Pierre","Petrie, James","Prud'Homme, Benjamin","Rabbany, Reihaneh","Sanchez-Pi, Nayat","Schwettmann, Sarah","Shlegeris, Buck","Siddiqui, Saad","Sinha, Aradhana","Soto, Martín","Tan, Cheston","Ting, Dong","Tjhi, William","Trager, Robert","Tse, Brian","H., Anthony Tung K.","Wilfred, Vanessa","Willes, John","Wong, Denise","Xu, Wei","Xu, Rongwu","Zeng, Yi","Zhang, HongJiang","Žikelić, Djordje"]
issued: "2025-06-25"
publisher: "arXiv"
link: "http://arxiv.org/abs/2506.20702"
arxiv: "2506.20702"
bib: "verified"
tier: 1
license: "CC BY 4.0 (arXiv edition; Adobe Stock cover/section images excluded)"
accessed: "2026-10-19"
areas: ["The field"]
topics: ["Technical AI safety research agendas and priorities"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The Singapore Consensus on Global AI Safety Research Priorities

**Provenance.** Read the genuine arXiv v2 report, including its cover, contributor roster, process/scope and substantive research sections; a parallel reader read all substantive sections and returned page-specific findings, checked here against original text for quoted claims. Cover dated May 8, 2025; arXiv first deposited June 25 and revised June 30. Frontmatter uses the verified arXiv deposit date, not the cover date. [Official 2025 landing page](https://www.scai.gov.sg/2025/scai2025-report/). The current aisafetypriorities.org homepage points to a later 2026 successor; it is not this edition. Bibliographic author strings are preserved from bib, including duplicate/name-order variants; the document distinguishes planning committee, writing coordinators and individual contributors.

**Who is behind it.** Eight-member expert planning committee including Bengio, Maharaj, Ong, Russell, Song, Tegmark, Xue and Zhang; writing coordinators include Tegmark, Mindermann, Casper, Wilfred and Lee (p.2). Participants span universities, developers, governments and civil society. It advocates research investment and international cooperation. Contributors act in their personal capacities, with developer interests and approach-specific commitments represented; institutional affiliation does not equal institutional endorsement.

## Facts
- The consultation reports "More than 100 participants" at the April 26, 2025 scientific exchange (Process, p.5). Original attendance/process count; not a census of workers by agenda. ^f1
- It separately reports "11 countries" represented (Process, p.5). Original geography of attendance, distinct from contributor-list length and institutional participation. ^f2
- The document began as a "consultation draft" prepared by the expert committee, circulated to participants and revised through written and in-person feedback (Process, p.5). Original method, April–May 2025; no representative sampling, vote tally or quantitative priority ranking is reported. ^f3
- The scope is technical general-purpose AI safety, "excluding AI policy research" (Scope, p.6). Original declared boundary, May 2025; multimodal systems and autonomous agents are included. ^f4
- It groups work into "three broad areas" (Structure, p.6): assessing risks; developing systems with intended properties; and monitoring/intervening after deployment. Original overlapping taxonomy, elaborated in §§1–3. ^f5

## Views
- Contributors argue that safety science does not yet cover all risks and that investment should accelerate alongside capability development (Introduction, p.4). This is an attributed recommendation without a spending estimate or numerical confidence. ^v1
- They identify evaluation, verification and shared risk-management standards as potentially mutually beneficial research even among commercial or geopolitical competitors (Goals, p.5). The rationale is shared exposure to incidents; this is not evidence that cooperation will occur. ^v2
- The report treats technical solutions as necessary but insufficient and preserves expert disagreement about loss-of-control probabilities (§1.7, p.14; Scope, p.6). Its broad consensus does not establish unanimity on risk magnitude or the relative promise of each approach. ^v3

## Summary
The assessment pillar connects audit and benchmark methods, downstream impact forecasting, secure evaluation access, system-level safety analysis, measurement validity, dangerous capabilities/propensities and potential loss of control (§1, pp.9–14). It includes field and uplift studies alongside prospective risk models rather than treating benchmark performance as the whole of risk assessment.

The development pillar follows specification/validation, design/implementation and verification (§2, pp.15–25). It includes preference and reward specification, training-data choices, robustness, honesty, model editing, reducing dangerous capabilities, approaches with stronger guarantees, interpretability and simplified experimental models of failure. The control pillar spans runtime monitoring, shutdown and override, oversight of potentially adversarial systems, ecosystem tracking and societal resilience (§3, pp.26–32). It includes provenance, agent authentication and logging as well as model-centered interventions.

This is a research-proposal synthesis constructed through an expert consultation. It supplies a vocabulary and many primary-paper leads, not a comprehensive organization-by-agenda roster. Attendance figures cannot be used to estimate how many researchers work on any branch. Neither page length nor inclusion indicates a ranked allocation recommendation. Its terminology is expressly conventional and overlaps other authors' non-equivalent classifications.

One scarcity claim—model-organism research being underrepresented (§2.3.4, p.25)—repeats a survey attributed to Delaney, rather than measuring participation itself. The likely original, [[Mapping Technical Safety Research at AI Companies]], was read separately in this run and counts selected company papers, with important omission biases. It should not become a claim that very few people worldwide pursue that work.

## Key numbers
Over 100 consultation participants, from 11 countries, in the April 26 exchange; three overlapping agenda pillars (f1–f5). No researcher FTEs, agenda-specific organization totals or funding allocations.

## Methods and limits
Expert consultation and synthesis, without quantitative rankings or a reported response denominator for individual agenda endorsement. All substantive pages have been read across this worker and its research helper; cited empirical studies were generally not independently re-evaluated. The PDF has 40 physical pages; printed research sections end on p.32 and references on p.38.
