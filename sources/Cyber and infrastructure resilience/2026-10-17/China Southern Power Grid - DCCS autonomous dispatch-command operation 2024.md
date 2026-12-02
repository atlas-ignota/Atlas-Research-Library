---
type: "source"
kind: "article"
title: "全国网级调度首次实现设备停复电操作“自动驾驶”"
author: ["陈兴望"]
issued: "2024-11-08"
publisher: "电力工业网 (reprinting China Southern Power Grid)"
link: "https://www.chinapower.org.cn/detail/436472.html"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["AI control and programming of industrial systems"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# DCCS autonomous command issuing at China Southern Power Grid

**Provenance.** Complete Chinese report read in a sector-media reprint explicitly credited to China Southern Power Grid. Original operator URL unresolved. The host is 电力工业网, operated by 中博新电国际文化传媒（北京）有限公司, not the China Electricity Council. Translations below are this lane's.

**Who is behind it.** Operator-authored success report reproduced by media. It describes a claimed first deployment, without independent validation or learned-model architecture.

## Facts
- On October 29, 2024, DCCS issued commands for deenergizing the 500 kV Anqing II line: "全程无需人为干预" (paragraph 1: no human intervention throughout). Original operator claim, published 2024-11-08. ^f1
- Safeguards include "多重防误校核、实时状态监测" (paragraph 1: multiple error-prevention checks and live state monitoring), with automatic ticketing/command exchange. Same vintage; described mechanisms, not evaluated failure rates. ^f2
- Authority is described as "机器代理下令，调度员辅助监视" (paragraph 2: machine issues commands as agent; dispatcher assists monitoring). Same vintage; this establishes claimed command issuing, not the final SCADA/IED actuation path. ^f3

## Views
- The operator presents multi-level coordinated end-to-end control as a next goal (paragraph 3), so that future ambition cannot be assigned to this operation. ^v1

## Summary
This is a concrete reported grid operation with autonomous dispatch-command authority. The report attributes error-prevention judgment and operations to AI algorithms, but does not identify whether the relevant logic is learned, rules-based or hybrid. It supports a single demonstrated command workflow, not sustained autonomous grid dispatch.

## Key numbers
- One dated reported operation; 500 kV line (paragraph 1).

## Methods and limits
No command trace, downstream actuation architecture, mandatory approval gate, manual override timing, independent protection configuration or incident history.
