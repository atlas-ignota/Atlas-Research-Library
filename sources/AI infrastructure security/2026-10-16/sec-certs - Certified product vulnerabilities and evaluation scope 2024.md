---
type: "source"
author: ["Janovsky, Adam","Jancar, Jan","Svenda, Petr","Chmielewski, Łukasz","Michalik, Jiri","Matyas, Vashek"]
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Security assessor accreditation and performance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "sec-certs: Examining the security certification practice for better vulnerability mitigation"
issued: "2024-08"
publisher: "Computers & Security"
link: "http://dx.doi.org/10.1016/j.cose.2024.103895"
doi: "10.1016/j.cose.2024.103895"
arxiv: "2311.17603"
license: "CC BY 4.0 for the arXiv v2 edition read and reproduced; https://creativecommons.org/licenses/by/4.0/"
---

# sec-certs: Examining the security certification practice for better vulnerability mitigation

**Provenance.** DOI bibliography verified against the title; read arXiv v2 (July 1, 2024), the version associated with the journal work. [ArXiv record](https://arxiv.org/abs/2311.17603) links the journal DOI and a CC BY 4.0 license. The DOI helper's Elsevier TDM license concerns a different reproduction route.

**Who is behind it.** Masaryk University researchers; acknowledgments name public/university grants and Red Hat Czech support. Primary computational research on certification records, with incident case histories drawn from earlier papers.

## Facts
- The dataset includes 1,631 active and 3,725 archived certificates; 88 and 274 respectively had an assigned vulnerability (§5.1, p.13, prose). As of the study's snapshot; original automated mapping, not confirmed compromise counts. ^f1
- "approximately 41% of vulnerabilities were publicly disclosed in the NVD before the certification date" (§5.1, p.13). Original mapping result as of the study; this is a vulnerability-level share, not a share of certificates or proven assessor misses. ^f2
- The ROCA case links 16 certificates directly to the CVE and finds 119 referencing certificates (§6.1, pp.16–17, prose). "sec-certs directly links 16 certificates" (p.17). Original reference analysis; not 135 experimentally confirmed vulnerable products. ^f3
- Certificate references may not indicate component dependence: "false positives are possible" (§8, p.21). Product/version matching and evaluated scope also limit attribution. As of the study; original limitations. ^f4

## Views
- Authors recommend explicit evaluation boundaries, maintenance reasoning and reasons for certificate validity ending (§7). They argue that opaque dependencies impede vulnerability response. This is a recommendation, not a measured sanction-quality effect. ^v1

## Summary
The study turns public Common Criteria documents into a searchable certificate, product and dependency graph and maps likely associated vulnerabilities from NVD. It provides evidence that certification can coexist with disclosed vulnerabilities and that public records often make affected-product identification difficult.

Its strongest relevance is to the certificate's scope and lifecycle, not laboratory accreditation. A vulnerability may concern an excluded component or product version; automated matching can err; and a reference to another certificate need not imply actual dependence. Associations between assurance requirements and vulnerability severity are observational.

The ROCA analysis concerns European certification chains, including ANSSI/BSI records. It is not evidence that a named US NIAP laboratory failed or lost accreditation. The study demonstrates retrospective traceability and transparency problems while leaving the cause of individual evaluation failures unresolved.

## Key numbers
1,631 active/3,725 archived certificates; 88/274 assigned vulnerabilities; roughly 41% of mapped vulnerabilities disclosed before certification; 16 direct ROCA links plus 119 references. All taken from prose, not flattened tables.

## Methods and limits
Automated parsing, learned product/vulnerability matching, reference analysis and case studies. Disclosure and searchability affect the observed population. No causal estimate of accreditation benefits, lab misconduct rate or breach-prevention effect.
