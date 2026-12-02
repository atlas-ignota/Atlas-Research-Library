---
type: "source"
kind: "report"
title: "Disaster Recovery Capabilities of the Enterprise Payment Switch"
author:
  - "U.S. Postal Service Office of Inspector General"
issued: "2009-07-30"
publisher: "USPS OIG"
report-number: "IS-AR-09-009"
link: "https://www.uspsoig.gov/sites/default/files/reports/2023-01/IS-AR-09-009.pdf"
license: "Not stated; federal oversight report"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 1
areas:
  - "Cyber and infrastructure resilience"
topics: ["Incident-response exercises and verified corrective action"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://www.uspsoig.gov/sites/default/files/reports/2023-01/IS-AR-09-009.pdf"
---

# Disaster Recovery Capabilities of the Enterprise Payment Switch

## Provenance
USPS OIG audit, read findings, methods and Appendix B from the official eleven-page PDF. Found through the dot draft. Technical scope is partly redacted in the public edition. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
Federal postal inspector general, reviewing USPS disaster-recovery capabilities and management corrective actions. Evidence includes interviews and reviewed test documentation/results; no direct-attendance claim should be inferred.

## Facts
- Management had not performed a full operational recovery test, but completed one between April 29 and May 6, 2009 during the audit. OIG verified corrective action and made no recommendation on that testing issue. Exact excerpt: "We verified management’s actions during the audit" (Corrective Action Taken, printed p.3).  As of test 2009-04-29 to 2009-05-06; report 2009-07-30. Original OIG audit verification, not merely a future management promise. ^f1
- Appendix B says the May 2009 full operational test passed the requirements after the audit prompted management to expedite testing. Exact excerpt: "The application passed the testing requirements." (AppendixB, Full Operational Recovery Testing, printed p.9).  As of May 2009. Original OIG report of test evidence; no measured failed test followed by successful retest established. ^f2
- The separate recommendation to create a comprehensive application disaster-recovery plan still required OIG concurrence before closure. Exact excerpt: "requires OIG concurrence before closure" (Printed p.3).  As of 2009-07-30. Original audit status; passing the test did not close planning deficiency. ^f3

## Views
- USPSOIG: Management could improve recovery by maintaining a comprehensive plan and fulfilling policy requirements; without addressing weaknesses it could not assure recovery after catastrophic disaster. (Conclusion, p.1; DisasterRecoveryPlan, p.2). ^v1

## Summary
The audit initially identified missing comprehensive recovery planning and absent full operational testing for the Enterprise Payment Switch. Testing was expedited and completed during fieldwork; the report says it passed requirements and OIG verified corrective action, so no recommendation remained on that issue. The planning recommendation remained separately open pending OIG concurrence. This is stronger evidence than a promised future fix, but it does not disclose quantitative restore times or proof of every redacted component. The methods say OIG reviewed strategy, architecture, test plans and results; they do not establish auditor attendance at each exercise.

The reported operational test occurred between April 29 and May 6, 2009 (printed p.3), and Appendix B says it passed the application’s test requirements (p.9). The report does not give a public restore-time distribution, recovery-point objective or repeated-trial denominator. Its separate planning recommendation still required OIG concurrence before closure. A completed exercise, verified corrective action on one finding and closure of all related weaknesses therefore have different evidentiary status. Some technical scope is redacted, and the audit does not establish present USPS readiness, malicious-backup resilience or auditor attendance at every test event.

## Key numbers
- Management had not performed a full operational recovery test, but completed one between April 29 and May 6, 2009 during the audit. OIG verified corrective action and made no recommendation on that testing issue. (Corrective Action Taken, printed p.3).
- Appendix B says the May 2009 full operational test passed the requirements after the audit prompted management to expedite testing. (AppendixB, Full Operational Recovery Testing, printed p.9).

## Methods and limits
- Documentation and policy review, interviews, and reviewed test plans/results, as stated on printed p.5. Technical scope is partly redacted. No current readiness or resilience to hostile backups was established. The audit does not say that OIG directly attended every test.
