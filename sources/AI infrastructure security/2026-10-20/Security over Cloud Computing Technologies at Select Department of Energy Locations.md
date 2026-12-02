---
type: "source"
kind: "report"
title: "Security over Cloud Computing Technologies at Select Department of Energy Locations"
author: ["U.S. Department of Energy, Office of Inspector General"]
issued: "2023-03-30"
publisher: "U.S. Department of Energy, Office of Inspector General"
report-number: "DOE-OIG-23-18"
link: "https://www.energy.gov/sites/default/files/2023-04/DOE-OIG-23-18.pdf"
original: "https://www.energy.gov/sites/default/files/2023-04/DOE-OIG-23-18.pdf"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Compute-facility security audits and remediation evidence"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Security over Cloud Computing Technologies at Select Department of Energy Locations

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-19/Security over Cloud Computing Technologies at Select Department of Energy Locations.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://www.energy.gov/sites/default/files/2023-04/DOE-OIG-23-18.pdf); this is a source reading, without experimental replication.

## Who is behind it

DOE Office of Inspector General conducts a selected-location compliance audit. The auditors have documentary access but cannot inspect contents of the unmanaged accounts described; the report establishes control and inventory findings rather than an exfiltration test.

## Facts

- At five reviewed locations, OCIO initially knew of 103 cloud systems while audit work identified 227; seventeen systems received detailed review. Exact excerpt: "103 cloud-based systems" (Cloud Systems Inventory, printed p.7). As of 2023-03-30. Original audit comparing central inventory with site records. ^f1
- A file-sharing service had 627 unmanaged headquarters-email accounts, 376 active and 464 gigabytes stored; OIG lacked content access and could not establish sensitivity. Exact excerpt: "could not determine whether sensitive information was stored" (Unmanaged Cloud Systems, printed p.7). As of 2023-03-30. Original audit using service-provider account information; content not inspected. ^f2

## Views

- DOE OIG argues cloud authorizations need customer-specific controls, continuing monitoring and an accurate inventory, rather than relying solely on provider or other-agency approval. ^v1

## Summary

DOE OIG reviews cloud security at five locations and examines seventeen selected systems in detail. The audit identifies authorization, monitoring and inventory gaps. Central records list 103 systems while site work identifies 227, and some FedRAMP-authorized services lack required customer monitoring. Separately, the auditors identify a large set of unmanaged file-sharing accounts and stored data, but cannot inspect content or establish whether sensitive information is present. These are inventory and control failures, not measurements of exfiltration. The report distinguishes management plans and partial recommendation closure from unresolved work. It supplies independent compliance oversight, without being an adversarial access test or a representative estimate for the whole department.

## Methods and limits

Cover/memorandum date, findings pp.3-7, inventory/account passages, management response and OIG disposition.

Five selected locations, seventeen detailed systems, remote compliance audit; account contents inaccessible. Sensitive contents/exfiltration unproven. Scanned management letters not checked.

## Import checks and corrections

- Record storage in gigabytes as source states; do not relabel as GiB.
- Two partial closure decisions are narrower than fleet remediation.

**Full-text handling.** Retained the freely published source under the library reproduction default; no restrictive notice was found in the checked edition.

## Source and versions

- https://www.energy.gov/sites/default/files/2023-04/DOE-OIG-23-18.pdf
