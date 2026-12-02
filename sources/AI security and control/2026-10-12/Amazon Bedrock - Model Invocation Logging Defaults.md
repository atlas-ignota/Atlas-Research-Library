---
type: source
kind: webpage
title: "Monitor model invocation using CloudWatch Logs and Amazon S3"
author: ["Amazon Web Services"]
publisher: "Amazon Bedrock User Guide"
link: "https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html"
accessed: 2026-10-12
tier: 2
areas: ["AI security and control"]
topics: ["Agent runtime checkpointing and forensic reconstruction","Retention and access to AI agent incident evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Monitor model invocation using CloudWatch Logs and Amazon S3

**Provenance.** Read default, endpoint, destination and log-schema sections on 2026-10-12; found through official AWS searches.

**Who is behind it.** Cloud provider documenting customer-configured logging; no independent capture audit.

## Facts

- "Model invocation logging is disabled by default" (opening). When enabled, supported requests can log full input/output and metadata to customer-account S3/CloudWatch. As of access; original. ^f1
- Coverage is "only supported for calls made through the `bedrock-runtime` endpoint"; `bedrock-mantle` calls are excluded (opening Note). Same date; original. ^f2
- Schema includes request/model/time/region and IAM principal; inline input/output bodies cap at 100 KB, larger/binary objects go to S3 ("identity.arn" and Logging destinations). Same date; original. ^f3
- The CloudWatch destination's separate default is storage "indefinitely" until a configured expiry or deletion (Change log data retention). As of access; original [CloudWatch Logs documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html), read directly; this does not enable Bedrock capture. ^f4

## Views

- AWS offers the records for querying/analysis; it supplies no incident reconstruction success rate. ^v1

## Summary

Bedrock's customer invocation logging is an optional capture path. The opening also says enabled logs are stored until logging configuration is deleted. This reading did not establish a forensic retention guarantee across deletion, storage lifecycle and every endpoint. The documented schema is useful because it joins content with execution identity, rather than storing only a prompt/answer pair.

**Library inference.** An account's ordinary service use should not be assumed to produce a retrievable content history. A readiness check needs to identify the inference endpoint, selected modalities, destination and access permissions for each relevant workload. A setting that works for one route can leave another route unobserved.

Investigators should also distinguish an inline log entry from the large objects it references. Preserving only the event stream could lose the artifacts needed to explain an image, document or large response. A review should establish whether referenced objects survive and whether an independent reader can resolve them.

Customer logging and provider safety retention are separate layers. The fact that one is disabled does not establish that the other is absent, particularly for designated models; compare [[Anthropic Covered Models - Retention and Review]].

A useful acceptance exercise would generate known benign invocations through every deployed route and verify the recovered identity, content and external references after the expected review delay. That workflow is proposed here, not measured by AWS's documentation.

## Key numbers

- 100 KB inline JSON threshold (^f3).

## Methods and limits

Official configuration/schema snapshot; no live AWS test or retention contract.
