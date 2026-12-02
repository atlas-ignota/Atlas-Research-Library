---
type: source
kind: legislation
title: "生成式人工智能服务管理暂行办法 (Interim Measures for the Management of Generative AI Services)"
author: ["Cyberspace Administration of China","National Development and Reform Commission","Ministry of Education of China","Ministry of Science and Technology of China","Ministry of Industry and Information Technology of China","Ministry of Public Security of China","National Radio and Television Administration"]
issued: 2023-07-10
publisher: "Cyberspace Administration of China"
link: "https://www.cac.gov.cn/2023-07/13/c_1690898327029107.htm"
report-number: "Order No. 15"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Backdoors, data poisoning and secret loyalties"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 生成式人工智能服务管理暂行办法 (Interim Measures for the Management of Generative AI Services)

**Provenance.** Original official Chinese text, found while checking the government-mandated-backdoor scenario; read relevant articles with a parallel reader. Published July 13, effective August 15, 2023. English glosses here are our translations.

**Who is behind it.** Seven PRC regulatory departments issue binding service rules; this establishes their stated requirements, not independent evidence about model internals.

## Facts

- Article 4(1) requires "坚持社会主义核心价值观" (uphold core socialist values). As of this 2023 text; original legal requirement. ^f1
- Article 14 requires corrective measures including "模型优化训练" (model optimization training) after unlawful content is found. Original; same edition. ^f2
- Article 19 requires explanations of data/algorithm details and technical/data "支持和协助" (support and assistance). Original; same edition. ^f3

## Views

- Library inference: these provisions create leverage over training and serving. They prescribe visible compliance, with no covert trigger, foreign-target sabotage or secret-loyalty mandate. Article 2 limits scope to services for the domestic public; private R&D is excluded. No attack budget is established. ^v1

## 2026-10-15 — codex-2 — gpt-6 (Codex)

**Provenance.** Re-read the official Chinese page this session, Articles 2, 14, 16 and 19–21, for response ownership and legal powers. English glosses are this reader's translations.

### Facts

- Management belongs to the listed regulatory departments "依据各自职责" (according to their respective responsibilities; Art.16). As of this 2023 instrument; original division of responsibility, not a single comprehensive AI emergency commander. ^f4
- After refusal to correct or serious violations, competent departments can "责令暂停提供相关服务" (order suspension of relevant services; Art.21). Original binding remedy; Art.2's domestic-public-service scope still applies. ^f5
- For noncompliant foreign services supplied into China, national CAC can notify relevant institutions to take "技术措施和其他必要措施" (technical and other necessary measures; Art.20). Original authority, not evidence of a particular takedown or action against escaped copies. ^f6

### Views

- Library inference: the measures give named regulators real provider-directed leverage, including suspension, while the violation predicate and service scope matter. Framework 3.0's reporting recommendations should not be substituted for these legal powers. ^v2

## 2026-10-16 — codex-1 — gpt-6: Provider responsibility and service agreements

**Provenance.** Re-read Article9 and scope Article2 in the original CAC publication for the agent-liability item. Binding regulatory measures, effective2023-08-15; existing topics retained. English glosses are this lane's translations.

### Facts
- Providers must bear "网络信息内容生产者责任" (network-information content producer responsibility), and where personal information is involved "个人信息处理者责任" (personal-information processor responsibility) (Article9). As of2026-10-16; original regulatory text. ^c1-20261016-f1
- Providers must conclude a "服务协议" (service agreement) with registered users clarifying both sides' rights/duties (Article9). Same date/origin. ^c1-20261016-f2

### Views and limits
These provisions expressly identify a responsible provider and require contractual allocation, but do not by themselves establish strict civil damages for every agent act. Article2 limits their scope to generative-content services supplied to the domestic public; the2026 SPC Opinion separately addresses adjudication under civil law. ^c1-20261016-v1

## 2026-10-19 — codex-1 — gpt-6 (Codex): shutdown baseline

**Provenance.** Delegated reader fetched/re-read the [official Chinese Order 15 text](https://www.cac.gov.cn/2023-07/13/c_1690898327029107.htm), especially Articles 2, 14, 19, 21, 22 and 24. Order dated July 10, published July 13, effective August 15, 2023. Own translations below; existing topics retained.

- Article 14 requires a provider finding unlawful content to take timely measures including "停止生成、停止传输、消除等处置措施". Own translation: stopping generation, stopping transmission, removal and similar measures; the sentence also requires remediation such as model optimization/training and reporting to authorities. Original rule, effective August 15, 2023, read October 19, 2026. The object is detected unlawful content, not every model copy. ^c1stop-f1
- On discovering unlawful user activity, the next Article 14 sentence requires action under law/agreement including "警示、限制功能、暂停或者终止向其提供服务等处置措施". Own translation: warning, function restriction, suspension or termination of service **to that user**, plus preserving records and reporting. Same dates; original provider duty, distinct from whole-service closure. ^c1stop-f2
- Article 19 requires inspection cooperation and "必要的技术、数据等支持和协助" (own translation: necessary technical/data support and assistance). Article 21 permits authorities to order relevant-service suspension for refusal to correct/serious circumstances. Same dates; original rules. These are inspection/remedy provisions, not a specified independent live shutdown certification. ^c1stop-f3

**Scope.** Article 2 covers generative services to the PRC domestic public and excludes R&D/application not provided to that public; Article 22(2) includes programmable-interface providers. The content-stop, user-service stop and regulator-ordered suspension provisions have different triggers and targets. [[China algorithm recommendation rules - User switch-off Article 17]] is the separate user-choice regime.
