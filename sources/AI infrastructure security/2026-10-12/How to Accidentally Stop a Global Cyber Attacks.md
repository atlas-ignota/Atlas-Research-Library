---
type: source
kind: post
title: "How to Accidentally Stop a Global Cyber Attacks"
author: ["MalwareTech"]
issued: 2017-05-13
publisher: "MalwareTech"
link: "https://www.malwaretech.com/2017/05/how-to-accidentally-stop-a-global-cyber-attacks.html"
archived: "https://web.archive.org/web/20180103080352/https://www.malwaretech.com/2017/05/how-to-accidentally-stop-a-global-cyber-attacks.html"
accessed: 2026-10-12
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

# How to Accidentally Stop a Global Cyber Attacks

**Provenance.**
- **What it is.** The first-hand blog account by the researcher who registered WannaCry's "kill switch" domain on 12 May 2017.
- **Copy read.** The live site returned 403, so a sub-agent read the Wayback copy (archived January 2018) with `fetch-source`. I checked the quotes against that text. Reader comments were ignored.
- **Byline.** The post is signed "MalwareTech" and never names the author; the identification as Marcus Hutchins is public knowledge, not stated in the post.

**Who is behind it.** A private malware researcher who ran botnet sinkholes as his job. The account is first-hand and candid about confusion.

## Facts

- **Discovery and action:** returning home "at about 2:30", he saw NHS reports, got a sample, and "instantly noticed it queried an unregistered domain, which i promptly registered." The campaign "started at around 8 AM UTC". ^f1
- **Routine practice, not luck:** "the actual registration of the domain was not on a whim. My job is to look for ways we can track and potentially stop botnets ... In fact I registered several thousand of such domains in the past year." ^f2
- **Nobody understood at first:** "Humorously at this point we had unknowingly killed the malware". Around 6:23 PM BST a colleague briefly concluded the registration had triggered encryption, which was "later proven to not be the case". ^f3
- **Why it worked:** "if the connection is not successful it ransoms the system, if it is successful the malware exits". "because WannaCrypt used a single hardcoded domain, my registartion of it caused all infections globally to believe they were inside a sandbox and exit". ^f4
- **Partners:** the UK NCSC "helped ensure our sinkholes were not mistaken for criminal controlled infrastructure", and the FBI and ShadowServer helped notify non-UK victims "in a very short span of time". ^f5

## Views

- On the mechanism: "The reason which was suggested is that the domain is a "kill switch" in case something goes wrong, but I now believe it to be a badly thought out anti-analysis." ^v1
- On durability: "our sinkholing only stops this sample and there is nothing stopping them removing the domain check and trying again, so it's incredibly importiant that any unpatched systems are patched as quickly as possible." ^v2
