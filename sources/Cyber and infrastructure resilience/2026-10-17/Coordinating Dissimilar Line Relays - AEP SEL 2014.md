---
type: "source"
kind: "paper"
title: "Coordinating dissimilar line relays in a communications-assisted scheme"
author: ["Tucker, William","Burich, Andrew","Thompson, Michael","Anne, RadhaKiranMaye","Vasudevan, Sneha"]
issued: "2014"
publisher: "2014 67th Annual Conference for Protective Relay Engineers"
link: "https://doi.org/10.1109/CPRE.2014.6798998"
doi: "10.1109/cpre.2014.6798998"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Coordinating Dissimilar Line Relays in a Communications-Assisted Scheme

## Provenance
2014 IEEE conference paper, title/authors/date checked by DOI helper. Read scheme explanations and selected AEP applications from the [author/vendor-hosted paper](https://cdn.selinc.com/assets/Literature/Publications/Technical%20Papers/6624_CoordinatingDissimilar_SV_20140331_Web.pdf). Same work as the conference DOI. No full text made: the cover says "Permission from IEEE must be obtained for all other uses", including redistribution to servers/lists.

## Who is behind it
William Tucker is an AEP protection engineer; coauthors work at SEL. Relevant practical protection expertise, with a supplier interest in its relays. The paper expressly distinguishes its authors' recommendations from official AEP policy. It presents engineering/application studies, not an incident census or a malicious-channel trial.

## Facts
- In DCB, channel failure can permit "overtripping for external faults" because an expected blocking signal is absent (§III.A, p.4). Original scheme explanation, 2014, read 2026-10-17. Loss of this channel therefore need not stop an internal-fault trip; its risk can be an unwanted external-fault trip. ^f1
- In POTT, an internal fault with the channel unavailable must instead be cleared by an applicable underreaching instantaneous element or overreaching time-delayed backup (§III.B, p.4). Exact textual anchor: "underreaching". Original engineering explanation, 2014; high-speed full-line coverage and any trip at all are different endpoints. ^f2
- The paper discusses PLC, microwave audio-tone and fibre-multiplexer channels in AEP applications (pp.2, 11–13). Exact media fragment: "microwave". Original application descriptions, 2014; different physical media do not eliminate relay-element coordination requirements. ^f3

## Views
- The authors argue that remote tripping/blocking elements must coordinate in reach, pickup and timing across dissimilar relay types and even firmware versions (§§III–IV). For hybrid POTT, reverse-blocking and echo logic add dependencies beyond the simple permission bit. Confidence is engineering judgment illustrated by applications, without a statistical estimate. ^v1

## Summary
The paper explains why the consequence of losing a communications channel depends on the protection logic using it. DCB favors dependability for internal faults: absent a received block, a local forward overreaching element can trip. That same design can overtrip for external faults when the block is lost or arrives late. Traditional POTT requires a local fault indication and a received permission. Loss of permission removes the pilot-assisted path, leaving local instantaneous coverage where it reaches the fault or slower backup elsewhere.

Hybrid POTT adds reverse-fault blocking, echo and weak-infeed functions. Their interactions make a received binary signal insufficient to explain the complete scheme. A channel can remain technically healthy while settings or terminal behavior cause a permission or block to be wrong for the operating condition.

The AEP applications illustrate these issues across practical media, including microwave, PLC and multiplexed fibre. The authors show how relay characteristics and changes between firmware versions affect coordination. These are application examples and recommendations; the paper is not evidence that the described media were remotely compromised or that a digital attacker can bypass every independent local element.

The source supplies a necessary classification before reviewing channel independence. Record which function receives the signal, what local supervision remains, and which independent backup clears each fault location. A single label such as communications failure would collapse false-trip exposure, lost high-speed coverage and total failure to clear.

## Key numbers
- No numerical failure rate or population coverage adopted. The work's timing/settings examples are application-specific.

## Methods and limits
Engineering synthesis and utility applications; selected sections read, not all calculations independently replicated. No actual malicious manipulation demonstrated. Distinct from [[Mixing Relay Technologies in Directional Comparison Blocking Schemes]], which addresses a different work and event.
