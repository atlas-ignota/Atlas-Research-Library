---
type: source
kind: paper
title: "How Good is Your Data? Investigating the Quality of Data Generated During Security Incident Response Investigations"
author: ["Grispos, George", "Glisson, William Bradley", "Storer, Tim"]
issued: 2019-01-11
publisher: "arXiv"
link: "http://arxiv.org/abs/1901.03723"
arxiv: "1901.03723"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Incident report fields and coding reliability"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# How Good is Your Data? Security incident record completeness (Grispos, Glisson and Storer 2019)

**Provenance.** A conference paper (HICSS 2019, pp. 7156–7165 according to a university repository search result, not checked against the proceedings) posted to arXiv as 1901.03723. The arXiv PDF was retrieved with `fetch-source` and read in full in this session. The extracted text has no page markers, so locations below are section numbers. Found by a web search for completeness studies of incident-sharing schemas. `bib` failed with HTTP 429 twice, then verified the arXiv record (2019-01-11), which is used for the fields above. The conference version (HICSS 2019, pp. 7156–7165) is another version of the same work, known only from a search result.

**Who is behind it.** Security and forensics academics at the University of Nebraska at Omaha, Sam Houston State University and the University of Glasgow. The first author was embedded in the anonymised organisation for several months and collected the data himself (§3). No funding is stated. It is a single exploratory case study with no stake in any reporting format.

## Facts
- Setting: a single "Fortune 500 Financial organization" in the UK, studied "between May and August 2013". The researchers analysed documents, every record in the team's database and 15 semi-structured interviews (§3). ^f1
- The record template had "twenty-two (22) fields, divided into three parts" covering the reported date and time and duration, contact details for the handler, and investigation fields such as incident type, initial impact assessment, incident cause, cost, conclusion, lessons learned and preventive actions (§3.2). ^f2
- Completeness: "only one field, the 'Investigation Record' field, was considered complete in the one hundred and eighty-eight (188) investigation records" (§4.3). The free-text investigation log was the only field always filled in. ^f3
- Outcome and learning fields were the emptiest: "the 'Duration' and 'Cost of Incident' fields were only completed in thirteen percent (13%) of the investigation records. Moreover, fifty (50) investigation records (27%) contained information within the 'Post-Incident Lessons Learned' field, and only twenty-eight (28) records or fifteen percent (15%) provide information within the 'Preventive Actions' field" (§4.3). By contrast, "seven (7) out of the twenty-two (22) fields were completed in at least ninety-four percent (94%)" (§4.3). These were mostly administrative fields. ^f4
- Per Table 1 (§4.3), "Incident Cause" was filled in 68 of 188 records (36%) and "Initial Impact Assessment" in 97 (52%). "Incident Type" was filled in 145 (77%), and "Conclusion" in 54 (29%). ^f5
- Timing could rarely be reconstructed: "Sixty-two (62) of the incident records contain data concerning the total time to resolution; meaning that there were one-hundred and twenty-six (126) incidents that did not include enough information for this calculation" (§4.2). Only 52 records allowed response time to be computed (§4.2). ^f6
- Only one record was complete across all 22 fields. "one hundred and seventeen (117) records were missing seven to ten fields of information", and fourteen were missing eleven or more (§4.3). ^f7
- An ambiguous field produced inaccurate data. A second "Date" field had "no further guidance on the purpose", so it could hold the opening, discovery or first-mitigation date (§4.1). In nearly half the records, the handler contact fields named the person who reported the incident rather than the handler (§4.1). ^f8
- Consistency: dates were recorded "in the following formats: DD/MM/YY, DD/MM/YYYY, DD/MM, and MM/DD", and one kind of data-loss event carried six different "Incident Type" labels, because "no formal security incident response categorization taxonomy existed" (§§4.1, 4.4). ^f9
- Ten of the 15 interviewees reported problems getting timely data, including "short data retention times, and limited support from third-parties involved in the incident investigation" (§4.2). ^f10

## Views
- The authors conclude that the team's data "does not appear to help facilitate security threat intelligence, either during or after the closure of an investigation". They attribute the gaps to a team focused on eradication and recovery and to limited resources: interviewees named "time constraints, a lack of staff to run the entire process" (§§4.4, 5). Their confidence is exploratory, and they call for automated data capture and replication in other organisations (§5). ^v1

## Summary
This is one of the few measurements of field completion inside an incident-response team's own records, rather than in a regulator's database. Over 188 investigation records, the free-text investigation log was always filled in, and administrative and identity fields were nearly always filled in. The fields an investigator or analyst would need most were filled in least: cause in 36%, conclusion in 29%, lessons learned in 27%, preventive actions in 15%, and duration and cost in 13%. Response and resolution times could be computed for only about a third of records. Where fields were filled in, ambiguous labels (two "Date" fields, contact fields) and the lack of a controlled vocabulary for incident type produced inconsistent values. Interviews traced the gaps to workload and to a process aimed at closing incidents, not learning from them. Data that was collected (logs, emails, meeting notes) went into the free-text log, not into the structured fields.

For AI agent incident formats, this suggests that cause, timing and remediation fields completed by the operator at closure will often be empty. Fields need unambiguous definitions (which date: occurrence, discovery, first mitigation, stop), and timestamps that can be machine-captured beat handler-entered durations. This is Library inference, not the authors'.

## Key numbers
- 188 records, 22 fields, 15 interviews; May–August 2013 (§§3, 4; ^f1–f2).
- One field complete in all records; seven fields at least 94% complete (§4.3; ^f3–f4).
- Duration and cost 13%; preventive actions 15%; lessons learned 27%; conclusion 29%; cause 36% (Table 1; ^f4–f5).
- Total resolution time computable for 62 of 188 records, response time for 52 (§4.2; ^f6).
- One of 188 records complete on all 22 fields (§4.3; ^f7).

## Methods and limits
- A single organisation, a single 2013 snapshot and an internal template with no regulatory force. "Complete" means only that something was visible in the field, regardless of accuracy (§4.3).
- The researcher was embedded in the organisation and was the sole data collector; the interview instrument was validated once (§3).
- No comparison with a different template or with automated capture, so the causes of the gaps are inferred from interviews.
