---
type: "source"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Malicious model artifacts and scanner coverage"]
found-by: "codex-1 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "PickleFuzzer: A Case Study in Fuzzing for Discrepancies Between Python Pickle Implementations"
author: ["Applegate, Justin","Kellas, Andreas"]
issued: "2026-05-14"
publisher: "arXiv"
arxiv: "2605.15084"
link: "http://arxiv.org/abs/2605.15084"
version: "v1"
license: "CC BY 4.0"
imported-from: "dot escher 2026-10-17/PickleFuzzer - Discrepancies Between Python Pickle Implementations.md"
---

# PickleFuzzer: A Case Study in Fuzzing for Discrepancies Between Python Pickle Implementations

## Provenance
Escher draft checked against original v1 evaluation/discussion and PDF Table I/Figure 2, visually inspected by the reading agent. Bibliography verified with bib; no specimens executed or issue trackers checked for current status.

## Who is behind it
Justin Applegate (Brigham Young University) and Andreas Kellas (Columbia University) evaluate their own fuzzer. No study funding declaration was identified. The reported bug bounty is supporting disclosure evidence, not an independent exhaustive test.

## Facts
- Three patched implementations come from CPython 3.13.0. In a 168-hour run, "All 13 discrepancies were found within the first 6 minutes"; a separate 12-hour larger-input run added one (§V-A/B). Original May 2026 experiment. ^f1
- A separate approximately 60-person-hour manual audit found "14 total discrepancies"; ten overlapped with the fuzz findings (§V-D). Original May 2026 comparison. Eighteen distinct findings is the calculated union, not the number discovered by fuzzing. ^f2
- Of fourteen fuzz findings, "four were security relevant" (§V-C). Figure 2 shows a parsing error and zero scanned/infected files, rather than a successful clean scan (PDF p.12). Original May 2026 demonstration; illustration Python 3.12.10 differs from benchmark 3.13.0. ^f3
- Table I marks six fuzz findings fixed and a seventh manual-only finding fixed; three of four fuzz security findings are fixed, one open (PDF p.8). The authors report a $750 accepted bounty, but the report remained "private at the time of publication" (§VI-C). Original publication-time statuses, May 2026. ^f4

## Views
- Applegate and Kellas argue differential fuzzing can expose scanner/runtime parser discrepancies. They acknowledge grammar-constrained generation and potentially shallow findings; these results do not establish exhaustive coverage (§V-D/VI). ^v1

## Summary
PickleFuzzer compares three implementations of the same serialization language. Divergent interpretation matters when a security scanner accepts, rejects or stops at different content from the eventual runtime. The initial campaign quickly finds thirteen discrepancy classes, and a larger-input campaign adds one. A blinded manual comparison supplies overlapping and additional findings, making the distinction between fuzz-only and combined discovery essential.

Four fuzz findings have security implications. The illustrative scanner output contains an error and zero files scanned; interpreting its zero infected count as a clean judgment would lose that operational state. Publication-time fix marks and the accepted bounty document a disclosure process, with no evidence here of current deployed scanner coverage. Grammar-based tests also leave malformed, large and framing cases outside the demonstrated scope.

## Key numbers
168-hour plus 12-hour campaigns; fourteen fuzz findings; fourteen manual findings with ten overlapping, hence eighteen distinct (§V). Four security-relevant fuzz findings; $750 bounty (§V-C/VI-C).

## Methods and limits
Patched CPython modules and grammar-constrained generation without runtime feedback. Figure/table alignment visually checked. No present remediation or deployment uptake verification; parser agreement does not establish classifier recall.
