---
type: "source"
kind: "report"
accessed: "2026-10-19"
tier: 3
areas: ["AI infrastructure security"]
topics: ["On-device model recovery, reuse and protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "A Teardown of Apple's On-Device Foundation Models: Architecture, Quantization, and Container Formats of the FM_GenerativeModels Asset Set"
author: ["Yu, Yao-Hsing"]
publisher: "GitHub (yu314-coder)"
link: "https://github.com/yu314-coder/afm-ifp-teardown"
---

# A Teardown of Apple's On-Device Foundation Models: Architecture, Quantization, and Container Formats of the FM_GenerativeModels Asset Set

**Provenance.** Original repository README and paper TeX read directly on 2026-10-19. Current README labels status 2026-10; TeX uses a dynamic revision date, so no fixed issued date assigned. Found through Apple model extraction searches. Paper: https://raw.githubusercontent.com/yu314-coder/afm-ifp-teardown/main/paper/afm_teardown.tex

**Who is behind it.** Independent investigator Yu Yao-Hsing, as named in the manuscript; affiliation/expertise not established here. Unreviewed evolving work with explicit corrections and superseded hypotheses. No independent replication read.

## Facts

- The paper says it works by "mounting the shipped, unencrypted Cryptex disk images read-only" (Introduction / evidence scope). Thus the reported access is to distributed assets, without a demonstrated enclave break. As of October 2026 repository status; original account. ^f1
- The paper reports dense backbone approximately 3B parameters in a 1.3GB image; sparse backbone 9.862B stored parameters, approximately 1.4B active per token, in a 5.8GB image (The instruct_3b Backbones, Parameter budgets). These are reported architecture/file measurements, not task-performance validation. Original investigation. ^f2
- The manuscript states "A coherent from-weights forward pass nevertheless does not follow." (Abstract). README claims complete weight recovery but separately records unsuccessful assembled inference. This supports a claimed decode/export result, with faithful standalone inference unresolved. Original limitation, current October 2026 status. ^f3

## Views

- The investigator attributes remaining failure to runtime computation/embedding conventions rather than simple asset encryption. That diagnosis is provisional; executing Apple's existing framework is separately discussed and is not validation of a reconstructed model. ^v1
