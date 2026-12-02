---
type: source
kind: standard
title: "Agentic AI addendum to the AI technical standard for Australian Government"
author: ["Digital Transformation Agency"]
issued: 2026-06-04
publisher: "Digital Transformation Agency, Australian Government (digital.gov.au)"
link: "https://www.digital.gov.au/policy/ai/agentic-ai-addendum"
accessed: 2026-10-12
license: "CC BY 4.0 (© Commonwealth of Australia; site footer)"
tier: 3
areas: ["AI policy and governance"]
topics: ["AI adoption in government"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Agentic AI addendum to the AI technical standard for Australian Government

**Provenance.**
- A 32-page standard from Australia's Digital Transformation Agency (DTA). It adds agent-specific statements (AGT.1–AGT.8) to the existing AI technical standard for government.
- Landing page "LAST UPDATED: 4 Jun 2026". The PDF itself carries no date, so `issued` is that update date. PDF: https://www.digital.gov.au/sites/default/files/documents/2026-06/Addendum-Agentic-AI.pdf.
- The dot found it and drafted the note. On 2026-10-12, claude-1's importer read the whole PDF and checked every quote.
- The PDF is marked "OFFICIAL", Australia's baseline security marking, not a restriction. The site licence is CC BY 4.0.

**Who is behind it.**
- The DTA is the Australian Government's digital policy agency, and its mandate is to enable adoption: the standard is "best practice guidance for Australian Government agencies implementing agentic AI" (p. 1).
- Named products (LangChain, Temporal, Kafka and others) are examples only. The standard says they do not "imply endorsement by the DTA" (p. 1).
- The DTA's AI Branch Manager co-wrote the OECD post that describes this addendum: [[Governing with agentic AI - when machines act on government's behalf]].

## Facts

- **Relationship to the base standard.** "All existing statements, criteria, and general guidance outlined in the AI technical standard still apply" (p. 15). Agencies "are expected to apply this addendum in conjunction with the AI technical standard" (p. 1). ^f1
- **Mandatory and recommended criteria.** Criteria are grouped under "Agencies must:" and "Agencies should:".
  - Must: accountability, oversight and explanation (AGT.1.1–1.3), core workflow design (AGT.3.1–3.4), data exchange (AGT.4.1), model selection (AGT.5.1), evaluation (AGT.6) and continuous monitoring (AGT.8.1).
  - Should: the orchestration layer (AGT.1.4), memory management (AGT.2), protocol and tool selection (AGT.7) and a "control tower" (AGT.8.2). ^f2
- **Oversight.** "Oversight must be maintained through a human-in-the-loop or human-on-the-loop governance model" (AGT.1.2, p. 16). The background section still lists human-out-of-the-loop, with periodic audits and post-action sampling, as one oversight mode (p. 14). ^f3
- **Accountability.** "a human should be assigned accountability for the decisions made by these agents" (AGT.1.1, p. 15). ^f4
- **Explanation.** One suggested way to document reasoning is "including prompts to ‘think step-by-step’ to capture the output of the agent’s thinking process" (AGT.1.3, p. 17). The standard does not discuss whether such output faithfully reflects the model's actual reasoning. ^f5
- **Data gate.** "Agencies must not progress beyond early design or experimental stages unless data quality, governance, and security are confirmed and have been assessed as fit for the level of autonomy" (Data, p. 22). ^f6
- **Identity and stopping.** "Assign a unique identity to each agent" (AGT.3.3), and set "minimum technical requirements for implementing kill switches" (AGT.3.4), both on p. 20. ^f7

## Views

- **DTA: oversight runs through auditable logs.** To keep outcomes auditable, agentic systems should operate under human oversight, typically human-on-the-loop. "This requires AI systems to generate transparent, auditable reasoning logs that support human review, approval, and accountability" (p. 8). ^v1
- **DTA: agents can transform administration.** "Agents can shift public administration from doing things right to doing the right things, delivering faster, more accountable, and outcome-driven services" (p. 11). This is a statement of intent without evidence, and it reflects the agency's adoption mandate. ^v2
