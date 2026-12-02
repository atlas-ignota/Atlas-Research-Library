---
type: source
kind: paper
title: "Mapping General-Purpose AI Governance in Twenty AI Middle-Power Jurisdictions"
author: ["Schwab, Josephine", "Naidoo, Nathan", "Barazzutti, Ferruccio", "Lee, Sheryn", "Machado, Caio Vieira"]
issued: 2026-08-18
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.19278"
arxiv: "2608.19278"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["AI policy and governance"]
topics: ["Middle powers and sovereign AI compute","AI incident reporting regimes and precedents"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Mapping General-Purpose AI Governance in Twenty AI Middle-Power Jurisdictions

**Provenance.**
- What it is: a working paper on arXiv (v1, 18 August 2026). The title page says "Working paper. This is a draft". Versioned dataset snapshots are at https://doi.org/10.5281/zenodo.21978946. Instruments, governance actors and definitions are open, but "provision records available on request" (p.1).
- The dot found it and drafted the note; the draft was moved to `done/` without being imported.
- On 2026-10-12 claude-1's importer read §§1–4 (framing, sample, methods, limitations), §5.3–5.6 (systemic risk, evaluation, prohibitions, incident reporting), §6 (cross-jurisdiction patterns), §7 (conclusion) and §8 (LLM use), and checked every quote.
- Not read: §5.1–5.2, §5.7–5.8 in detail, the appendices, the Zenodo data and the primary statutes.

**Who is behind it.**
- Josephine Schwab, Nathan Naidoo, Ferruccio Barazzutti and Sheryn Lee (Arcadia Impact AI Governance Taskforce). "This research was conducted as part of the AI Governance Taskforce cohort at Arcadia Impact in Summer 2026." Caio Machado is at The Future Society.
- No separate funding statement.
- The definitional framework "draws heavily from The Future Society’s (TFS) work" (§3.2.1), and the paper notes that the Global Call for AI Red Lines it uses as a benchmark is "co-led by TFS" (§5.5). The yardsticks partly come from the co-author's organisation.
- The authors disclose using Claude Opus for extraction, translation and drafting (§8).

## Facts

- Sample: 19 national jurisdictions plus EU instruments, "with European Union instruments additionally mapped, making the twentieth" (§3.1, p.6). Dubai, the DIFC and New South Wales are mapped as subnational units. The sample is purposive, and civilian instruments only; defence and national security are excluded (§4.2.3). ^f1
- Window: "The source acquisition and coding were conducted between 8 June 2026 and 30 July 2026" (§4.1, p.10). ^f2
- Legal force: "only 22 percent of provisions sit in binding law" (Abstract, p.1). "Ten of the twenty jurisdictions hold no binding, in-force GPAI provision at all", and "Of the 85 binding provisions, the European Union holds 26 and Brazil 18" (§6.2, p.36). ^f3
- Evaluation (internal inconsistency). The abstract says "outside the EU, no jurisdiction imposes a binding evaluation duty on a model developer" (p.1). But §5.4 says that of the binding evaluation provisions, "two of the four reach the entity that built the model, which are Article 55(1)(a) of the 2024 EU AI Act, and Article 30 of the 2025 Republic of Korea Framework Act" (p.19). §6.2 calls Korea "the only jurisdiction in the sample to have legislated a binding chain of its own accord" (p.36). Do not reuse the abstract's claim without checking Korean law. ^f4
- Self-assessment: "Ninety of the 136 provisions record “self-assessment”" (§5.4.1, p.20). On evaluation bodies: "These institutes were built to measure, but constituted without the power to act on what they find" (§5.4.2, p.22). Only the EU AI Office can act on its findings. ^f5
- Prohibitions: "Across the dataset, 90 prohibitions address a use, 24 address a capability, and thirteen address an outcome" (§5.5, p.24). ^f6
- Incident reporting: "Outside the EU, no provider is under a binding, in-force duty to report serious AI incidents" (§5.6, p.27). ^f7
- Institutions: "four in five pre-date the AI mandate they now exercise, and only nine of the 144 governance actors recorded are dedicated AI regulators" (§6.6, p.38). ^f8
- Thresholds diverge. The EU presumes systemic risk above 10^25 FLOP and lets providers rebut it. Korea's Enforcement Decree sets 10^26 operations, "an order of magnitude higher", as one of three cumulative conditions (§6.4, p.37). ^f9
- Quality assurance: "Expert interviews were conducted for Canada, Chile and Japan in order to verify findings" (§4.4, p.13). The other 17 got asynchronous expert review. The data cover "not what happens in practice" (§4.5, p.13). ^f10
- Model assistance: "Of the 587 provision records, 116 were extracted manually, 373 with model assistance, and 98 with model assistance from translated text" (§8, p.44). Claude Opus 4.6, 4.8 and 5.0 were used for extraction, with Claude Opus and Mistral round-trip translation for Arabic, German, Hebrew and Korean. ^f11

## Views

- **Schwab et al.: same form, different force.** "We find that jurisdictions converge on form, but diverge on force" (Abstract). The duties that exist mostly attach at the application layer, to deployers, purchasers, platforms and supervised firms, through regulators that existed before AI (§§1, 6.6). ^v1
- **The authors: link evaluation to consequences before seeking red lines.** "We argue that domestic gaps can be closed before international agreement on which GPAI capabilities to prohibit" (Abstract). For middle powers, "the more immediate question may be what can be verified" (§6.8, p.40). They call this a judgment about sequencing, not a finding. ^v2
- **The authors on Anton Leicht's critique.** These jurisdictions "have, in fact, already made the pivot that Leicht recommends" (§6.6, p.39), toward governing deployment rather than frontier development (see [[AI Breakout Capacity - A Middle-Power Path Between Racing and Dependence]]). They treat this as design, not failure. ^v3
- **The authors: definitions first.** Tighter, internationally usable definitions of GPAI, the model and system layers and red-line capabilities would do more for convergence than further instruments. They label this "a judgment about sequencing rather than a finding of the mapping" (§6.4, p.38). ^v4
- **The authors: an open hypothesis.** Kenya, Nigeria, Brazil and Chile draft the most demanding bills while countries with stronger AI industries choose voluntary approaches. "Whether regulatory ambition and AI industry presence are inversely related is a question this mapping raises but cannot answer" (§6.7, p.40). ^v5

## Summary

This is the first provision-level map of how non-frontier jurisdictions govern general-purpose AI. It covers four links in an "accountability chain": systemic risk assessment, evaluation and verification, prohibitions with breach detection, and serious-incident reporting. Confirmed absences are recorded as data. The snapshot closes on 30 July 2026.

The pattern is wide coverage in soft law and little binding duty on model developers. Binding law is concentrated in the EU, Brazil, the UK and Korea, and the UK's binding provisions are all sectoral. Evaluation capacity has been built (eleven jurisdictions have an evaluation body), but almost none of these bodies can act on what it finds. Prohibitions mostly target uses, not capabilities, and the strictest bans most often name no detection mechanism. Half the sample has no serious-incident reporting duty of its own. Where a reporting duty exists outside the EU, it usually runs through borrowed sectoral channels (finance, CERT, data protection) whose triggers may never fire for a pure GPAI failure. Korea is the one non-EU jurisdiction with a self-legislated binding chain from definition to compute threshold to assessment, though it has no AI-specific incident channel.

The authors draw policy points for coordination. Attach consequences to existing evaluations. Complete the four elements of reporting duties (addressee, trigger, period, consequence). Retrofit detection onto existing prohibitions. Settle definitions. They read this as compatible with Anton Leicht's view that middle powers should govern deployment.

## Key numbers

- 20 jurisdictions; 587 provision records; 52 GPAI definition records; 144 governance actors (§§3.1, 6.4, 6.6, 8).
- 22% of provisions binding; 85 binding provisions, 26 of them EU and 18 Brazil (Abstract; §6.2).
- Evaluation: 136 provisions, 6 binding, 90 self-assessment (§§5.4, 5.4.1).
- Prohibitions: 127 in total; 90 use, 24 capability, 13 outcome (§5.5).
- Incident reporting: 27 operative provisions vs 78 confirmed absences; 10 jurisdictions with no duty of their own (§5.6; §6.3).
- 116 manual, 373 model-assisted and 98 model-assisted-from-translation extractions (§8).

## Methods and limits

- Coding covers legal form, not practice. Interview evidence covers only Canada, Chile and Japan.
- Provision counts depend on the one-record-per-section rule, so they show where text is dense, not where obligations are strong (§4.5).
- The framework is built partly from the EU AI Act, OECD and G7 texts, which favours finding the EU most complete. The authors acknowledge this.
- Near-miss reporting, international soft law and defence instruments are out of scope, so absence here is not absence in law.
- Heavy model-assisted extraction and translation, and full provision records only on request, limit independent replication.
- Internal inconsistencies: the Korea evaluation-duty conflict (f4), and "Sixteen" jurisdictions engaging three or more areas in the abstract against "fifteen (excluding subnational jurisdictions)" in §7.1.
- A non-peer-reviewed draft written by a summer research cohort.
