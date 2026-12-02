---
type: "source"
kind: "paper"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["On-device model recovery, reuse and protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "DEMISTIFY: Identifying On-device Machine Learning Models Stealing and Reuse Vulnerabilities in Mobile Apps"
author: ["Ren, Pengcheng", "Zuo, Chaoshun", "Liu, Xiaofeng", "Diao, Wenrui", "Zhao, Qingchuan", "Guo, Shanqing"]
issued: "2024-02-06"
publisher: "Proceedings of the IEEE/ACM 46th International Conference on Software Engineering"
link: "http://dx.doi.org/10.1145/3597503.3623325"
doi: "10.1145/3597503.3623325"
---

# DEMISTIFY: Identifying On-device Machine Learning Models Stealing and Reuse Vulnerabilities in Mobile Apps

**Provenance.** ICSE 2024 paper read from coauthor Wenrui Diao's hosted PDF. Found by following later work citing Sun et al. Bibliography verified with the DOI helper. Author copy: https://diaowenrui.github.io/paper/icse24-ren.pdf

**Who is behind it.** Researchers at Shandong University, Ohio State University and City University of Hong Kong, specializing in mobile/program analysis. Authors evaluate their own DeMistify tool; independent replication was not read.

## Facts

- The pool was "427,471 top free Android apps" collected by install counts "as of September 2021" (§5.2). After identifying 2,207 candidate ML apps, installation/manual screening retained 1,511. As of that corpus date; original study. ^f1
- The endpoint is reuse through the original process: DeMistify "injects the script using Frida" (§4.3). It installs/restarts the target app, invokes sliced boundary functions and collects inference results. This does not establish exporting every model into a standalone runtime. As of 2024 paper; original method. ^f2
- The authors report "1250 out of 1,511 apps" and "82.73%" (§5.3.2), after manual comparison of original and reused results. Any partial output difference was counted as failure. These are successful app-service reuse cases, not a present-day Android-wide extraction fraction. As of 2024 paper on the 2021 corpus; original result. ^f3
- Generation of a reuse script took "63.27 seconds and 1.26G memory on average" (§5.2). Analysis used a Xeon server, with a Pixel 2/Android 11 for execution tests (§5.1); model parameter/file-size distributions are not established in this note. The capabilities include image, audio, video and text services. As of the study; original measurements. ^f4

## Views

- Ren and colleagues argue that native/custom model formats and identifier obfuscation fail to prevent reuse when enough executable app components can be invoked together. This claim concerns service access despite opaque weights, rather than universal recovery of interpretable weights. ^v1

## Summary

DeMistify addresses the gap between possessing a model blob and obtaining its useful function. Static analysis locates model libraries and selects the Java boundary functions needed to prepare, load and invoke local inference. It reconstructs parameters and order, then uses runtime instrumentation to call these components without navigating the intended UI or workflow.

The empirical sample began with 427,471 free Google Play apps and was narrowed to 1,511 functioning ML apps. On the September 2021 corpus, 1,250 yielded reused results matching original service outputs. The 82.73% figure therefore measures the authors' instrumented reuse pipeline in this filtered set. It is useful evidence that obfuscation can fail even without portable, understood weight files.

The implementation depends on app availability, native/Java analysis and Frida. It assumes statically carried models and inherits pointer-analysis, reflection and graph-construction limits. It does not measure recovery of a billion-parameter LLM or independently portable inference outside the original application process.

## Methods and limits

Read §§1–5 and discussion/limitations. The introduction describes 821 apps as using customized formats, while §5.3.3 describes the same cohort as identifier-obfuscated apps; do not treat these as interchangeable measurements. Figures of model reuse and model extraction require different labels.

## Access restriction

The PDF says "To copy otherwise, or republish, to post on servers or to redistribute to lists, requires prior specific permission and/or a fee." (PDF p.1). No full text made. The metadata helper's ACM copyright-policy URL is not treated as a redistribution licence.
