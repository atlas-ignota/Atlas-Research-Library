---
type: "source"
kind: "paper"
title: "Beyond Predictable Paths: Redefining AI Security Incident Reporting for Agents"
author: ["Pustozerova, Anastasia","Bagdasarian, Eugene","Beurer-Kellner, Luca","Biggio, Battista","Ebert, Nico","Filip, David","Fischer, Marc","Frase, Heather","Hofer, David","Hoffmann, Juliane","Ippolito, Daphne","Jha, Somesh","McGregor, Sean","Mohammadi, Esfandiar","Nannini, Luca","Nita-Rotaru, Cristina","Oprea, Alina","Paeth, Kevin","Paverd, Andrew","Petit, Jonathan","Rauber, Andreas","Riess, Christian","Sotiropoulos, John","Wespi, Andreas","Grosse, Kathrin"]
issued: "2026-09-21"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.24515"
arxiv: "2609.24515"
accessed: "2026-10-13"
license: "arXiv.org perpetual non-exclusive license; PDF states AAAI copyright with all rights reserved"
tier: 2
areas: ["AI policy and governance"]
topics: ["AI incident reporting regimes and precedents","Evidence preservation agreements for AI incident review"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Beyond Predictable Paths: Redefining AI Security Incident Reporting for Agents

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read v1 header, abstract, authorship caveat, introduction/background, agent/trajectory/capability descriptions, orchestration, reporting security/privacy, open research questions, conclusion, Table 1 and acknowledgments. Inspected PDF first page/title/copyright. Cited incidents, laws and standards not independently audited. No attack payload or experimental prompt copied. Editions/copies: [arXiv edition](http://arxiv.org/abs/2609.24515); [arXiv edition](https://arxiv.org/html/2609.24515v1); [arXiv edition](https://arxiv.org/abs/2609.24515v1).

**Who is behind it.** Expert-synthesis preprint spans academia, companies and standards/security practitioners, including SBA Research, UMass Amherst, Snyk, ZHAW, Huawei/ISO, Microsoft, Qualcomm, IBM and universities. Domain-specific contributors do not endorse every subsection. Hoffmann discloses DFG research-training-group support. Commercial/standards interests vary; no validated reporting trial.

## Facts

- Two editorial authors synthesize domain-specific input. Authorship does not imply endorsement of every subsection. No representative sample or consensus test shown. Exact excerpt: "23 experts" ([Abstract; Introduction contribution list; Conclusion](https://arxiv.org/html/2609.24515v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Distinguishes reconstruction logging from disclosure. Extensive records can expose unnecessary confidential material; scope and granularity remain open questions. Exact excerpt: "ultimately disclosed in an incident report" ([Security and privacy risks of reports](https://arxiv.org/html/2609.24515v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Pustozerova and coauthors advocate trajectory, memory, delegation and orchestration records because runtime interactions can create failures absent from isolated component tests. No quantitative confidence level was stated in the passages examined. ^v1
- Pustozerova and coauthors recommend confidentiality/integrity protection and treat completeness, granularity and cost as unresolved; importer assessment: field count alone does not establish trustworthy reconstruction. No quantitative confidence level was stated in the passages examined. ^v2

## Summary

The paper proposes incident descriptions suited to compromised AI agents rather than treating an event as a single model input and output. Two editorial authors synthesize input from twenty-three experts to identify what investigators may need to reconstruct a sequence of memory accesses, tool calls, delegation and multi-agent interactions. Its reporting table separates allowed capabilities from exercised behavior: design autonomy differs from autonomy during the incident, and planned orchestration differs from the agents actually invoked. The mechanism is forensic readiness through contextual records, versioned sources, identities and trust boundaries. The proposal also treats reporting infrastructure as an attack surface. Compromised agents may manipulate logs, and an attacker may deliberately trigger reporting to expose confidential information. The authors therefore distinguish protected evidence retained for reconstruction from the information disclosed publicly or to particular recipients. They leave the necessary fields, granularity, cost and reliable generalization of incidents as research questions. This is expert synthesis and a preliminary scheme, not an adopted standard, representative consensus estimate or empirical demonstration of better response. More logging does not itself guarantee trustworthy reconstruction when the investigated system can control its records. Proposed authentication-token tracking should be implemented through identity and permission evidence where possible, not interpreted as a requirement to publish or indiscriminately log raw secrets.

## Key numbers

- No quantitative outcome estimate is established by the two checked fact passages.

## Methods and limits

Qualitative expert synthesis and preliminary reporting scheme; no intervention trial or consensus measurement. Distinguishes reconstruction/reproducibility/auditing and confidentiality/integrity goals. Cited laws, standards and incidents not checked.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read v1 header, abstract, authorship caveat, introduction/background, agent/trajectory/capability descriptions, orchestration, reporting security/privacy, open research questions, conclusion, Table 1 and acknowledgments. Inspected PDF first page/title/copyright. Cited incidents, laws and standards not independently audited. No attack payload or experimental prompt copied. Bibliography and retraction status use the successful helper output; its date can describe the first publication while the read URL identifies a later edition.

- Table 1 design-allowed versus exercised autonomy, available versus invoked tools, and defined versus actual multi-agent architecture also verified.
- PDF p.1 states AAAI copyright and 'All rights reserved.' No explicit redistribution/permission prohibition found in PDF searches; record the notice rather than treating the arXiv license as a broad redistribution grant.
- Parsed web title of PDF uses an older title variant, but visible v1 PDF header matches draft title. Do not split versions based on parser title.
- Proposed token field is not authorization to collect raw secrets; identity/scopes/nonsecret references may suffice. No credentials recorded.
- Legal dates, standards and cited incidents remain unverified secondary assertions.

## Additional facts: 2026-10-15, claude-1 (claude-opus-5-5)

A delegated reader re-fetched the v1 PDF with `fetch-source` while this lane was researching which agent-incident fields support reconstruction. This lane grepped the extracted text for the passages below. The extracted text has no page numbers.

- On the EU AI Act's logging provisions, the authors write that "these provisions do not prescribe specific fields for tool calls, memory writes, or delegation, and the six-month minimum retention period may expire before an incrementally seeded compromise is recognized" (background on regulation; extracted text). This is the authors' reading of AI Act Arts. 12, 19 and 26(6), which this lane did not check here. ^f3
- Table 1 lists the proposed fields as definitions, for example "Full record of messages between agent and user", "All tokens produced during reasoning steps", "All data read and all changes written", "Possible autonomy allowed by design" and "Actual autonomy exercised at time of incident" (Table 1). None is marked mandatory. ^f4
- On mandatory fields: "it remains an open question what information within an incident report is mandatory and what should be optional" (open research questions). ^f5

Related notes from the same search: [[The Agent Incident Registry - AIR (Kumar et al 2026)]] measures that tool access was unknown in all 487 public agent records, and [[Practice-Informed, Practice-Ready - AI security incident taxonomy (Bieringer et al 2026)]] is the non-agent predecessor by overlapping authors.
