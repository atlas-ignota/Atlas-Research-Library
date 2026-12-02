---
type: source
kind: report
title: "United States v. Christina Chapman et al. — Indictment"
author: ["United States Department of Justice"]
issued: 2024-05-08
publisher: "U.S. District Court for the District of Columbia / Department of Justice"
link: "https://www.justice.gov/usao-dc/media/1352191/dl"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Insider threats and access controls at AI organisations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# United States v. Christina Chapman et al. — Indictment

**Provenance.** Redacted indictment linked from the May 2024 DOJ action. Read the introduction and factual employment/access allegations, especially paragraphs 23(b–c), 23(w–ddd); payroll tables were not used for row-level amounts. Related later disposition: [[DOJ - Christina Chapman sentencing (2025)]].

**Who is behind it.** A prosecution document stating allegations at filing, not a finding of guilt or a current docket-status review. The government selects and presents evidence to support criminal charges; victim names are generally anonymized.

## Facts

- The charged network obtained jobs, frequently through staffing companies, and company-issued devices giving internal-system access. "often indirectly through staffing companies or other contracting organizations" (p.3, paragraph 3). As of 2024-05-08; original charging allegation. ^f1

- The indictment alleges more than 300 impacted companies, more than 60 compromised identities and at least $6.8 million in worker revenue. "It impacted more than 300 U.S. companies" (p.4, paragraph 5). As of 2024-05-08; original charging allegation; the same figures are repeated in the DOJ release and Mandiant report. ^f2

- Documented role examples include streaming/video engineering and Python development. A video engineer obtained employment on November 21, 2022; a staffing-company software engineer was hired June 16, 2023 and assigned to a healthcare-administration company July 17. "obtained employment as a video engineer" (p.13, paragraph 23(b)(i); pp.29–31, paragraphs 23(w), (aa–bb)). As of 2024-05-08; original charging allegations. ^f3

- At a California cybersecurity contractor, the indictment describes one contractor plus eight others associated with the same North Korean worker group; all came through staffing companies. "eight other contractors associated with this group of North Korean IT workers obtained jobs at CSF-1" (pp.14–15, paragraph 23(c)). As of 2024-05-08; original charging allegation; not nine additional companies. ^f4

- A restaurant-chain software engineer was hired October 16, 2023; downloads are alleged October 16–November 9. The filing does not date employer discovery. "had access to sensitive segments of Company 8 servers" (p.35, paragraphs 23(tt–vv)). As of 2024-05-08; original charging allegations. ^f5

- A clothing-brand contractor began March 20, 2023; the filing alleges apparent exfiltrations September 9–October 4, without identifying the contents or dating discovery. "what appeared to be 15 separate exfiltrations of data" (pp.35–36, paragraphs 23(ww–xx)). As of 2024-05-08; original charging allegation; retain the qualification. ^f6

- The introduction calls three government-agency attempts thwarted. The detailed GSA account nevertheless records a September 27, 2023 staff meeting, further silent meetings and an October 2 termination decision. This is limited participation, not proof of sensitive access. "GSA staff made the determination to terminate" (p.37, paragraph 23(ddd); compare p.4 paragraph 5). As of 2024-05-08; original charging allegation; internal difference in level of description. ^f7

- For an ICE contractor attempt, staffing-company HR raised identity issues October 24, 2023; required fingerprints were not supplied and agency verification did not complete. "was not verified to work as a contractor for DHS/ICE" (p.36, paragraph 23(yy)). As of 2024-05-08; original charging allegation. ^f8

## Views

- The prosecution characterizes the network as a coordinated identity, employment and laundering fraud; the detailed allegations support separating commercial hiring, staffing-company hiring, agency verification and actual sensitive access. No statistical confidence is supplied. ^v1

## Summary

This is the most detailed early official record of the Chapman network. Its introductory totals concern impacted companies and stolen identities; they do not enumerate unique workers, applicants or positions. The narrative follows the device and employment chain from recruitment material through third-party staffing firms, shipment to a U.S. facilitator, remote desktop installation and salary collection. It identifies a broad engineering workforce rather than a set of nominal accounts with no work access.

The strongest access and theft allegations concern the restaurant and clothing companies. The restaurant worker obtained a software engineering job and server access, then downloaded information during a specified period. The clothing contractor allegedly caused apparent exfiltrations months after the assignment began, but the document does not specify the content or amount. These are allegation-level events, not a complete count of theft victims. The filing also shows why government-agency attempts need stage-specific descriptions: its high-level introduction says they were thwarted, while the GSA narrative records meetings before termination. It supplies many hiring, payment and activity dates but no defensible cohort detection latency. The July 2025 sentencing release provides a later scheme total and Chapman’s guilty plea; it does not independently prove every factual allegation here.

## Key numbers

- More than 300 companies; more than 60 identities; at least $6.8 million revenue (paragraph 5, p.4).
- Nine associated contractors at one cybersecurity contractor (paragraph 23(c), pp.14–15).
- Fifteen apparent exfiltrations at one clothing company (paragraph 23(xx), p.36).

## Methods and limits

- No application population, unique-worker denominator, complete per-company access inventory or hire-to-discovery series. Payroll-table alignment was not used. Charging allegations remain distinct from the later conviction and sentencing summary.

