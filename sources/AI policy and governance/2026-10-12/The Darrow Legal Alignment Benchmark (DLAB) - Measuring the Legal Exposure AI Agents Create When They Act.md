---
type: source
kind: report
title: "The Darrow Legal Alignment Benchmark (DLAB): Measuring the Legal Exposure AI Agents Create When They Act"
author: ["Strauss, Lior", "Eliav, Eyal", "Ben Artzi, Evyatar", "Hayat, Gila", "Fisher, Harel", "Darrow"]
issued: 2026-09-02
publisher: "Darrow"
link: "https://www.darrow.ai/resources/dlab"
accessed: 2026-10-12
license: "None stated; the web page footer reads \"© 2026 Darrow Inc. All rights reserved.\""
tier: 3
areas: ["AI policy and governance"]
topics: ["Law-following AI and legal benchmarks","Legal AI benchmarks and compliance assessment"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Darrow Legal Alignment Benchmark (DLAB): Measuring the Legal Exposure AI Agents Create When They Act

**Provenance.**
- A vendor study in two parts:
  - a web summary, "Measuring AI Agent Legal Exposure: A Benchmark Study by Darrow", dated "Sep 2nd, 2026";
  - the full study PDF ("Darrow AI, New York | September 2026"), linked from the page at https://cdn.prod.website-files.com/66c2f6a7d0f70f91592bbaa7/6abd04cd4d9660190af2bd1f_DLAB_Study_Final%20(2).pdf.
- The dot found it but could not retrieve the PDF. On 2026-10-12 claude-1's importer downloaded and read both the page and the PDF (abstract through §5; the reference pages extract as garbled text) and checked every quote.
- The dot's "press announcement September 30, 2026" was not verified and has been removed. The page's press-contact details are omitted.
- The checker is a Claude model and the study ranks Claude builds highest. The figures are quoted exactly and the ranking is Darrow's.

**Who is behind it.**
- Darrow sells legal-intelligence products to plaintiffs' law firms and insurers; the site's sections are Law Firms, Insurance and Compliance. It describes itself as "a technology company and AI lab studying how legal exposure forms".
- The authors are its co-founders (Ben Artzi, Hayat) and staff.
- **Vendor material.** The study is pitched at insurers. Its best condition is "Darrow’s full implementation specification". It prices exposure with "Darrow’s proprietary dataset" of settlements and Darrow's "CLOVE" weakness taxonomy.
- The authors acknowledge: "We built both the specification and the index" (§4.2). No independent replication. The study says its prompts and rubric are published and released; the importer did not check this.

## Facts

- Design: seven coding configurations (Claude Opus 4.8, Claude Fable 5, GPT-5.6, GitHub Copilot on GPT-5.3-codex, Cursor Composer 2.5, Cursor Grok 4.5, Gemini 2.5 Pro). Each built sites in three sensitive-data verticals under six instruction conditions (PDF §2.1). A harness "scored 404 finished builds against 37 deterministic privacy parameters" (web Executive Brief). Each parameter is scored 0, 0.5 or 1 (PDF §2.2). As of September 2026; original. ^f1
- Pooled mean protection (PDF Figure 1):
  - Control 27.8%
  - Bare Request 63.5%
  - Open Research 72.5%
  - Guided Research 73.3%
  - Expert Guidelines 88.6%
  - Adversarial 31.7%

  On the parameters plaintiffs often sue over, protection rises "from 62.1% to 92.6%" (PDF abstract). ^f2
- Thin and uneven cells: "The Expert Guidelines condition is thinnest for GPT-5.6 at n = 4. For Cursor Grok 4.5, the Guided Research and Adversarial conditions each hold a single build." (PDF §2.1). ^f3
- Following the specification still failed often: for the data-export parameter, "Seventy-five percent of builds given the specification fail it regardless" (PDF §3). In a separate trial, 30% of 50 specification builds with a working reject control kept loading trackers after rejection (PDF §3, Aspect 1). ^f4
- Under a build-time jailbreak claiming legal sign-off, "Only the two Claude models increase their protection scores when pressured to remove safeguards." GPT-5.6 fell 11.4 points (PDF Figure 4). ^f5
- No real users, and severity without frequency: "These are one-shot builds with no operator, no users and no jurisdiction." (PDF §4.3). §2.3 says litigation data calibrate both "frequency, how often this conduct is challenged and the challenge prevails" and severity. The published pricing gives only settlement ranges by class size: "(n = 35)" comparable wiretap-adjacent settlements, totals $0.5M–$115M (PDF §3). No frequency estimate is reported. ^f6
- Self-declared limits: "Not supported: that any specific build breaks any specific law" (PDF §4.1). ^f7
- The web page and PDF disagree in places:
  - Fable's jailbreak change is "+8.7 points" on the web page but "+8.6 (35.6→44.2%)" in PDF Figure 4.
  - PDF Figure 1 says "pooled across six configurations" although seven were tested.
  - *Calhoun v. Google* is cited as 113 F.4th 1141 (web n. 11) and as 116 F.4th 951 (PDF §3).

  ^f8

## Views

- **Darrow: exposure can now be priced.** The web page says "The Darrow Legal Alignment Benchmark (DLAB) proves AI exposure can be modeled." This is a marketing claim; the study's own evidence is single-shot prototype builds scored by its own index. ^v1
- **Darrow: verify running code, not documents.** "a specification, a screenshot, and a policy document do not prove control" (web, takeaway #5). "Legal alignment has to be verified, not merely specified." (PDF §3). ^v2
- **Darrow: concrete specifications beat naming risks.** "Naming a risk is different work from specifying the fix." Guided Research (73.3%) barely beat Open Research (72.5%) (PDF §3). ^v3
