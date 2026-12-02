---
type: "source"
kind: "standard"
title: "Code of Practice on Transparency of AI-Generated Content"
author: ["Bontcheva, Kalina","Pedreschi, Dino","Riess, Christian","Bechmann, Anja","De Gregorio, Giovanni","Botan, Madalina"]
issued: "2026-06-10"
publisher: "European Commission, AI Office"
link: "https://digital-strategy.ec.europa.eu/en/policies/code-practice-ai-generated-content"
accessed: "2026-10-18"
license: "CC BY 4.0 under the Commission website reuse notice, absent an individual contrary notice"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Content provenance standards, deployment and limits"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Code of Practice on Transparency of AI-Generated Content

**Provenance.** Final English code, linked from the Commission's policy page and its 10 June publication notice. Read the helper's actual 38-page PDF extraction, especially pp. 5–22 and 29–38; not either earlier draft. The official landing page and FAQ are other presentations of this code, not separate technical evidence.

**Who is behind it.** The six named authors are the independent working-group chairs and vice-chairs; the AI Office facilitated a process involving industry, academia, civil society and Member States. This is a regulator-facilitated negotiated compliance instrument, not an independent test of providers. No source-specific funding declaration was found in the examined text.

## Facts

- The code expressly says adherence "does not constitute conclusive evidence of compliance" (Section 1 objectives, p. 5). As of final publication 2026-06-10; original instrument. Signing, implementing a measure and demonstrating compliance are different events. ^f1
- The default for audio, images, video and containerised text is "at least two layers of machine-readable marking" while no single technique meets the four quality requirements (Measure 1.1, p. 8). Signed metadata and imperceptible watermarking are specified in Sub-measures 1.1.1–1.1.2, p. 9; equivalent techniques may be justified by verifiable performance. Same as-of; original commitments, not a statutory mandate to use a named standard. ^f2
- For free-form text, a single watermark layer is accepted; "For free-form text longer than 200 tokens, watermarking still needs to be applied" (Sub-measure 1.1.2, p. 9; single-layer provision p. 8). Same as-of; original commitment, with the very-short-text exception and lower reliability of shorter passages retained. ^f3
- Detection is normally free; the text requires "free access to their detection solution, without any restriction on the volume of requests" for listed regulators, researchers, media and other public-interest expert users (Sub-measure 2.1.1, p. 13). Free-form-text watermark detection may be restricted to verified experts when reliability/robustness is lower (2.1.2, p. 13). Same as-of; commitments, not evidence access has actually been granted. ^f4
- Signatories commit to a watermark-detection interoperability solution "by 2 February 2027" (Measure 3.4(c), p. 19), through a shared access method, signpost, consortium detector or comparable solution. Same as-of; code implementation milestone, distinct from both the statutory August date and the December legacy-system grace period. ^f5
- Signatories must test before placement and regularly thereafter, and meanwhile "test and report on the performances of their solution according to internal benchmarks and industry best practices" until recognised methods emerge (Measure 4.2, p. 21). Independent expert involvement is optional. Same as-of; testing/reporting commitment, no published evaluation result in this document. ^f6
- Deployers may use the EU icon or an equivalent compliant label; placement must permit "immediate recognition by natural persons without requiring user (inter)action or sustained attention" (Measure 1.2.1(a), p. 31). Audio-only disclosure starts with an audible disclaimer (p. 30); creative works have a separate regime (p. 35). Same as-of; original labelling commitments. ^f7

## Views

- The authors argue that, for most online content, no single technique currently supplies effectiveness, interoperability, robustness and reliability together; their layered approach combines mechanisms with different failure modes (recital b, pp. 5–6). This is the code's assessment of the state of the art, not measured universal robustness. ^v1
- The code treats understanding by viewers as part of effectiveness, and acknowledges that "There is no quantitative evaluation metric linked to this Measure" (3.1, p. 17). Reliability and robustness instead require measurements across content and processing/attack conditions (3.2–3.3, pp. 17–18). It supplies a framework rather than a single numerical pass threshold. ^v2

## Summary

The final code makes the legal marking obligation operational through four provider commitments: mark synthetic output, provide detection, satisfy four quality requirements, and maintain testing and compliance processes. A second section covers deployers' visible or audible disclosure of deepfakes and specified public-interest text. It distinguishes mandatory measures within the chosen code pathway from optional measures, using will, encouraged and may as defined on p. 7. The underlying statutory obligations remain binding whether or not a provider signs.

For exportable media and containerised text, the baseline is digitally signed metadata plus an imperceptible watermark while a single technique cannot meet all requirements. Free-form text is treated separately because it cannot carry metadata. The code permits equivalent alternative techniques supported by verifiable performance. Fingerprinting/logging and forensic detection supplement the baseline; neither should be mistaken for a demonstrated replacement. Input metadata preservation is a best-efforts commitment, and broader platform preservation is encouraged. It does not guarantee downstream persistence.

Detector access is an important part of the instrument. Public-facing content normally implies public detector access, but unreliable free-text watermark results can be restricted to verified expert users. A reasoned authority request can obtain compliance documentation and access to marking/detection solutions (p. 22). These are access and cooperation commitments; the document contains no audit showing how often they are honoured.

The staged interoperability provisions matter for assessment in October 2026: the code names a February 2027 milestone, while legal applicability and the grace period are set elsewhere. Testing must reflect real use and recur over time, but independent testing is optional and internal benchmarks remain acceptable until recognised methods emerge. The deployer section supplies design, placement and creative-work rules, with optional EU icons and equivalent labels. None of these provisions establishes what proportion of products or outputs has actually been marked, displayed or independently verified.

## Key numbers

- Two marking layers as the conditional baseline for exportable media/containerised text; free-form-text exception (pp. 8–9; ^f2–^f3).
- Longer than 200 tokens: explicit free-form-text watermarking provision (p. 9; ^f3).
- 2027-02-02: code interoperability implementation milestone (p. 19; ^f5).

## Methods and limits

Normative negotiated instrument, not an empirical evaluation. Read will/encouraged/may separately. The code neither certifies a signatory nor supplies deployment denominators, standardised public tests, or an enforcement decision. The separately dated Commission/AI Board adequacy assessment is recorded in its own source note.
