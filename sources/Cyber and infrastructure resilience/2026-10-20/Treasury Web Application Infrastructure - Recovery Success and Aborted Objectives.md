---
type: "source"
kind: "report"
title: "INFORMATION TECHNOLOGY: Financial Management Service Successfully Demonstrated Recovery Capability for Treasury Web Application Infrastructure"
author: ["U.S. Department of the Treasury, Office of Inspector General"]
issued: "2012-05-11"
publisher: "U.S. Department of the Treasury, Office of Inspector General"
link: "https://oig.treasury.gov/system/files/Audit_Reports_and_Testimonies/OIG-12-052.pdf"
report-number: "OIG-12-052"
accessed: "2026-10-20"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Application recovery, backup access and failure recurrence", "Application recovery testing and backup integrity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# INFORMATION TECHNOLOGY: Financial Management Service Successfully Demonstrated Recovery Capability for Treasury Web Application Infrastructure

**Provenance.** Imported from the October 20 Escher dot draft; checked Treasury OIG's official report OIG-12-052, dated 2012-05-11. Read findings and Appendix 1 methods; scanned management-response material was not independently inspected.

**Who is behind it.** Treasury inspector-general IT auditors observed the exercise, reviewed documents and interviewed personnel under government auditing standards. Institutional oversight is stronger evidence than operator self-report, while remaining scoped to this historical exercise.

## Facts

- OIG "observed the exercise" held on "February 12, 2011" (p. 1). Eight primary-site applications were tested for recovery at Dallas and return (p. 2). As of the February 2011 exercise, reported May 2012; original auditor observation and document review. ^f1

- GWA and SAM each failed one of three reconstitution objectives: the replication "test objective was aborted for GWA and SAM" after a failed inter-application file transfer (p. 4). The three objectives were individually independent, so passing application checks did not imply completed replication. As of the February 2011 exercise; original audit finding. ^f2

- Management reported a fix in the release on "April 14, 2012"; OIG's acceptance was conditional, "if implemented as described" (p. 6). The same page identifies absent recovery metrics and expected/actual-result documentation. As of the May 2012 report; management-reported correction plus original OIG documentary finding, not an observed successful retest. ^f3

## Views

- Treasury OIG concludes that FMS successfully demonstrated overall disaster-recovery capability while recommending correction of the incomplete replication objective and documentation gaps (pp. 1, 5–7). This favorable overall assessment does not erase objective-level exceptions. ^v1

## Summary

The report combines direct observation of a disaster-recovery exercise with review of its plans and results. Eight applications hosted at East Rutherford were exercised at Dallas and then returned. OIG's headline finding is favorable, yet two applications did not complete one replication objective because their inter-application transfer failed. Other objectives could succeed independently, making aggregate success a poor substitute for checking whether data returned as intended. Management subsequently reported a software correction, but the OIG wording accepts its adequacy only conditionally; it does not document a witnessed successful retest. The report also identifies missing objective metrics and expected-versus-actual documentation. This is evidence about a historical exercise's scope and exceptions, rather than assurance about present Treasury systems. It supplies an institutional comparator for distinguishing restored infrastructure, working applications, completed replication and verified remediation. The objectives test different endpoints: data replication to the primary site, an unavailable-service page, and application operation at the primary location. Their independence explains why a working application and a favorable overall result can accompany incomplete failback. OIG does not collapse these distinctions, and its conditional remediation language should remain attached to the management-reported software release rather than becoming a claim of verified restoration.

## Key numbers

- Eight applications exercised; GWA and SAM each missed one of three reconstitution objectives (pp. 2–4).

## Methods and limits

No access to original exercise logs or later retests. Conditional acceptance of a management statement is not verified closure. Scanned management-response pages were not read; no current-system readiness claim follows.
