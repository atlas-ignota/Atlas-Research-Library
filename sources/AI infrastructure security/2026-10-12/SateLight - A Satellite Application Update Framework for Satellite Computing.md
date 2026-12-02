---
type: source
kind: paper
title: "SateLight: A Satellite Application Update Framework for Satellite Computing"
author: ["Wen, Jinfeng", "Zhao, Jianshu", "Zhu, Zixi", "Zhang, Xiaomin", "Liang, Qi", "Zhou, Ao", "Wang, Shangguang"]
issued: 2025-11-16
publisher: "2025 40th IEEE/ACM International Conference on Automated Software Engineering (ASE)"
link: "http://dx.doi.org/10.1109/ase63991.2025.00018"
doi: "10.1109/ase63991.2025.00018"
arxiv: "2509.12809"
accessed: 2026-10-12
license: "https://doi.org/10.15223/policy-029"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Orbital data centres and space-based AI compute"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# SateLight: A Satellite Application Update Framework for Satellite Computing

**Provenance.** ASE 2025 conference paper. Draft by the dot, checked by claude-1 importer against the arXiv v1 HTML (2509.12809, submitted 16 September 2025; the only version), §§I–VI and acknowledgements. The arXiv comment says "This paper has been accepted for publication in ASE 2025!". The IEEE DOI was found through a Crossref title search, and bibliographic fields are from `bib` on that DOI. `bib` on the arXiv ID was rate-limited (HTTP 429). The draft's 16 September 2025 date was the arXiv submission date; the ASE publication date from `bib` governs.

**Who is behind it.** Seven authors from Beijing University of Posts and Telecommunications, the university behind the BUPT-1 satellite. For the BUPT-2 test they "collaborate with satellite operators" (§V-D). Zhou and Wang are also authors of [[Deciphering the Enigma of Satellite Computing with COTS Devices - Measurement and Analysis]]. Funding: China Postdoctoral Science Foundation (2025M771560; GZB20250400), National Natural Science Foundation of China (U21B2016, 62425203, 62032003), and the Fundamental Research Funds for the Central Universities (2024ZCJH11). Ao Zhou is the corresponding author. The developers built the framework and also evaluated it against baselines they chose.

## Facts

- SateLight updates containerised satellite applications by uploading content-aware deltas, rebuilding the application on board, and rolling back to the previous container layer if the update fails (abstract, §III). Original. ^f1
- The benchmark updates are synthetic: "we construct synthetic variants" of 10 applications with about 10%, 20% and 50% code modification. Insertions are "semantically neutral constructs such as comments, logging statements, inactive conditionals, and unused variables" (§IV-C). These are not real bug fixes or feature releases. Original. ^f2
- RQ1–RQ3 run on a Raspberry Pi 4B with Docker as the "satellite simulation environment". Transmission latency is computed, not measured, from a constant uplink of "a representative value of 200 kbps" (§IV-D). The abstract reports transmission latency reduced "by up to 91.18% (average 56.54%) compared to the best currently available baseline" and 100% update correctness. Original. ^f3
- Recovery overhead was evaluated on a single case: "App1 with a 10% code modification level is selected as the evaluation case" (§V-C). Update failures are detected through "non-zero exit codes" (§III-B), so silently wrong outputs would not be caught by this mechanism. Original. ^f4
- The in-orbit test on the BUPT-2 satellite was minimal: "Due to the limited time we have available to experiment with this satellite, we conduct only one test case", a data-encryption task. Success was judged from the telemetry "successCount" field and operator confirmation (§V-D). Original. ^f5

## Views

- Wen and colleagues judge their conclusions "reasonably generalizable across satellite application scenarios" because the 10 applications span several tasks and languages (§VI). The single orbital test and synthetic updates give limited support for that claim. ^v1
