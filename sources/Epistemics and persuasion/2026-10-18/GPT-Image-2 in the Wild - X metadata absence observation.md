---
type: "source"
kind: "paper"
title: "GPT-Image-2 in the Wild: A Twitter Dataset of Self-Reported AI-Generated Images from the First Week of Deployment"
author: ["Zewde, Kidus","Ren, Simiao","Shen, Xingyu","Wu, Jiaqi","Zhou, Yuchen","Duong, Tommy","Zhang, Zikang","Traister, Ethan","Xie, Kewen"]
issued: "2026-04-28"
publisher: "arXiv"
link: "https://arxiv.org/abs/2604.25370"
arxiv: "2604.25370"
license: "CC BY-NC-SA 4.0 (arXiv v2)"
accessed: "2026-10-18"
tier: 3
areas: ["Epistemics and persuasion"]
topics: ["Content provenance standards, deployment and limits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# GPT-Image-2 in the Wild: A Twitter Dataset of Self-Reported AI-Generated Images from the First Week of Deployment

**Provenance.** Dataset paper found through the deployment search; v2 (2026-05-05) collection and metadata-verification sections read at https://arxiv.org/html/2604.25370v2, cache dceca44b9dbc272b.txt. Bibliographic first-publication fields verified with bib; v2 is the edition read.

**Who is behind it.** Authors use scam.ai contact addresses and publish the dataset under the scamai organization, a commercial AI-detection interest. Model identity is based on self-reports, captions, search and manual curation rather than retained generation credentials.

## Facts

- The authors report that "Twitter’s CDN strips all embedded metadata on upload, leaving every image as a bare JPEG with no EXIF, XMP, or C2PA markers" (§3.4). Collection occurred April 21–26, 2026. This is their observation/interpretation; the paper does not describe paired pre-upload signed originals or a precise denominator of credential checks. ^f1

## Views

- The authors conclude that cryptographic verification is infeasible on their social-media-sourced collection. This supports a dated metadata-absence warning, not a credential-loss rate: 10,217 curated images are not 10,217 independently verified signed-original roundtrips. ^v1
