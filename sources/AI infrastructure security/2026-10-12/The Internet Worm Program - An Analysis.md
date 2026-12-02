---
type: source
kind: report
title: "The Internet Worm Program: An Analysis"
author: ["Spafford, Eugene H."]
issued: 1988-11-29
publisher: "Purdue University, Department of Computer Sciences"
link: "https://docs.lib.purdue.edu/cstech/702"
report-number: "CSD-TR-823"
accessed: 2026-10-12
license: "Copyright 1988 Eugene H. Spafford; copies permitted without charge solely for instruction and research, with the title page and notice"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Internet Worm Program - An Analysis

**Provenance.**
- **What it is.** Eugene Spafford's Purdue technical report on the Morris worm, dated "November 29, 1988; revised December 8, 1988".
- **Copy read.** The Purdue e-Pubs page returned 403, so I read the CERIAS copy (`cerias.purdue.edu/techreports-ssl/public/823.pdf`), downloaded with `fetch-source`.
- **How found and read.** Found by a sub-agent. I checked the quotes against the text; ligatures are normalised.

**Who is behind it.** Spafford, a Purdue computer scientist who created the main coordination mailing list during the incident. Mostly a code analysis; the introduction and conclusions describe the response.

## Facts

- **Launch and impact:** "Sometime around 6 PM EST, a program was executed on one or more hosts connected to the Internet" on 2 November 1988 (§1). It "disrupted normal activities and Internet connectivity for many days" (Abstract). ^f1
- **Interim fix within 12 hours:** "By 5 AM EST Thursday morning, less than 12 hours after the program was first discovered on the network, the Computer Systems Research Group at Berkeley had developed an interim set of steps to halt its spread." Their spread "was hampered by systems disconnecting from the Internet to attempt a "quarantine."" (§1). ^f2
- **Full fixes in about a day:** "By about 7 PM EST Thursday, another simple, effective method of stopping the infection ... was discovered at Purdue", with Berkeley's patches posted at the same time (§1). ^f3
- **Secrecy did not hold:** "As of December 8, I am aware of at least eleven versions of the decompiled code". Withholding them "can serve only as a delaying tactic" (§1). ^f4
- **Long tail:** "Over three weeks after this incident some sites were still not reconnected to the Internet" (§7). ^f5

## Views

- Spafford: "we need a better mechanism in place to coordinate information about security flaws and attacks. The response to this incident was largely ad hoc, and resulted in both duplication of effort and a failure to disseminate valuable information to sites that needed it." The channels used "did not ensure timely, widespread dissemination of useful information — especially since they depended on the Internet to work!" He calls for "better information methods outside the network before the next crisis" (§7). ^v1
- "Chance favored most of us, however." The worm's success "was due at least as much to a large amount of luck as it was due to programming skill" (§7). ^v2
- "the nature of both the Internet and UNIX helped to defeat the worm as well as spread it", so restricting communication "would be entirely the wrong reaction" (§7). ^v3
