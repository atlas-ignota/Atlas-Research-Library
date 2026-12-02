---
type: "source"
kind: "webpage"
title: "Clarifying Lawful Overseas Use of Data (CLOUD) Act"
author: ["Amazon Web Services"]
publisher: "Amazon Web Services"
link: "https://aws.amazon.com/compliance/cloud-act/"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Compulsory evidence for incident investigations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Clarifying Lawful Overseas Use of Data (CLOUD) Act
**Provenance.** Current official CLOUD Act page, read for the overview and technical-measures FAQ. It has no issue date; some statistics expressly say June 2025. Found through a query about provider access to encrypted evidence.

**Who is behind it.** AWS sells infrastructure and seeks customer confidence about government access. Its product/legal claims are primary provider statements, not an independently verified legal opinion or forensic result.

## Facts
- AWS says: "We can only respond to legal requests for data where we have the technical ability to do so." (overview/technical-measures FAQ). As of access October 15, 2026; original provider statement. ^f1
- The technical FAQ describes Nitro hardware/software and contractual controls intended to exclude operator access during EC2 processing. Quote: "zero operator access". Same as-of; original vendor architectural claim, not a confidential-GPU-specific preservation guarantee. ^f2

## Views
- AWS argues that law and technical measures jointly protect customer content; external/customer key controls can limit access. This page does not say a lawful order creates a technical bypass. ^v1

## Summary
AWS makes a direct capability qualification to its government-request response: it can produce data only where it has the technical ability. The page associates that qualification with encryption and infrastructure designed to prevent operator access. This is useful evidence that ordinary disclosure obligations should not be read as a provider promise of universal plaintext access.

The same page describes enterprise redirection and legal protections. Its aggregate disclosure statistics have a narrow denominator—enterprise/government content stored outside the US disclosed to the US government—and are not evidence that AWS never provides customer data. More importantly for this item, no inspected passage describes how a legal hold affects encrypted live memory, per-machine ephemeral keys, attestation state or customer external-key services. There is no worked confidential-workload preservation example or readable-state export outcome.

The right inference is therefore limited: the provider publicly recognizes technical access limits. One must still establish which exact service, encryption layer, stored objects and keys are at issue before predicting whether a demand will yield usable evidence.

## Key numbers
- None used: the page's June 2025 aggregate disclosure counts are not decryption-success measures.

## Methods and limits
Provider policy and product claims, no adjudicated case. Nitro generally is not equivalent to every confidential GPU configuration.
