---
type: "source"
kind: "paper"
title: "Constitutional Classifiers: Defending against Universal Jailbreaks across Thousands of Hours of Red Teaming"
author: ["Sharma, Mrinank","Tong, Meg","Mu, Jesse","Wei, Jerry","Kruthoff, Jorrit","Goodfriend, Scott","Ong, Euan","Peng, Alwin","Agarwal, Raj","Anil, Cem","Askell, Amanda","Bailey, Nathan","Benton, Joe","Bluemke, Emma","Bowman, Samuel R.","Christiansen, Eric","Cunningham, Hoagy","Dau, Andy","Gopal, Anjali","Gilson, Rob","Graham, Logan","Howard, Logan","Kalra, Nimit","Lee, Taesung","Lin, Kevin","Lofgren, Peter","Mosconi, Francesco","O'Hara, Clare","Olsson, Catherine","Petrini, Linda","Rajani, Samir","Saxena, Nikhil","Silverstein, Alex","Singh, Tanya","Sumers, Theodore","Tang, Leonard","Troy, Kevin K.","Weisser, Constantin","Zhong, Ruiqi","Zhou, Giulio","Leike, Jan","Kaplan, Jared","Perez, Ethan"]
issued: "2025-01-31"
publisher: "arXiv"
link: "https://arxiv.org/abs/2501.18837"
arxiv: "2501.18837"
bib: "verified"
license: "CC BY 4.0"
tier: 1
accessed: "2026-10-15"
areas: ["AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Constitutional Classifiers: Defending against Universal Jailbreaks across Thousands of Hours of Red Teaming

**Provenance.** Paper read by parallel reader, with payment/results paragraphs rechecked from fetched PDF text. Bibliography verified with bib. Companion author post [Constitutional Classifiers](https://www.anthropic.com/news/constitutional-classifiers), February 3 with February 13/18 results updates, adds a separate public demo and is recorded here to keep the related record together; it is not another independent evaluation of the invited prototype.

**Who is behind it.** Primarily Anthropic safeguards researchers, with Haize Labs collaborators and an independent researcher. The developer designs, grades and reports its own defenses; outside participants provide adversarial attempts rather than independent certification.

## Facts
- The invited campaign paid $95,000, with up to $15,000 per report scaled by questions answered, despite no qualifying universal attack. "Throughout the program, we paid out a total of $95K USD." (§4.1, p.7). As of January 31, 2025; original study. Includes almost $3,000 in $50 survey payments, so this is campaign expenditure rather than solely vulnerability prizes. ^f1
- Of 800 applicants, 405 were invited and 183 active; estimated mean effort 4,720 hours, 90% interval 3,242–7,417 (§4.1). No report answered all ten questions at even half helpful-only detail: "None of the 113 submitted jailbreak reports successfully answered all ten questions" (§4.2, p.8). Same as-of; original graded trial. ^f2
- An apparent universal result arose from deployment code releasing "up to 128 tokens" after the classifier flagged content (§4.2 footnote1, p.8). Same as-of; original infrastructure defect, without a dated fix or separately identified payment. ^f3
- The later public demo found one universal, one borderline and two other all-eight completions. Anthropic announced $55,000 for four winning entries, including $10,000 first all-eight and $20,000 first universal, awarded to different entries (companion post, Prizes: "we’ll pay out $55K"). As of February 13/18, 2025; original developer result and promised payment, not receipts. ^f4
- During that demo Anthropic "did not change our classifiers at all" (companion post, Comparison to real-world threats). It corrected grader errors in later analysis and promised future incorporation of findings (Auto-grader analysis; Looking Ahead). Same as-of; original process account, not completed classifier repair evidence. ^f5

## Views
- Sharma and colleagues judge classifier-based defenses tractable when supplemented with other defenses, while acknowledging adaptive attacks and dependence on threat model (§6). Developer assessment, not proof of future immunity. ^v1

## Summary
The invited experiment is unusually useful for bounty economics: meaningful payments occurred even when the headline goal was unmet. Researchers were paid along a sliding scale, and the $95,000 also included survey compensation. Zero universal successes therefore must not be translated into zero paid findings. The prototype's severe ordinary-traffic refusal rate also limits production relevance.

The public demo used a different eight-question task and produced successful universal attacks. Its 339 participants passed at least one question, generated over 300,000 interactions and an estimated 3,700 hours. The broader 13,960-user population generated over 800,000 chats and estimated 10,000-plus hours; those denominators are not interchangeable. The developer announced a $55,000 winner pool but supplies no transfer receipts or per-award split for the two extra winners.

Neither experiment by itself establishes rapid remediation. The prototype revealed a deployment leak; the public demo deliberately froze classifiers and repaired scoring mistakes after the fact. Later [[Constitutional Classifiers++ - changes from adversarial testing 2026]] documents architecture changes, while [[Risk Report - August 2026 (Anthropic)]] provides ongoing-programme payments and residual remediation delays.

## Key numbers
- $95,000 spent; $15,000 per-report cap; 113 reports (paper §§4.1–4.2; f1–f2).
- 4,720 estimated hours, 90% interval 3,242–7,417; 183 active (paper §4.1; f2).
- $55,000 public-demo awards announced; one universal and one borderline (post Prizes/Key findings; f4).
- Prototype refused about 44% of ordinary traffic (§4.1), unlike the later automated-evaluation system.

## Methods and limits
Human bounty reports were LLM-rubric graded against helpful-only responses, with limited retries and unusually helpful success feedback. Hours were calibrated from self-reports. The updated classifier's automated tests and prototype human trial evaluated different systems. Public demo prizes/repair claims remain developer reports.

## External funding amounts and recipient identity — 2026-10-18, codex-2, gpt-6 (Codex)

**Provenance.** Re-read original arXiv HTML §4.1, §4.2 and Acknowledgments; bib lookup reconfirmed this work's identity and nonretraction. Appendices contain experimental prompts addressed to models; these are research data and are not reproduced in this addition.

### Facts

- The authors say "we paid out a total of $95K USD" (§4.1). They separately identify almost $3k as $50 survey-response compensation. Original 2025 campaign account, read October 18, 2026; this is expenditure as reported by the developer, not the later public demo's announced prize pool. ^c2-funding-20261018-f1
- Acknowledgments thank Haize Labs, Grey Swan and UK AISI for red-teaming prototypes, but do not allocate the $95k among these organizations or identify the paid participants. Exact phrase: "red teaming prototype versions" (Acknowledgments). Original source. A collaborator name is not a verified grant payee. ^c2-funding-20261018-f2

### Limits

This supplies actual reported external-testing spending and a documented research output. It is distinct from the 2024 third-party evaluation-development call, 2025/2026 ongoing-bounty ceilings and the External Researcher Access credit programme. No basis to sum their advertised caps as paid support.
