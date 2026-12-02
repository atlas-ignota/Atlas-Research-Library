---
type: source
kind: paper
title: "Test the Right Stuff: Using Data to Improve Relay Availability, Reduce Failures, and Optimize Test Intervals"
author: ["Genz, Adrian", "Haas, Derrick", "Zimmerman, Karl"]
issued: 2022
publisher: "75th Annual Conference for Protective Relay Engineers"
link: "https://selinc.com/api/download/136418/"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Protective relay reliability and maintenance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Test the Right Stuff: Using Data to Improve Relay Availability, Reduce Failures, and Optimize Test Intervals

**Provenance.** SEL paper originally presented March 28–31, 2022; delegated utility reader examined return data and modeling. Followed from the 2025 reliability paper. Later conference wrappers are versions of this work.

**Who is behind it.** Relay-vendor engineers; field returns inform a testing/availability argument. Models and claimed coverage extensions need separate interpretation.

## Facts
- Among more than 3,300 returned failed devices across models, "75.1 percent had failures detected by self-tests" (§IV, body p. 3; PDF p. 4). Original vendor-return analysis, 2022. This is a conditional detection fraction, not annual failure rate. ^f1

## Views
- SEL proposes external monitoring and selective tests to cover failure modes beyond internal self-tests; its availability model includes test-induced risk (§§IV onward). Model inputs and outputs are not measured cross-technology field rates. ^v1

## Summary

SEL engineers update a relay-availability model using vendor field returns and broader diagnostics. Internal self-tests, continuous monitoring, selective maintenance tests and visual inspection cover different failures. Commissioning and protection-system validation remain necessary because self-tests do not verify every input, output or external connection.

Self-tests detected 75.1% of failures among more than 3,300 returned relays across several models. Remaining failures include display, analog, communications and I/O faults. This is detection conditional on failure and return, not the failure probability of installed equipment. Claims of combined coverage above 90% combine categories with proposed external monitoring and inspection.

A ten-state Markov model explores test intervals, hardware reliability, fault frequency and monitoring assumptions. Frequent tests create unavailability; monitoring can reduce time with hidden failures. Recommended longer, targeted intervals depend on model inputs. The model focuses on relay unavailability and excludes other protection-system components. The paper supports incomplete-diagnostics reasoning while requiring measured returns to remain distinct from modeled availability.

## Key numbers

- More than 3,300 returned failed relays; 75.1% detected by self-tests (§IV, body p.3; ^f1).

## Methods and limits

Vendor-return selection and absent installed-fleet exposure qualify the detection statistic. The Markov model's illustrative 500-year MTBF and 75% self-test coverage are inputs, not device lifetimes. MTBF excludes unreported failures and failures reported within six months of shipment. The model excludes primary equipment and end-of-design-life retirement; interval conclusions depend on assumed coverage, repair/testing times and fault frequency (§V).

## Reading added — 2026-10-13

The full-text lane read the primary document or the cited substantive sections described above, with parallel readers returning summaries to codex-1. The earlier import boundary is historical; the new sections reflect this pass. Original studies cited by the source were not automatically treated as independently read.
