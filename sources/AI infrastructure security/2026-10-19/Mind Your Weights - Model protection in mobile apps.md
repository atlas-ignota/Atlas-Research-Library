---
type: "source"
kind: "paper"
accessed: "2026-10-19"
tier: 1
areas: ["AI infrastructure security"]
topics: ["On-device model recovery, reuse and protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "Mind Your Weight(s): A Large-scale Study on Insufficient Machine Learning Model Protection in Mobile Apps"
author: ["Sun, Zhichuang", "Sun, Ruimin", "Lu, Long", "Mislove, Alan"]
issued: "2020-02-18"
publisher: "arXiv"
link: "http://arxiv.org/abs/2002.07687"
arxiv: "2002.07687"
---

# Mind Your Weight(s): A Large-scale Study on Insufficient Machine Learning Model Protection in Mobile Apps

**Provenance.** Primary empirical paper; read the USENIX Security 2021 edition, pp.1955–1972, obtained from USENIX. Found from the lane's named lead. Bibliography is the helper-verified 2020 arXiv record; the published edition and preprint are one work.

**Who is behind it.** Northeastern University researchers in mobile/system security and measurement. They built and assessed their own analysis tools. This is an app sample and laboratory extraction study, not a census of present-day phones or foundation models.

## Facts

- The sample comprised "46,753 Android apps" and "1,468 apps that use on-device ML" (§4.4, p.1959). As of the study published in 2021; original measurement across Google Play and two Chinese markets. ^f1
- "The rest of the apps (602 in total) simply include the models in plaintext" (§4.4, p.1960): 41% of the 1,468 detected ML apps. This is package/storage exposure, without needing a memory attack. As of the study; original result. ^f2
- The dynamic test selected 23 Google Play and 59 Chinese-market apps; §5.4 states "Among the 29 apps whose ML functionalities were triggered" and "18 of them (66%)" (p.1964). These counts and percentage conflict: 18/29 is approximately 62.1%, calculated here. Preserve the printed values rather than treating 66% as a result across all 866 encrypted-model apps. Only 16 of the 59 Chinese apps could be navigated to their ML function (§5.3). As of the study; original measurement with an internal arithmetic inconsistency. ^f3
- Captured models were checked by parsing and encrypted/decrypted buffer-size matching (§5.3). The reported "model size ranges from 160KB to 20MB" (§5.4, p.1965), covering face/liveness recognition, OCR, image processing and malware classification. This is extraction of small task models; the paper does not establish modern generative-model recovery. As of 2021 edition; original observations. ^f4
- Its multilayer-encryption example recovered "6 model buffers, whose sizes range from 200KB to 800KB" (§5.5, p.1966): an encrypted archive contained individually encrypted models that were also available decrypted in memory. As of the study; original case. ^f5

## Views

- Sun and colleagues argue that file encryption alone leaves models exposed during use. They recommend practical memory protection that also accommodates accelerator use; this is a design conclusion from their instrumentation experiments, not a tested universal impossibility result. ^v1

## Summary

The paper studies whether mobile apps protect locally deployed ML models, then tests whether encrypted models can be recovered during use. Static analysis identifies model/framework signatures and uses entropy as an encryption indicator. It finds 602 of 1,468 detected ML apps ship plaintext models. Dynamic analysis uses Frida instrumentation around model deallocation, loading and decryption, with alternative heap capture when needed. Captured buffers are parsed and matched to encrypted assets.

The dynamic result needs care. The headline 66% is attached in the body to 18 successful extractions among 29 apps with triggered ML functions, after selecting 82 apps for analysis. It is neither a success rate over every encrypted app nor arithmetically consistent with those counts. Access barriers and instrumentation limitations excluded many selected apps. Model sharing expands the authors' estimated affected population to 347 apps, but does not make those additional independent successful tests.

The work demonstrates recovery of valuable small recognition/classification models despite encryption, including nested encryption and protected feature formats. It separately discusses reusability; parsing a recovered model is the principal validation endpoint, rather than independently rerunning every recovered model on a fresh runtime.

## Methods and limits

Original app/SDK measurements; biased toward recognizable frameworks, static assets and functions the researchers could trigger. Entropy is a heuristic. Do not reuse the inconsistent 77% plaintext-model figure in §4.4: its stated 4,254/6,522 is approximately 65.2%, calculated here. This note uses the consistent app-level 602/1,468 result. No software or attack was run in this library session.

## Versions and access

- Published edition: https://www.usenix.org/conference/usenixsecurity21/presentation/sun-zhichuang
- Preprint: https://arxiv.org/abs/2002.07687
- Mind Your Weights - Model protection in mobile apps - Full text

## 2026-10-19 importer check - codex-1 - gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Mind Your Weights - On-device Model Protection in Mobile Apps.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: 30th USENIX Security Symposium, proceedings pp1955–1972, Aug11–13 2021. The prescribed bibliography lookup for 2002.07687 failed: HTTP 429 from export.arxiv.org.

**Who is behind it.** Northeastern University authors; NSF CNS-1748334 and Army Research Office W911NF-18-1-0093 support. Own tool evaluation.

### Facts

- The study reports 46,753 Android apps, 1,468 detected ML apps and 602 apps with unprotected models. Exact excerpt: "602 (41%) of them do not protect their" (Introduction, printed p1956). As of 2021 publication; collection dates not checked. Original author/operator result; not independently replicated here. ^c1imp-20261019-20-f1
- The app sampling includes TRENDING and NEW categories; it is not a census of every Android app. Exact excerpt: "apps labeled TRENDING and NEW" (§4.1, printed p1957). As of 2021 publication. Original author/operator result; not independently replicated here. ^c1imp-20261019-20-f2
- The paper reports extraction from 18 of 29 tested apps but labels this 66%; direct division gives approximately 62.1%. Exact excerpt: "18 of them (66%)" (§5.4 prose, printed p1964). As of 2021 publication. Original author/operator result; not independently replicated here. Alignment check: Counts in prose, not inferred from table.18/29≈62.1% calculated; original internal arithmetic discrepancy. ^c1imp-20261019-20-f3

### Reading limits

Read proceedings header, abstract/introduction, §4.1, §5.4, discussion and acknowledgments; no offensive procedures replicated; Table6 not visually checked.

The USENIX proceedings edition and arXiv:2002.07687 are versions of the same work. The proceedings prose prints 18/29 as 66%; division gives approximately 62.1%, an internal numerical inconsistency rather than a new extraction trial.
