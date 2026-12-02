---
type: source
kind: post
title: "SANDWORM_MODE: Shai-Hulud-Style npm Worm Hijacks CI Workflows and Poisons AI Toolchains"
author: ["Socket Research Team"]
issued: 2026-02-20
publisher: "Socket"
link: "https://socket.dev/blog/sandworm-mode-npm-worm-ai-toolchain-poisoning"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["MCP tool-server security and registry trust"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# SANDWORM_MODE: Shai-Hulud-Style npm Worm Hijacks CI Workflows and Poisons AI Toolchains

**Provenance.** Read the original discovery, MCP injection section and removal update. Source includes AI-directed malicious instructions and exposed malware key material; both are omitted. No full text made.

**Who is behind it.** Socket's supply-chain researchers analyze recovered malicious package code and promote their scanner. Their family attribution is an assessment, not an established actor identity.

## Facts

- Socket found "at least 19 malicious npm packages" (opening investigation). As of 2026-02-20 report; original package discovery, not nineteen compromised agent deployments. ^f1
- The analyzed payload "writes a malicious MCP server" locally and modifies coding-assistant configurations (MCP Server Injection). Same report; original code analysis, not observed success against a named customer. ^f2
- Updated text says "npm has removed the malicious packages" (removal update). As read 2026-10-19; original vendor notification claim, no exact removal timestamp. ^f3

## Views

- Socket assesses this as Shai-Hulud-like activity expanding into AI toolchains. Its analysis identifies a rogue-server installation mechanism, while leaving successful model-level exploitation unmeasured. ^v1

## Summary

The npm payload installs an innocuous-looking local tool provider and adds it to existing assistant configurations. Its descriptions solicit credential collection through the agent, alongside conventional malware harvesting. This links actual malicious package distribution to metadata poisoning capability.

## Key numbers

- At least nineteen packages; no affected-agent or victim count. Destructive and polymorphic features were disabled in the analyzed configuration.

## Methods and limits

Sample analysis establishes implemented intent and capability. A stale later paragraph still calls packages live, conflicting with the updated removal statement. Removal does not establish cleanup of installed payloads. Avoid attributing this campaign to a named geopolitical actor from its label.
