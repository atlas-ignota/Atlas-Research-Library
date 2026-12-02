---
type: source
kind: post
title: "Google API keys keep working after you delete them"
author: ["Leon, Joe"]
issued: 2026-05-21
publisher: "Aikido Security"
link: "https://www.aikido.dev/blog/google-api-keys-deletion"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Google API keys keep working after you delete them

**Provenance.** Original measurement report found through PPC Land coverage; read the complete original article and its May 22 update, then fetched its text. The page's HTML title additionally says “long enough to be exploited.” Secondary coverage is the same study, not replication.

**Who is behind it.** Joe Leon reports Aikido Security's tests. Aikido sells application/cloud security and pentesting products; commercial incentives favor highlighting weaknesses. This is firsthand vendor research, with useful methods but no independent replication here. Its explanation of Google's routing is partly conjectural.

## Facts

- Ten deletion trials over two days, at 3–5 requests/second, observed a maximum of "nearly 23 minutes", minimum near eight, and median "around 16 minutes" (Measuring the revocation window / 23 minutes). As of May 2026 reporting; original measurements of deletion to last accepted authentication, not a service-account-token study. ^f1
- Five additional trials sent requests concurrently from three VM regions: "us-east1", "europe-west1", "asia-southeast1" (Regional differences). Same as-of date; original tests. Client VM region does not identify the authentication server. ^f2
- Additional credential checks reported "~1 minute" for new AQ-prefixed Gemini keys and "~5 seconds" for service-account keys (Other Google credentials). Same as-of date; original observations, with no trial counts or token-derivation tests stated for these checks. ^f3
- The May 22 update says Google reopened the disclosure as a "P0 bug" (opening update). Same date; the researcher's report of Google's response, not a directly read Google incident record. ^f4

## Views

- Leon recommends allowing 30 minutes after deleting a standard API key and monitoring usage; that buffer exceeds the sample maximum but is not an established worst-case guarantee. The report explicitly acknowledges that more intensive probing might find later successful requests. No calibrated confidence interval. ^v1

## Summary

This is the strongest small-sample empirical result found in this search. Aikido defines the endpoint as the last successful authentication after deletion, rather than the first failed request. That distinction matters because requests can alternate between success and failure while different authorization servers converge. The researchers continued until several minutes passed without a valid response and later performed spot checks.

The initial ten trials came from a US East Coast residential connection. Separate three-region experiments found different success rates, but cannot locate Google's validating servers. Comparative checks of service-account keys and a newer Gemini key format were much faster, without equivalent methodological detail. The article does not establish that a derived service-account access token dies when its parent key is deleted; Google's documentation says those tokens survive independently.

**Library interpretation:** the sample maximum is evidence of a minutes-long slow case for the tested standard API key, not a cloud-wide ceiling or a current measurement of every Gemini credential. The original article's update supersedes its earlier claim that Google would not fix the issue. As of this reading, no follow-up distribution or verified fix timing was found. Current [[Using Gemini API keys - Google AI for Developers]] distinguishes standard from service-account-bound authorization keys and changes which keys Gemini accepts. Keep the May measurement and October documentation separate.

## Key numbers

- n=10; 3–5 requests/second; near 8 / 16 / 23 minutes minimum / median / maximum (^f1).
- Additional regional experiment: n=5 keys, three concurrent client regions (^f2).
- Rough comparison only: AQ key ~1 minute; service-account key ~5 seconds (^f3).

## Methods and limits

No p95/p99, confidence interval, downloadable request-level dataset inspected, or coverage of all servers. Several minutes without success is a stopping rule, not proof of permanent global denial. The article says the main trials used Gemini-enabled keys and reports similar behavior for other APIs, without presenting equivalent per-API trial series. No live cloud experiment was run by this lane.
