---
type: source
kind: standard
title: "Guide on the Use of Agentic Artificial Intelligence"
author: ["Treasury Board of Canada Secretariat"]
issued: 2026-05-22
publisher: "Government of Canada (Canada.ca)"
link: "https://www.canada.ca/en/government/system/digital-government/digital-government-innovations/responsible-use-ai/generative-ai/guide-use-agentic-artificial-antelligence.html"
accessed: 2026-10-12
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

# Guide on the Use of Agentic Artificial Intelligence

**Provenance.**
- An official guidance page for federal departments from the Treasury Board of Canada Secretariat (TBS). It sits alongside the Guide on the use of generative AI and the Directive on Automated Decision-Making.
- Dates: the page metadata gives "dcterms.issued" 2026-05-22 and "dcterms.modified" 2026-09-15, and the page footer shows 2026-09-15. The dot's draft used the modified date as the issue date.
- The dot found it and drafted the note. On 2026-10-12, claude-1's importer read the whole page (sections 1–6, glossary and references) and checked every quote.
- The page's licence terms were not checked.

**Who is behind it.**
- TBS is the central agency for federal digital and AI policy.
- The guide is meant to enable responsible adoption, not to restrict it. Its stated goal is to help federal organisations "adopt emerging AI capabilities in a responsible, secure and transparent way" (§1).
- The two case studies are illustrative stories with no named deployments or data.
- A TBS official co-wrote the OECD post that summarises this guide: [[Governing with agentic AI - when machines act on government's behalf]].

## Facts

- **Gate for use.** "You should consider agentic AI only when:" outcomes are clearly defined, decision boundaries are explicit, accountability is "clearly defined and designated", and risks "can be tested, monitored and managed across the system life cycle" (§1). ^f1
- **New principles.** "two AI agent-focused principles are introduced: bounded autonomy and recoverability". They complement the FASTER principles (Fair, Accountable, Secure, Transparent, Educated, Relevant) of the generative AI guide (§4). ^f2
- **Tamper-proof logs.** Under recoverability, "all actions taken by an AI agent should be fully logged in a system that the agent does not have the ability to change" (§4). Systems "should be designed to fail safely on the assumption that agents, tools or credentials may eventually be compromised" (§4). ^f3
- **Least privilege and identity.** "Use “read-only by default” (view and draft) where possible", and "Establish clear agent IDs to uniquely identify, manage and track individual AI agents and their actions" (§5b). ^f4
- **Resourced oversight.** The oversight plan "should acknowledge and address human-in-the-loop fatigue and scalable oversight mechanisms that remain effective as the use of agentic AI expands" (§5c). ^f5
- **Retained human competence and an external stop.**
  - "Occasionally have the agentic AI tasks performed manually by human experts for comparison with the agent’s performance" (§5h).
  - "Maintain a pause and disable mechanism (“kill switch”) external to the AI agent or agentic system" (§5j). ^f6
- **Ownership.** "Accountability always ultimately rests with the designated human owner, even when the agent acts autonomously within approved permissions". Agents are to be paused, reassigned or deactivated when their owner leaves, unless ownership is explicitly transferred (§5f). ^f7
- **Prompt injection.** "Treat external or user-provided text as data to analyze, not instructions to follow" (§5i). Case study 2 adds input cleaning ("plain text only; no links, scripts, or macros") and read-only access (§6). ^f8

## Views

- **TBS: keep agents narrow and internal.** "In many Government of Canada contexts, agentic AI is best used in tightly scoped internal workflows with clear boundaries and limited permissions, with accountable public servants making final decisions and authorizing consequential actions" (§3). ^v1
- **TBS: offloading erodes oversight.** "Continued offloading of decisions to AI agents can lead to knowledge and skill atrophy and weakened human judgment". "Maintenance of relevant skill sets among agentic AI users and deployers is a prerequisite for meaningful human oversight" (§3). The reasoning is stated, but no evidence is cited. ^v2
- **TBS: grant permissions step by step.** Narrow scopes make it easier to pilot, and "allow for permissions to increase incrementally as confidence and experience with human-in-the-loop oversight grows" (§4). ^v3
