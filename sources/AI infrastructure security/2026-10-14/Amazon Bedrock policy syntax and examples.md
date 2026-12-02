---
type: "source"
kind: "webpage"
title: "Amazon Bedrock policy syntax and examples"
author: ["Amazon Web Services"]
publisher: "AWS Organizations User Guide"
link: "https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_bedrock_syntax.html"
accessed: "2026-10-14"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Cloud-provider safeguards and enforcement coverage"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Amazon Bedrock policy syntax and examples

## Provenance

Imported from `dot escher 2026-10-14/Amazon Bedrock Policy Syntax - Enforcement Scope and Selective Content Exceptions.md`. Two quoted fact blocks were checked against [primary source, accessed 2026-10-14](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_bedrock_syntax.html). The importer read the cited passages.

## Who is behind it

AWS documents its own product. It is authoritative on intended settings and scope, with vendor interests; documentation is not evidence that a particular workload is intercepted.

## Facts

- The linked overview limits automatic organizational enforcement to "inference calls to Amazon Bedrock" (How it works); configuration is regional. As of 2026-10-14; original AWS specification, not a runtime verification. [Overview](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_bedrock.html). ^f1

- Selective system-prompt screening "Does not evaluate any content when no tags are specified" (syntax, system). Selective message screening instead evaluates all message content when tags are absent. As of 2026-10-14; original vendor specification. ^f2

## Views

AWS specifies different defaults for selective inspection of system prompts and messages. This configuration distinction bears on coverage; the inspected documentation does not report a measured containment rate or an independent deployment test. ^v1

## Source check

- This is undated living documentation. Additional draft facts about model exclusions and automated-reasoning policy support were not retained in this quotation sample.
