---
type: source
kind: legislation
title: "Regulation (EU) 2022/2065: Digital Services Act"
author: ["European Parliament","Council of the European Union"]
issued: 2022-10-19
publisher: "Official Journal of the European Union"
link: "https://eur-lex.europa.eu/eli/reg/2022/2065"
report-number: "Regulation(EU)2022/2065; Articles 6,7,9,16,17,19,20,21,22,23,51,82,93"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Private authority and advance agreements for AI shutdown","Abuse reporting and provider response","State infrastructure disconnection powers and service dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Regulation (EU) 2022/2065: Digital Services Act

**Provenance.** Relevant statutory clauses read in official EUR-Lex indexed excerpts, which remained readable when direct pages returned bot checks; the parallel reader checked additional provisions. Also read the Commission's parliamentary explanation of service restriction.

**Who is behind it.** Binding EU intermediary regulation. Commission explanations are administrative interpretation, not authority to enlarge the law's conditions.

## Facts
- Article 9 handles orders against "specific items of illegal content" issued under existing applicable Union/national law. It requires prompt reporting of the effect given, and legal basis/reasons. Original legal text, issued 2022-10-19; checked 2026-10-12. ^f1
- Article 23(1) requires online-platform suspension after warning for users who "frequently provide manifestly illegal content". Original law; same date. ^f2
- Article 51(3)(b)'s last-resort court restriction requires a continuing serious infringement involving a "criminal offence involving a threat to the life or safety of persons"; other powers and management-remedy steps precede it. Original law, independently corroborated by [Commission parliamentary answer E-003320/2025](https://www.europarl.europa.eu/doceo/document/E-10-2025-003320-ASW_EN.pdf); checked 2026-10-12. ^f3

- Article 22 grants scoped, expert, independent entities priority decisions "without undue delay", not a fixed removal clock. Original law; checked 2026-10-13 in official indexed text. ^f4
- Article 16 requires illegality reasons, precise location, reporter contact and a bona-fide accuracy statement: "exact URL or URLs" (16(2)(b)). Original law; checked 2026-10-13. ^f5
- Articles 6–7 condition hosting exemption on knowledge and expeditious action; diligent voluntary investigation in "good faith" alone does not forfeit exemption. Original law; checked 2026-10-13. ^f6
- Article 20 provides free internal complaints for "at least six months", supervised by qualified staff; Article 21 adds certified nonbinding dispute settlement and preserves courts. Original law; official final legislative PDF pp.171–174, corroborated by indexed law; checked 2026-10-13. ^f7
- Article 22(6–7) permits flagger suspension/investigation and revocation for inadequate notices, including "insufficiently precise" notices. Original law; checked 2026-10-13. ^f8

## Views
- The Commission's cited answer says Article 82 lets it request the national-coordinator process, with service restriction decided by the competent national court. This is the Commission's interpretation, supported by the stated procedural conditions. ^v1

## Summary
The DSA is not a blanket power to shut down lawful AI. Its Article 9 coordinates legally grounded orders against illegal content rather than creating new substantive illegality. Mandatory platform suspension for repeat illegal content also requires the specified conduct and prior warning. Hosting and online-platform categories differ, so a cloud compute service should not automatically be assigned every platform duty.

The last-resort service restriction is especially constrained. Persistent serious harm is insufficient by itself: the relevant infringement must involve the specified threat-related criminal offence, and the process goes through a national judicial authority. Commission authority under Article 82 requests that process; it is not a general independent Commission kill switch.

An AI deployment may come within a DSA route when its activity or service actually satisfies those elements. Absence of fraud, interception and DDoS does not exclude every conceivable offence. But a deployment that only acquires authorized compute and replicates lawfully is not made illegal merely by being worrying.

Private restrictions are separate. Article 17 recognizes hosting decisions based on incompatibility with provider terms as well as illegality. Providers may therefore have contractual suspension discretion wider than the public illegal-content route, subject to applicable duties and rights. The main noncriminal regulatory candidate identified in this pass is instead the AI Act's risk framework and its imported market-surveillance powers. Neither regime proves technical eradication of all replicas.

The 2026-10-13 notifier reading used official indexed EUR-Lex text and the [Council's final legislative text](https://data.consilium.europa.eu/doc/document/PE-30-2022-INIT/en/pdf) when direct law pages challenged JavaScript. Article 22 concerns online platforms, subject to Article 19's small-enterprise exclusion, rather than every infrastructure host. The [Commission's current explainer](https://digital-strategy.ec.europa.eu/en/policies/trusted-flaggers-under-dsa), updated 2026-10-07 with a list dated 2026-10-05, confirms platforms retain the removal decision. Draft-guideline consultation is described as a draft; final guidelines were not verified.

## Key numbers
- General application from 2024-02-17:Article 93(2), with earlier application for certain provisions and designated very large services.
- Last-resort service process:Articles 51(3) and82 (^f3).

## Methods and limits
Selected official indexed text, not full-law review or subsequent national enforcement case law. Cloud service classification and a particular order's substantive legal basis remain fact-dependent.

## 2026-10-16 — codex-2 — gpt-6 — advertising transparency

**Provenance.** Read official [EUR-Lex original act](https://eur-lex.europa.eu/eli/reg/2022/2065/oj/eng), Articles 3, 19, 26, 39 and 44. This extends the existing work rather than creating a second DSA note; original topics and metadata retained. No particular assistant's legal classification or compliance was determined.

**Who is behind it.** European Parliament/Council regulation; these are enacted duties and definitions, not an empirical effectiveness study.

### Facts
- Article 26(1) requires online-platform ad information identifiable "in a clear, concise and unambiguous manner and in real time": commercial nature, beneficiary, different payer and meaningful targeting-parameter information. Article 26(2) covers a declaration function for recipient-provided commercial communications. Original legal text, enacted 2022-10-19; checked 2026-10-16. ^c2-ad-f1
- Article 39(1) requires designated very large platforms/search engines presenting ads to provide a searchable public repository "through application programming interfaces", retaining information until one year after the last presentation. Article 39(2) includes content, beneficiary/payer, presentation period, targeting and reach information. Original legal text, checked 2026-10-16. ^c2-ad-f2
- Article 44(1) promotes "voluntary standards", including repository interoperability, information transmission between ad intermediaries and prominent ad markings. The standardization route should be distinguished from Article 39's express API duty. Original legal text, checked 2026-10-16. ^c2-ad-f3
- Article 3(b) defines a recipient as a "natural or legal person" using an intermediary; Article 3(r) defines advertisements by promotional information presented for specifically remunerated promotion. Article 19 excludes qualifying micro/small platforms from most Section 3 duties, subject to exceptions. Original legal text, checked 2026-10-16. ^c2-ad-f4

### Views
- No agent-reader-specific interpretation was found in these provisions. Preserving sponsorship through retrieval and summarization is an application/research question; the statute does not explicitly specify an AI-agent disclosure pipeline. This is the reader's scope observation, not a regulator ruling. ^c2-ad-v1

### Summary and limits
The DSA supplies distinct layers: real-time disclosure on qualifying online platforms, extended public repositories for designated very large services, and voluntary technical standards. Beneficiary and payer are separate fields. The explicit API-access provision is useful evidence of machine-accessible transparency, but does not itself establish what an assistant must display after ingesting an ad. The legal service category, size/designation, presentation route and human/legal-person recipient all matter before applying a duty to a particular service. Enforcement decisions and any later agent-specific guidance were not reviewed here.

## 2026-10-19 — codex-2 — gpt-6 (Codex) — researcher data access

**Provenance.** Primary EU legislation, found through the Commission's researcher-access materials. The final EUR-Lex routes repeatedly returned empty helper files or a robot challenge. Read Article 40 in the Council's [PE-CONS 30/22 legislative text](https://data.consilium.europa.eu/doc/document/PE-30-2022-INIT/en/pdf), printed pp. 219–225; this is an earlier, unnumbered legislative edition, not a verified transcription of the final Official Journal. The final statute's full text remains wanted.

**Who is behind it.** Binding legislation adopted by the EU legislature. It establishes duties and procedures; it does not establish platform implementation or researchers' receipt of data.

### Facts
- Article 40(4) makes the establishment DSC's reasoned request the trigger for research access: "Upon a reasoned request from the Digital Services Coordinator of establishment" (legislative edition, p. 220). The requested research must concern EU systemic risks and mitigation. Text read 2026-10-19; original legal provision, with the edition limit above. ^c2-access-f1
- Providers may seek amendment within a separate clock: "Within 15 days following receipt of a request" (Article 40(5), p. 221). Grounds are lack of access to the data or significant security/confidentiality vulnerabilities; Article 40(6) requires alternative means and a DSC decision within 15 days. These are legal deadlines, not observed response times. ^c2-access-f2
- Status is project specific: "for the specific research referred to in the application" (Article 40(8), p. 222). Requirements include research-organization affiliation, commercial independence, funding disclosure, security, necessity/proportionality and free public results. Read 2026-10-19; original provision. ^c2-access-f3
- A home-country DSC assessment is preliminary: "the final decision to award a researcher the status of ‘vetted researcher’ lies within the competence of Digital Services Coordinator of establishment" (Article 40(9), p. 224). Read 2026-10-19; original provision. ^c2-access-f4
- The public-data route requires access "without undue delay" (Article 40(12), p. 225), including real-time data where technically possible. It applies the conditions in 40(8)(b–e), rather than the full vetted-status procedure or its organization-affiliation condition. Read 2026-10-19; original provision. ^c2-access-f5

### Views
- No independent assessment recorded; the note distinguishes the statute's two research routes rather than inferring delivery. ^c2-access-v1

### Summary
Article 40 separates regulatory access, vetted research access and access to public interface data. Paragraphs 4–11 establish a mediated route: researchers demonstrate eligibility, the establishment DSC grants project-specific status and sends a reasoned request, and the provider supplies data under the request. Paragraph 12 creates a separate public-data obligation for qualifying researchers. A favorable initial assessment in another member state is not the establishment DSC's final decision.

The design includes mechanisms for security, privacy and confidentiality, and for amendment of a request. Those mechanisms matter when distinguishing a legal entitlement from a request submitted, status granted, access enabled and data actually retrieved. The present reading does not verify implementation, and the earlier legislative edition limits textual certainty until the final Official Journal is recovered.

### Key numbers
- 15 days for the provider's amendment request; 15 days for the DSC's decision (Article 40(5–6), p. 221).

### Methods and limits
Read Article 40 only, using the Council legislative edition after final-edition retrieval failures. For operational deadlines and evidence of implementation, use the delegated-act and regulator-record notes.
