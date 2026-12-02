---
type: "source"
kind: "paper"
title: "Auditing Frameworks Need Resource Isolation: A Systematic Study on the Super Producer Threat to System Auditing and Its Mitigation"
author: ["Jiang, Peng","Huang, Ruizhe","Li, Ding","Guo, Yao","Chen, Xiangqun","Luan, Jianhai","Ren, Yuxin","Hu, Xinwei"]
issued: 2023-07-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2307.15895"
arxiv: "2307.15895"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# Auditing Frameworks Need Resource Isolation: A Systematic Study on the Super Producer Threat to System Auditing and Its Mitigation

## Provenance

Original source reached through the Escher scout draft dated 2026-10-16. This importer checked the selected quoted claims against the source; reading scope: Title, abstract/introduction, selected threat-model/design/evaluation passages, acknowledgments; not a full-paper reread. Publisher proceedings PDF read; the bibliography helper supplies the matching arXiv record. Both versions are grouped here.

[Read edition](https://www.usenix.org/system/files/usenixsecurity23-jiang-peng.pdf). Other versions/routes of this work: [publisher / author copy](https://www.usenix.org/conference/usenixsecurity23/presentation/jiang-peng); [publisher / author copy](https://www.usenix.org/system/files/usenixsecurity23-jiang-peng.pdf); [arXiv](https://arxiv.org/abs/2307.15895).

## Who is behind it

First five authors: MOE Key Lab of HCST, School of Computer Science, Peking University; final three: Huawei Technologies. Acknowledgment: National Key Research and Development Program 2022YFB4501802; NSFC 62172009 and 62141208; Huawei Research Fund. Builders evaluate their own auditing design; commercial affiliation/funding disclosed.

## Facts

- Authors report no dropped events under the evaluated super-producer loads. Thirty-second controlled experiments vary write/count operations and compare generated with user-space processed events. Exact wording: "ZERO events" (§5.1, printed pp.361–362). As of 2023; original experiment. ^f1
- System-call parameter values larger than 80 bytes are truncated, following Sysdig's practice. Exact wording: "80 bytes" (§4.4.1, printed pp.359–360). As of 2023; original implementation description. ^f2

## Views

- Jiang et al.: Advocate self-consuming execution: each thread uses its own resource quota to process its provenance data, preserving OS resource isolation. Reason: The authors identify centralized auditing as the cause of resource/data interference. (§4.2). Confidence not quantified. ^v1

## Summary

NODROP addresses the authors’ super-producer threat: one process can generate enough audit data to interfere with other processes or exceed a centralized consumer’s capacity. Its self-consuming design makes producer threads process their own provenance data within their resource quotas. The reported zero-loss result comes from controlled stress tests; the implementation separately truncates large syscall parameters. The paper’s threat model assumes trustworthy kernel collection and protected downstream analysis/storage.

## Key numbers

Zero dropped events in the reported stress tests (§5.1; ^f1); parameter values above 80 bytes truncated (§4.4.1; ^f2).

## Methods and limits

Controlled super-producer and CloudSuite web-serving simulations. The threat model assumes uncompromised kernel collection; capture counts do not test full argument retention. No artifact execution.
