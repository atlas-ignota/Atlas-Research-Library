---
type: "source"
kind: "post"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["On-device model recovery, reuse and protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "Google Photos' AI Models: The Secret Sauce That Can Be Stolen"
author: ["Mauvisseau, Mathis", "Guyomard, Victor"]
issued: "2025-03-31"
publisher: "Skyld"
link: "https://skyld.io/google-photos-model-extraction"
---

# Google Photos' AI Models: The Secret Sauce That Can Be Stolen

**Provenance.** Firsthand technical vendor post, read on its original page. Found through follow-up searches on mobile extraction. Publication date/byline come from page.

**Who is behind it.** Skyld sells model-protection products, giving it a commercial incentive to highlight extraction risks and market its remedy. The post includes technical details and example outputs, but no independent replication, app version or published complete extraction artifact was located.

## Facts

- The authors report "20 models intercepted" during decryption, "17 models embedded directly" in libnative.so, two assets and one application-file model (Findings Summary). Locations/counts are reported separately; uniqueness across them is not established. As of investigation reported March 2025; original vendor account. ^f1
- They describe intercepting decrypted models at runtime despite Android Keystore-managed keys (Models Stored Encrypted). The demonstrated issue is exposure of decrypted model content, not recovery of hardware-protected cryptographic keys. As of report; original claim. ^f2
- "All these models are directly deployable." (Exploring AI Model Applications). Figures 3–4 show reported recovered-model outputs for portrait segmentation and depth estimation. The post names MobileNet/ResNet/SwissNet-related tasks but supplies no model parameter counts or file sizes. This is claimed useful task-model execution, not a recovered Gemini Nano or full Magic Eraser system. ^f3
- Disclosure chronology lists "Dec 23, 2024 - Reported" and "Feb 6, 2025 - Reward Program decision" (Google disclosure timeline). These are distinct author-reported milestones; neither establishes a publicly verified remediation date. ^f4

## Views

- Skyld argues that encrypting assets at rest is insufficient if plaintext is exposed during inference. Its claim to protect runtime models is marketing without a security/performance evaluation on this page. ^v1

## Summary

Skyld reports recovering Google Photos vision models from several storage locations and runtime decryption. The static work locates TFLite signatures in compiled native code and parses FlatBuffer boundaries. The dynamic work captures decrypted models during app use. Keys can remain in Android Keystore while model plaintext becomes accessible to an instrumented process; those protection boundaries must not be conflated.

The post goes beyond a count of opaque blobs by naming tasks and showing segmentation and depth outputs attributed to recovered models. It does not document the app release, device/root prerequisites, complete scripts, evaluation data or quantitative inference agreement. Its suggestion that competitors could reproduce Magic Eraser is a forecast rather than an end-to-end replication demonstrated here.

The useful endpoint is a vendor's detailed firsthand claim of extracted, usable small vision models. The count of 20 dynamically captured models must not silently become 40 unique models by adding every listed location, and none is identified as a generative foundation model.

## Methods and limits

Read technical breakdown, findings, examples and disclosure timeline. No extraction reproduced. Output images are illustrative, without numerical validation of equivalence. Model sizes were not provided.

## Access restriction

plain "All rights reserved" and no reuse licence: footer states "All rights reserved." Full text unavailable under the library's reproduction rule.
