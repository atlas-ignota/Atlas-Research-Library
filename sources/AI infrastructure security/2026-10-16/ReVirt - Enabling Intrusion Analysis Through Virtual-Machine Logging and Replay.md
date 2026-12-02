---
type: "source"
kind: "paper"
title: "ReVirt: Enabling Intrusion Analysis Through Virtual-Machine Logging and Replay"
author: ["Dunlap, George W.","King, Samuel T.","Cinar, Sukru","Basrai, Murtaza A.","Chen, Peter M."]
issued: 2002-12
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/osdi-02/revirt-enabling-intrusion-analysis-through-virtual-machine-logging-and-replay"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# ReVirt: Enabling Intrusion Analysis Through Virtual-Machine Logging and Replay

## Provenance

Original source reached through the Escher scout draft dated 2026-10-16. This importer checked the selected quoted claims against the source; reading scope: Official USENIX metadata/BibTeX and original HTML selected abstract, TCB discussion, §§5.2–5.4, conclusion, acknowledgments.

[Read edition](https://www.usenix.org/legacy/events/osdi02/tech/full_papers/dunlap/dunlap_html/index.html). Other versions/routes of this work: [publisher / author copy](https://www.usenix.org/conference/osdi-02/revirt-enabling-intrusion-analysis-through-virtual-machine-logging-and-replay); [publisher / author copy](https://www.usenix.org/legacy/events/osdi02/tech/full_papers/dunlap/dunlap_html/index.html).

## Who is behind it

University of Michigan researchers evaluate their own prototype. NSF and Intel funded the work; King held an NDSEG fellowship.

## Facts

- A macrobenchmark with 15 million syscalls and 55,000 virtual interrupts replayed without deviation. Exact wording: "without any deviation" (§5.2). As of 2002; original source. ^f1
- After deliberately reintroducing a kernel race vulnerability, the authors replay the successful attack and subsequent guest-file modifications. Exact wording: "successfully replays the attack" (§5.4). As of 2002; original source. ^f2
- Logging overhead is at most 8% for the evaluated benchmarks, separate from virtualization overhead and checkpoint costs. Exact wording: "at most 8%" (§5.3). As of 2002; original source. ^f3

## Views

- Dunlap et al.: Argue moving capture below guest OS supports reconstruction after guest compromise and narrows attack interface to logger; acknowledge VMM and host remain trusted. Confidence not quantified. (Abstract and §3 TCB discussion). ^v1

## Summary

ReVirt records nondeterministic inputs below a guest operating system and replays execution for intrusion analysis. Its evaluation checks replay consistency on a macrobenchmark and deliberately reintroduces a guest kernel race vulnerability for an attack reconstruction. The measured logging overhead is separate from the cost of virtualization. The host OS and virtual-machine monitor remain trusted in the stated architecture. The paper’s Linux-era controlled trials are the evidence represented here.

## Key numbers

15 million syscalls/55,000 virtual interrupts in the consistency test (^f1); logging overhead at most 8% (^f3).

## Methods and limits

Linux 2.4.18 host/guest, UMLinux VMM. TCB discussion explicitly trusts VMM kernel module and host OS; does not protect compromise of these layers. Controlled macrobenchmark and deliberate intrusion test; selected passages verified, no full-session reading or artifact execution.
