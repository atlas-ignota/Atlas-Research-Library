---
type: "source"
kind: "paper"
title: "Model Reverse-Engineering Attack against Systolic-Array-Based DNN Accelerator Using Correlation Power Analysis"
author: ["YOSHIDA, Kota","SHIOZAKI, Mitsuru","OKURA, Shunsuke","KUBOTA, Takaya","FUJINO, Takeshi"]
issued: "2021-01-01"
publisher: "IEICE Transactions on Fundamentals of Electronics, Communications and Computer Sciences"
link: "https://doi.org/10.1587/transfun.2020CIP0024"
doi: "10.1587/transfun.2020cip0024"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Physical side channels against neural-network accelerators"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Model Reverse-Engineering Attack against Systolic-Array-Based DNN Accelerator Using Correlation Power Analysis

**Provenance.** Original IEICE E104-A(1), pp.152–161, found while tracing FPGA accelerator power attacks. DOI metadata verified and [J-STAGE full paper](https://www.jstage.jst.go.jp/article/transfun/E104.A/1/E104.A_2020CIP0024/_pdf) read by a delegated researcher in this session. It extends an earlier ISCAS 2020 paper; this note covers the fuller 2021 work.

**Who is behind it.** Ritsumeikan University researchers reporting FPGA experiments and their own CPA refinement. JST-Mirai grant JPMJMI19B6 is acknowledged. Their TPU terminology refers to an implemented array design, not an experiment on a Google product.

## Facts

- The attacker "knows the DNN model architecture" (§3.2, p.154), as well as accelerator structure, and can choose inputs; inference output is not needed. As of January 2021; original threat model. This is a parameter-recovery setting rather than unknown-architecture extraction. ^f1
- The experimental computation is a "three-by-three matrix dot product" (§3, p.153), realized as wavefront and TPU-style arrays on an FPGA. As of publication; original design. The secret comprises nine signed 8-bit weights; this is not a real Google TPU or a whole production DNN. ^f2
- The power acquisition uses "20,000 power traces" for wavefront and "50,000 power traces" for TPU-style arrays (§5.1, p.157). As of publication; original experiment on an AIST ZUIHO board with a Xilinx Spartan-3A FPGA and oscilloscope acquisition. ^f3
- Chain CPA uniquely recovers "all nine" weights in the wavefront experiment (§5.3, p.158). For the TPU-style experiment the "other six of nine" are unique while three have two candidates (conclusion, p.160). As of publication; original results. Resolving ambiguity by validating outputs is left open. ^f4

## Views

- Yoshida and colleagues argue that chaining candidate values handles the dependence of later partial sums on earlier weights. They propose randomized accumulator initialization and discuss shuffling/masking tradeoffs (§5.4, p.159), but do not experimentally evaluate those defenses in this paper. ^v1

## Summary

This paper directly tests numerical-weight recovery from power leakage of two small array architectures. A conventional correlation attack has difficulty where the leakage of an intermediate sum depends on several secret values. The proposed chain CPA propagates multiple plausible guesses and combines evidence across the computation to improve parameter identification.

The demonstration is deliberately small: nine signed eight-bit weights in a three-by-three matrix computation on an FPGA. It obtains nine unique values for the wavefront design. For its TPU-style design, six weights are uniquely identified and three retain two candidates. Calling that exact extraction of a Google TPU model would erase both the hardware distinction and the residual ambiguity.

The wavefront and TPU-style experiments use twenty thousand and fifty thousand measured power traces respectively. The adversary already knows the DNN and accelerator architectures and can choose inputs, so the experiment establishes a parameter leakage mechanism under a gray-box model rather than automatic recovery of both unknown architecture and weights. Inference outputs are not required by the attack, although validating ambiguous guesses with outputs remains a possible unresolved extension.

Randomizing accumulator initialization is proposed as a response because it changes the intermediate values exploited by CPA. Other discussions cover shuffling, masking and their costs. These are defense leads, not measured protections in this study. The work is important evidence about parallel array arithmetic; its scale does not establish acquisition costs for a commercial accelerator, an entire vision network or frontier model weights.

## Key numbers

- Nine signed eight-bit weights; 20,000 wavefront traces and 50,000 TPU-style traces (§§3,5.1).
- Wavefront: 9/9 unique; TPU-style: 6/9 unique and 3/9 with two candidates (§5.3 and conclusion).

## Methods and limits

FPGA emulation of tiny systolic arrays, physical power acquisition, known architecture and chosen inputs. No actual Google TPU, accelerator enclosure or data-centre experiment; no measured countermeasure result.
