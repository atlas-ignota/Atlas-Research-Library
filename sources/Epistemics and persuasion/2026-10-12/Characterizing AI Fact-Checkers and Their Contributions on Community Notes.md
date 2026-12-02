---
type: source
kind: paper
title: "Characterizing AI Fact-Checkers and Their Contributions on Community Notes"
author: ["Gong, Yilin", "Wu, Siqi"]
issued: 2026-05-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.16566"
arxiv: "2605.16566"
accessed: 2026-10-12
license: "CC BY-NC-ND 4.0 (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI-written Community Notes"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Characterizing AI Fact-Checkers and Their Contributions on Community Notes

**Provenance.** An arXiv preprint (v1, 15 May 2026, the only version; 14 pages). The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF and checked every quote. Figures were read only through their captions and the text; no code or data were examined.

**Who is behind it.** Yilin Gong and Siqi Wu (Indiana University Bloomington). They describe all AI writers from public data and did not build one, so they are more independent than [[AI Fact-Checking in the Wild - A Field Evaluation of LLM-Written Community Notes on X]]. Wu co-authored "Community notes are vulnerable to rater bias and manipulation" (Truong et al., 2025, cited in the references). No funding or competing-interest statement appears. The authors disclose using generative AI for writing and programming.

## Facts

- Scope and headline: "between September 2, 2025 and May 9, 2026, 20 AI writers account for 14.2% of all submitted notes, with their daily share rising rapidly to 44.8% lately" (Abstract). Data were downloaded from the public Community Notes repository on 12 May 2026 (§3). Original analysis. ^f1
- Who counts as an AI writer: 31 accounts with enrollment state `apiEarnedIn` were found. Three that never wrote and "one writer who authored all the human–AI collaborative notes" were excluded. Eight further AI writers lacked top-writer status and were dropped: "Hereafter, AI writers refers exclusively to AI top writers" (§3). Human writers who draft with AI and submit by hand cannot be identified. ^f2
- "Experts" are not professional fact-checkers. "A writer qualifies as a top writer if their writing impact score is at least ten and at least 4% of their notes are currently classified as CRH" (§3). Human top writers are called experts, other humans laypeople. ^f3
- Speed of writing, not of display: "the median response time is 5.3 hours for AI writers, compared with 10.6 hours for human experts and 11.2 hours for laypeople", measured from post creation to note submission. From API eligibility, "the median API-to-note response time dropping to 0.14 hours, or roughly eight minutes" (§5). API eligibility timestamps exist only from 29 October 2025 (§3). ^f4
- Coverage: "a total of 447,563 distinct X posts receive at least one note. AI writers cover 75,135, or 16.8% of checked posts. Among these, 55,906 posts (74.4%) are not checked by any human writers" (§6). "By May 2026, AI writers contribute notes to 47.3% of fact-checked posts" (§6). The denominator is posts that received any note, not all misleading posts. ^f5
- Helpfulness by writer: "The mean CRH rate is 12.1% for AI writers, compared with 18.1% for human experts and 7.1% for laypeople" (§7.1; writers with at least five notes). In aggregate, "In May 2026, AI writers contribute 41.2% of submitted notes and 52.2% of CRH notes, while receiving only 23.1% of ratings" (§7.1). ^f6
- Order matters: on posts with both an AI and an expert note, AI and expert notes do about equally (win rates around 13.6%) when the AI note comes first. But "when expert notes are submitted earlier, they are significantly more likely than later AI notes to reach CRH status, with win rates of 18.6% for experts and 7.2% for AI" (§7.2). Earlier notes get more ratings whichever author wrote them. ^f7
- Little quality difference among AI writers: "Only one AI writer (zesty walnut grackle, plotted as a star) reaches a CRH rate of 23.5%, while the rest have CRH rates concentrated between 8% and 15%" (§8). Five writers dominate volume and speed. ^f8
- Disclosure label: "On the rating interface, AI notes appear with a disclosure stating that they were produced by an experimental AI writer and may contain errors" (§7). ^f9
- The authors' own limit: "our measures of veracity rely on platform-native outcomes, especially ratings and CRH status. These outcomes determine whether notes become visible to general users, but they are not direct measures of factual accuracy" (§9, Limitations). ^f10

## Views

- **Gong and Wu: AI beats the average contributor but not the best.** "In other words, AI exceeds average human fact-checkers but still lags behind experts" (§1). Moderate confidence: based on matched within-post comparisons stratified by submission order, which the authors call observational. ^v1
- **Gong and Wu: govern AI access rather than opening it.** "These results also caution against opening the AI Note Writer API broadly without proper governance mechanisms", and "A more sustainable approach is to treat AI writer access as a governed ecosystem rather than an open submission channel" (§9). They suggest minimum performance thresholds, monitoring of helpful-rate and duplication, and rewards for covering neglected posts. ^v2
- **Gong and Wu: protect human participation.** "platforms should develop incentive mechanisms that prevent AI from crowding out human participation, as AI does not yet consistently outperform human experts" (§1). They note that layperson output fell as AI output rose, but say they cannot tell whether AI caused this (§9). ^v3

## Summary

This is the ecosystem-level companion to Li and Bakker's single-writer study. Using every public Community Notes record from the first AI note in September 2025 to May 2026, Gong and Wu describe the 20 high-performing AI writers on four dimensions: volume, speed, coverage and "veracity" (in practice, platform helpfulness).

AI writers grew from nothing to over two-fifths of new notes by May 2026. They respond within minutes of a post becoming available to them, cover many posts no human annotates (three-quarters of the posts they note have no human note), and reach Helpful at a higher rate than ordinary contributors but a lower rate than the platform's top human writers. When an expert's note comes first, the expert wins clearly. The AI notes produce a larger share of Helpful notes than of ratings, so they appear to use rater attention efficiently. Apart from one writer, AI writers have similar helpfulness, which the authors attribute to similar pipelines.

For the library's question on deployed AI notes, this paper answers coverage best: AI writers widen the set of posts that get any note. On time to display it measures only time to submission. On accuracy it measures nothing directly and says so.

## Key numbers

- 20 AI top writers; 14.2% of notes over the whole period; 44.8% daily share by May 2026 (Abstract; §4).
- Median time from post to note: 5.3 h (AI), 10.6 h (experts), 11.2 h (laypeople); from API eligibility to AI note: 0.14 h (§5).
- 447,563 posts with any note; AI on 75,135 (16.8%), of which 74.4% had no human note (§6); 47.3% of noted posts by May 2026 (§6).
- Mean writer Helpful rate: 12.1% (AI), 18.1% (experts), 7.1% (laypeople) (§7.1).
- May 2026: AI wrote 41.2% of notes, got 23.1% of ratings, and produced 52.2% of Helpful notes (§7.1).
- Expert-first pairs: experts win 18.6%, AI 7.2% (§7.2).

## Methods and limits

- Selecting AI writers by top-writer status, which depends on the Helpful outcome, flatters AI performance; the eight excluded AI writers are not described.
- "Expert" and "layperson" are defined by platform success, not training.
- Inconsistent figures between the introduction and the results: the introduction gives a human median response time of 11.9 hours and inter-note gaps of "seven minutes for AI writers, compared with 98 hours for human experts and 69 days for laypeople", while §5 gives 10.6 and 11.2 hours and median gaps of "28.2 hours and 368.2 hours". The May 2026 AI share is 44.8% in the abstract and Figure 1 but 41.2% in §7.1. These may be different measures (daily against monthly, whole period against latest); the paper does not say. Prefer the §5 and §7 figures and cite the measure.
- Within-post comparisons control for the post and submission order but not for unobserved note quality or rater selection.
- No measure of accuracy, of effects on engagement, or of time to public display.
