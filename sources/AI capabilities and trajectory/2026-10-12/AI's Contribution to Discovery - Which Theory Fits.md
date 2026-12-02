---
type: source
kind: post
title: "AI’s Contribution to Discovery: Which Theory Fits?"
author: ["Cunningham, Tom"]
issued: 2026-07-23
publisher: "Tom Cunningham (personal site)"
link: "https://tecunningham.github.io/posts/2026-07-23-apple-picking-cyber-math-optimization.llm.html"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory", "Cyber and infrastructure resilience"]
topics: ["AI and R&D productivity"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AI’s Contribution to Discovery: Which Theory Fits?

**Provenance.** A long essay on Tom Cunningham's personal site, marked "Draft" and dated "July 23, 2026". The page may change. The URL is the site's ".llm.html" rendering; the plain ".html" address returns 404. The essay's evidence sits in a companion "source log" that it cites by anchor. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole essay: scope, the four theories, the evidence summary, the cyber, math and algorithms sections, the verdict, the formalization and "Other theories". The source log was not opened, so every domain figure below is the author's summary of sources not checked here.

**Who is behind it.**
- Author: Tom Cunningham, whose listed affiliation is METR. Cunningham is a co-author of the METR uplift work in the library ([[We are Changing our Developer Productivity Experiment Design]]) and is thanked in [[What if automating AI R&D triggers an intelligence explosion]] and in Davidson et al.
- Status: a personal draft, not an institutional METR publication.
- Funding: no funding statement.
- Stance: an economist testing theories against public evidence. The author's own "apple-picking" model is one of the four theories scored, so the author is grading their own idea, and says where the evidence goes against it.

## Facts

- **How the domains were chosen.** Cyber, maths and algorithms were picked because "they are the places where somebody keeps score" (Note at top). Public, dated, attributed records are not representative of all research. ^f1
- **The scorecard is judgement.** "The scores are judgments about the sources set out below, not measurements". The table "is a scorecard for one theory, not a comparison between theories. The three tests at the end of the formal section are the comparison, and none of them has been run" (Evidence summary). The formal section repeats the point: "three tests, none of them yet run" (Formalizing the theories, Dynamics). ^f2
- **Output volume against discovery curves (repeating arXiv statistics).** "arXiv submissions rose from 17,271 in the month ChatGPT was released to 32,040 in June 2026". Yet "Of the record and discovery series in the three domains, exactly one bends in the agent era: vulnerability discovery on fixed codebases" (Scope). As of mid-2026. ^f3
- **The one bend: cyber (repeating curl's records via the source log).** "curl ran at 13.7 disclosures a year over 2014–2023 and about 72 a year in 2026, with AI-credited finders going from none before 2025 to 42% of 2026". Within curl's 2026 disclosures, "AI-credited issues are 80% rated Low against 48% for other finders" (Cyber). ^f4
- **AI's records are small steps (repeating the source log's analyses).** On the AlphaEvolve maths problems, "the median AI record step is +0.98% against +2.52% for human computer search and +2.83% for human work by hand". On modded-nanogpt, "AI holds 4 of 86 records at about 1% each while the deep gains are human at 8% and 21%" (Evidence summary). ^f5
- **Humans overtake agents as budgets grow (repeating METR's RE-Bench).** "at 2 h the best agents score ~4× human experts; humans exceed the best agent by 8 h; at 32 h humans reach ~2× the top agent" (Algorithms). ^f6
- **A claim about the formal model.** Under task replacement, unlimited AI spend gives a ceiling the essay calls "proportional to \(L\)": "double the researchers and you double what infinite AI can achieve" (Formalizing the theories, "The ceiling test is sharper..."). The expression it displays raises the term containing L to the power γ, so strict proportionality to L needs γ = 1. This is the checker's reading, raised first by the dot. The ceiling still depends on headcount, so the proposed ceiling test is unaffected. ^f7

## Views

- **Cunningham: the two extreme theories are out.** "Human acceleration and human replacement are out. Task coverage plus a verification bottleneck explains the broad pattern across all three domains and does so with fewer moving parts than anything else" (Which theory fits?). Cunningham's reasons: agents produced results humans did not drive, which rules out pure acceleration. Non-additivity (duplicates, RE-Bench crossover) and unbent record curves rule out "N agents ≈ N humans". ^v1
- **Cunningham: apple-picking is half-measured.** "the fair summary is: the two extreme theories are dead, task coverage plus verification explains the pattern, and apple-picking’s distinctive additions are half-measured — shallowness and incidence yes, boundedness and the staircase no" (Which theory fits?). Cunningham treats a steep single-stock fishing-out model as "the leading rival", since it fits most of the same evidence (Alternative formalizations). ^v2
- **Cunningham: the key open question.** "Whether accelerating artifact production is progress that the curves fail to capture, or activity that produces no progress, is the single most valuable open question the log has surfaced and the one it can least answer" (Which theory fits?). ^v3
- **Cunningham: run differences, not snapshots.** Cunningham's first proposed experiment is "A repeated-run protocol on a fixed target population, reporting yield per run". Others are matched pre- and post-optimization tests and a per-generation series at fixed scaffold. The most decision-relevant curve, labs' internal algorithmic efficiency, "is the one nobody outside the labs can see" (Which theory fits?; Algorithms). ^v4

## Summary

The essay asks what AI is actually doing to discovery in the three fields where results are dated and attributed: cybersecurity, mathematics and algorithm/code efficiency. It sets four theories against each other:
- **Human acceleration:** AI multiplies human output.
- **Human replacement:** AI is a researcher limited only by compute cost, the "late-RSI" view of Davidson and Houlden and of Eth and Davidson.
- **Task replacement:** Benjamin Jones's task model. AI covers some tasks, and the remaining human tasks bottleneck progress.
- **Apple-picking:** the author's model. AI picks real but low fruit up to a reach height that rises with each model generation, with sharply diminishing and non-additive returns.

The central finding is a wedge. Output volume (papers, code pushes, packages) has bent sharply upward since ChatGPT's release, but almost no discovery curve with a pre-AI baseline has bent. The exception is vulnerability discovery on fixed codebases, where the extra finds are shallow. Where AI holds records, its steps are small (about 1%) and the deep steps are still human. RE-Bench shows humans overtaking agents as the time budget grows. In the essay's reading, both extreme theories are ruled out. Task coverage plus a verification bottleneck explains the broad pattern, and apple-picking adds measured shallowness and dependence on starting point.

The formal section places all four theories in a Jones research production function. It derives tests that could tell them apart, mainly whether the ceiling on AI's contribution scales with headcount and whether past AI spend depresses the return to AI spend more than the return to labour. None has been run.

The essay is a careful empirical counterweight to fast-takeoff narratives. Through mid-2026, AI raised research output far more than measured discovery rates, though the curve that matters most, labs' internal efficiency, is not public.

## Key numbers

- arXiv submissions: 17,271 in the month of ChatGPT's release to 32,040 in June 2026 (Scope).
- curl disclosures: 13.7 a year (2014–2023) to about 72 a year (2026); 42% AI-credited in 2026 (Cyber).
- Median AI record step +0.98%, against +2.52% (human computer search) and +2.83% (human by hand) on the AlphaEvolve problems (Evidence summary; Math).
- modded-nanogpt: AI holds 4 of 86 records at about 1% each (Evidence summary; Algorithms).
- Evidence scorecard: "Fourteen cells consistent, two inconsistent, eight unclear" (Evidence summary).

## Methods and limits

- A draft built on a curated evidence log that was not audited here. The author notes that "Thirty-five of its entries still carry an open verification caveat, mostly vendor self-reports" (Which theory fits?, limitations).
- Domains were chosen because they keep score. Public examples are selected for success, and failed-attempt denominators are usually missing; the author says so.
- Agreement with the evidence is scored for one theory, which does not identify a model among the alternatives; the discriminating experiments have not been run.
- Volume series have no authorship labels. Composition evidence such as code duplication is observational and partly vendor-published.
- The formalization has the minor γ issue noted in f7.
