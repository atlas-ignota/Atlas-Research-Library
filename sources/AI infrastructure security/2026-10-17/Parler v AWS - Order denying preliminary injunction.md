---
type: "source"
kind: "report"
title: "Parler LLC v. Amazon Web Services Inc. — Order Denying Motion for Preliminary Injunction (Document 34)"
author: ["Rothstein, Barbara Jacobs","U.S. District Court for the Western District of Washington"]
issued: "2021-01-21"
publisher: "U.S. District Court for the Western District of Washington"
link: "https://law.justia.com/cases/federal/district-courts/washington/wawdce/2:2021cv00031/294664/34/"
report-number: "2:21-cv-00031-BJR, Document 34"
tier: 1
bib: "page"
license: "U.S. federal judicial opinion"
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Hosted-service contract safeguards and civil enforcement"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Parler LLC v. Amazon Web Services Inc. — Order Denying Motion for Preliminary Injunction (Document 34)

**Provenance.** Original 14-page federal court order, found through the Parler docket and read in the court PDF hosted by Justia. The HTML and docket download helpers returned 403; the linked cases.justia.com PDF succeeded. Parler v AWS - Order denying preliminary injunction - Full text.

**Who is behind it.** Judge Barbara Jacobs Rothstein adjudicates interim relief in litigation between Parler and AWS. The order distinguishes party allegations, sworn declarations and the court's provisional conclusions. It is an authoritative ruling on the injunction, before discovery, rather than a final merits judgment.

## Facts

- The notice and actual stop are separate: AWS notified Parler on January 9; the announced deadline was "11:59PM PST" on January 10, 2021 (p.4, quoting the notice). The court records that "Parler went dark" during the night between January 10 and 11 (p.4), without an exact observed minute. Original court account of the litigated chronology; approximately one to two days' notice, and four to five calendar days after the January 6 riot, not a measured five-day response SLA. ^f1
- Parler sought a 30-day cure under CSA §7.2(b)(i); the court instead applied §7.2(b)(ii) and §6, including "immediately upon notice" (pp.8–9). Those provisions allowed suspension, or termination where suspension rights existed, for breach. As of January 21, 2021; original judicial interpretation of the agreement in this dispute. ^f2
- AWS's action preceded the requested judicial intervention. Parler filed on January 11, the hearing occurred January 14, and the injunction was denied January 21 (pp.5,14: "injunction is DENIED"). Original procedural record, 2021. ^f3
- The disposition expressly says the court is "not dismissing" the underlying claims (p.13). As of January 21, 2021; original ruling, not a final finding that every Amazon allegation was proved. ^f4

## Views

- Rothstein concludes that Parler had not demonstrated likely success on its contract, antitrust or tortious interference claims, and that forcing AWS to carry the abusive violent content did not favor the public interest (pp.9–13). The reasoning turns on the express immediate-suspension right, the evidentiary record and the preliminary-injunction standard; no quantified confidence is stated. ^v1

## Summary

Parler asked a federal court to restore AWS service after AWS had already suspended public availability. It alleged restraint of trade favoring Twitter, failure to honor a 30-day contractual cure period, and interference with business expectations. The judge denied interim relief. The contract discussion is unusually valuable because it tests the suspension clauses against a real whole-service disruption: a 30-day cure provision did not displace the adjacent immediate-termination provision when the separate suspension conditions were met.

The chronology is also carefully bounded. A January 9 notice proposed 11:59 p.m. Pacific on January 10; the opinion places the actual darkness somewhere in the January 10–11 night. It does not certify an exact observed stop time, a first recovery time, or complete deletion or cessation of all AWS resources. AWS's later congressional response clarifies that some resources and the agreement remained.

## Key numbers

- 30-day cure argument, contrasted with immediate suspension/termination clauses (pp.8–9).
- Notice January 9; planned cutoff January 10 at 11:59 p.m. PST; observed stop only to the night between January 10 and 11 (p.4).
- Complaint January 11, hearing January 14, denial January 21 (pp.5,14).

## Methods and limits

- Interim judicial assessment before discovery; distinguish disputed evidence from established procedure.
- No independent network telemetry or recovery observation. Do not infer a universal legal rule for different agreements, jurisdictions or workloads.
