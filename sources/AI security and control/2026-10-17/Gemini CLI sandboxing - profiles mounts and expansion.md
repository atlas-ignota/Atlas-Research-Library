---
type: "source"
kind: "webpage"
title: "Sandboxing in Gemini CLI"
author: ["Google","Gemini CLI contributors"]
publisher: "Gemini CLI documentation"
link: "https://geminicli.com/docs/cli/sandbox/"
license: "Apache-2.0 (repository documentation)"
tier: 1
accessed: "2026-10-17"
areas: ["AI security and control"]
topics: ["Agent permission review and enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Sandboxing in Gemini CLI

**Provenance.** Official undated guide and matching repository Markdown read in full through fetch-source; repository LICENSE is Apache-2.0. Gemini CLI sandboxing - profiles mounts and expansion - Full text preserves this snapshot. Related configuration/YOLO semantics are added to [[Gemini CLI policy engine - deny rules and persistent approvals]].

**Who is behind it.** Google's open-source project's documentation; stated isolation properties are not comparative escape measurements.

## Facts

- On macOS the default permissive-open profile confines writes to the project but allows "broad file reads and network access" (Sandboxing methods, Seatbelt). As of October 17, 2026; original documentation. ^f1
- Docker/Podman bind-mount the project at its host absolute path, allowing the agent to read and modify those files (Container-based). The guide describes tool sandboxing separately from relaunching the entire CLI. Quote: "instead of sandboxing the entire Gemini CLI process" (Tool sandboxing). Same date/provenance. ^f2
- Expansions are approved for a specific command run. External SANDBOX_MOUNTS default to read-only when mount options are omitted (Sandbox expansion/Including files). Quote: "defaults to ro (read-only)". Same date/provenance. ^f3
- The guide also offers explicit gVisor/runsc and experimental LXC/LXD modes; its nested-container recipe shares the host Docker socket (Sandboxing methods/Running inside a Docker container). Quote: "share the host's Docker socket". Same date/provenance. ^f4

## Views

- Google calls runsc its strongest available isolation and recommends the most restrictive usable profile; these are qualitative assessments (gVisor/Security notes). ^v1

## Summary

The common sandbox label covers different scopes. Seatbelt's default protects host writes more than confidentiality. Container modes expose the mounted project; they do not make that data immutable or restore it after deletion. Tool-level and whole-process modes also have different coverage. The guide's broad statement that only the project is available should be read alongside its explicit macOS broad-read profile and additional-mount mechanism.

## Key numbers

- No measured containment rate. Access date identifies a rolling documentation snapshot, not an installed client version.

## Methods and limits

- Not a test of the July 2025 Windows incident or a controlled VM/account comparison. Provider choice, mounts, credentials and approved expansion determine actual reach.
