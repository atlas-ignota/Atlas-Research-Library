---
type: "source"
kind: "post"
title: "17K Building Control (BACnet) Servers Connected to the Internet"
author: ["Gartner, Alex"]
issued: "2019-02-27"
publisher: "Censys"
link: "https://censys.com/blog/17k-building-control-bacnet-servers-connected-to-the-internet/"
accessed: "2026-10-17"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Exposed industrial devices and owner notification"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# 17K Building Control (BACnet) Servers Connected to the Internet

**Provenance.** Original Censys scanner post, found through the broader building-controls exposure search. Complete text read; HTML author metadata identifies Alex Gartner.

**Who is behind it.** Censys, a commercial internet-discovery provider. Primary scan result with promotional and speculative risk commentary; Target is a repeated analogy, not a BACnet-sabotage case.

## Facts

- Censys reported “16,899 BACnet servers accessible across the Internet” (opening paragraphs). As of February 27, 2019; original scan observation across buildings generally, not a verified data-centre subset or a current count. ^f1
- It identified more than 2,000 Niagara AX/4 systems as potentially affected by CVE-2017-16744, while explicitly stating “our data doesn’t determine whether these systems are patched” (Exposed, vulnerable BACnet systems online today). As of February 2019; product/version inference, not verified exploitation. ^f2

## Views

- Censys recommends isolation, restricted administration and patching. It argues contractor ownership can leave control-system security outside IT oversight, but supplies no measured contractor-versus-IT comparison. ^v1
