---
type: "source"
kind: "post"
title: "Chaos Engineering Upgraded"
author: ["Basiri, Ali","Hochstein, Lorin","Thosar, Abhijit","Rosenthal, Casey"]
issued: "2015-09-25"
publisher: "Netflix TechBlog"
link: "https://netflixtechblog.com/chaos-engineering-upgraded-878d341f15fa"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Incident-response exercises and verified corrective action"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Chaos Engineering Upgraded

**Provenance.** Read the original Netflix team post in its Medium-hosted edition, including its footnote. Helper download returned HTTP 403; browser text was readable.

**Who is behind it.** Netflix Chaos Team evaluating its own programme, without external validation.

## Facts

- Kong "only simulates killing an AWS Region" (footnote 1); the exercise really evacuates production traffic (Kong section and chart explanation). Original, September 2015. ^f1
- A Subscriber experiment found deviation when 30 ms cache latency affected half its traffic: "30ms latency was added to 50%" (Chaos Experiment). Subsequent experiments reportedly verified improvements. Original, September 2015. ^f2

## Views

- Netflix attributes limited impact during September 20's AWS disruption to repeated Kong exercises, while acknowledging a "brief availability blip" (Kong section). This is a company causal assessment, not a measured rehearsal effect. ^v1

## Summary

The post connects a real outage response with rehearsal and describes a concrete weakness discovered experimentally.

## Key numbers

- Subscriber: 30 ms latency, 50% affected traffic; no experiment count.

## Methods and limits

- No Netflix outage-duration series or comparator. [AWS's original incident account](https://aws.amazon.com/message/5467D2/), also read, documents DynamoDB and dependent-service failures; it does not establish every service in the region failed. The exercise chart's prose supplies no exact aggregate availability percentage.
