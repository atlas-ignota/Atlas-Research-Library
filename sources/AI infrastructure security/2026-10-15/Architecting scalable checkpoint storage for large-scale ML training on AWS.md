---
type: source
kind: post
title: "Architecting scalable checkpoint storage for large-scale ML training on AWS"
author: ["Sistla, Venkata","Niu, Yanjie","Basudan, Hossam","Devabakthini, Siva"]
issued: 2025-06-16
publisher: "AWS Storage Blog"
link: "https://aws.amazon.com/blogs/storage/architecting-scalable-checkpoint-storage-for-large-scale-ml-training-on-aws/"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model-weight copies, hosting custody and inventory completeness","GPU runtime freezing and state preservation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Architecting scalable checkpoint storage for large-scale ML training on AWS

**Provenance.** Read checkpoint architecture, sizing and tiered implementation sections; vendor engineering guidance.

**Who is behind it.** AWS engineers promote AWS storage. Worked examples describe architecture, not an observed frontier developer's fleet.

## Facts
- Data parallelism creates "multiple copies (called replicas)" of a model, whereas model parallelism partitions one model (Checkpoint sizing). As of 2025-06-16; original technical explanation. ^f1
- Example scheduling comments specify "Save to local NVMe every 5 minutes" and "Save to Amazon S3/FSx every hour" (Tiered checkpointing implementation). Same date; original illustrative code, not measured practice. ^f2

## Views
- Authors recommend tiered local/durable checkpoints and hierarchical distribution to improve recovery and reduce storage load; no independent validation given. ^v1

## Summary
Recovery architectures can retain distinct local, peer-redundant and durable checkpoint artifacts alongside running replicas. Inventorying only the central object store misses these possible copies.

## Key numbers
- Five-minute local and 60-minute durable example intervals (f2).

## Methods and limits
Illustrative architecture/code; no actual Claude/GPT/Gemini inventory or DR topology. GPU count cannot establish complete model-copy count.
