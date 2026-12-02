---
type: source
kind: paper
title: "DeepSeek-V3 Technical Report"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Training compute declarations and estimation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
title: "DeepSeek-V3 Technical Report"
author: ["DeepSeek-AI", "Liu, Aixin", "Feng, Bei", "Xue, Bing", "Wang, Bingxuan", "Wu, Bochao", "Lu, Chengda", "Zhao, Chenggang", "Deng, Chengqi", "Zhang, Chenyu", "Ruan, Chong", "Dai, Damai", "Guo, Daya", "Yang, Dejian", "Chen, Deli", "Ji, Dongjie", "Li, Erhang", "Lin, Fangyun", "Dai, Fucong", "Luo, Fuli", "Hao, Guangbo", "Chen, Guanting", "Li, Guowei", "Zhang, H.", "Bao, Han", "Xu, Hanwei", "Wang, Haocheng", "Zhang, Haowei", "Ding, Honghui", "Xin, Huajian", "Gao, Huazuo", "Li, Hui", "Qu, Hui", "Cai, J. L.", "Liang, Jian", "Guo, Jianzhong", "Ni, Jiaqi", "Li, Jiashi", "Wang, Jiawei", "Chen, Jin", "Chen, Jingchang", "Yuan, Jingyang", "Qiu, Junjie", "Li, Junlong", "Song, Junxiao", "Dong, Kai", "Hu, Kai", "Gao, Kaige", "Guan, Kang", "Huang, Kexin", "Yu, Kuai", "Wang, Lean", "Zhang, Lecong", "Xu, Lei", "Xia, Leyi", "Zhao, Liang", "Wang, Litong", "Zhang, Liyue", "Li, Meng", "Wang, Miaojun", "Zhang, Mingchuan", "Zhang, Minghua", "Tang, Minghui", "Li, Mingming", "Tian, Ning", "Huang, Panpan", "Wang, Peiyi", "Zhang, Peng", "Wang, Qiancheng", "Zhu, Qihao", "Chen, Qinyu", "Du, Qiushi", "Chen, R. J.", "Jin, R. L.", "Ge, Ruiqi", "Zhang, Ruisong", "Pan, Ruizhe", "Wang, Runji", "Xu, Runxin", "Zhang, Ruoyu", "Chen, Ruyi", "Li, S. S.", "Lu, Shanghao", "Zhou, Shangyan", "Chen, Shanhuang", "Wu, Shaoqing", "Ye, Shengfeng", "Ye, Shengfeng", "Ma, Shirong", "Wang, Shiyu", "Zhou, Shuang", "Yu, Shuiping", "Zhou, Shunfeng", "Pan, Shuting", "Wang, T.", "Yun, Tao", "Pei, Tian", "Sun, Tianyu", "Xiao, W. L.", "Zeng, Wangding", "Zhao, Wanjia", "An, Wei", "Liu, Wen", "Liang, Wenfeng", "Gao, Wenjun", "Yu, Wenqin", "Zhang, Wentao", "Li, X. Q.", "Jin, Xiangyue", "Wang, Xianzu", "Bi, Xiao", "Liu, Xiaodong", "Wang, Xiaohan", "Shen, Xiaojin", "Chen, Xiaokang", "Zhang, Xiaokang", "Chen, Xiaosha", "Nie, Xiaotao", "Sun, Xiaowen", "Wang, Xiaoxiang", "Cheng, Xin", "Liu, Xin", "Xie, Xin", "Liu, Xingchao", "Yu, Xingkai", "Song, Xinnan", "Shan, Xinxia", "Zhou, Xinyi", "Yang, Xinyu", "Li, Xinyuan", "Su, Xuecheng", "Lin, Xuheng", "Li, Y. K.", "Wang, Y. Q.", "Wei, Y. X.", "Zhu, Y. X.", "Zhang, Yang", "Xu, Yanhong", "Xu, Yanhong", "Huang, Yanping", "Li, Yao", "Zhao, Yao", "Sun, Yaofeng", "Li, Yaohui", "Wang, Yaohui", "Yu, Yi", "Zheng, Yi", "Zhang, Yichao", "Shi, Yifan", "Xiong, Yiliang", "He, Ying", "Tang, Ying", "Piao, Yishi", "Wang, Yisong", "Tan, Yixuan", "Ma, Yiyang", "Liu, Yiyuan", "Guo, Yongqiang", "Wu, Yu", "Ou, Yuan", "Zhu, Yuchen", "Wang, Yuduan", "Gong, Yue", "Zou, Yuheng", "He, Yujia", "Zha, Yukun", "Xiong, Yunfan", "Ma, Yunxian", "Yan, Yuting", "Luo, Yuxiang", "You, Yuxiang", "Liu, Yuxuan", "Zhou, Yuyang", "Wu, Z. F.", "Ren, Z. Z.", "Ren, Zehui", "Sha, Zhangli", "Fu, Zhe", "Xu, Zhean", "Huang, Zhen", "Zhang, Zhen", "Xie, Zhenda", "Zhang, Zhengyan", "Hao, Zhewen", "Gou, Zhibin", "Ma, Zhicheng", "Yan, Zhigang", "Shao, Zhihong", "Xu, Zhipeng", "Wu, Zhiyu", "Zhang, Zhongyu", "Li, Zhuoshu", "Gu, Zihui", "Zhu, Zijia", "Liu, Zijun", "Li, Zilin", "Xie, Ziwei", "Song, Ziyang", "Gao, Ziyi", "Pan, Zizheng"]
issued: 2024-12-27
publisher: "arXiv"
arxiv: "2412.19437"
link: "http://arxiv.org/abs/2412.19437"
retracted: false
bib: verified
status: unreviewed
standing: noncanonical
---

# DeepSeek-V3 Technical Report

**Provenance.** Read the abstract, Introduction, cost breakdown and compute-cluster passage of arXiv v2, February 18, 2025. Bibliography helper verifies the title and initial issue date December 27, 2024. Found through developer-disclosure searches. Other versions include the same report in DeepSeek's repository and later arXiv revisions; this note's quoted edition is v2.

**Who is behind it.** DeepSeek-AI and its named research team describe their own model and training infrastructure. Efficiency comparisons and the adjective "only" are developer framing. GPU hours, tokens and costs are self-reports; this report is not an independent verification or a regulator's finding.

## Facts

- The model has "671B total parameters with 37B activated for each token", and pretraining uses "14.8 trillion" tokens (Abstract; §1). As reported in v2, February 2025; original developer figures. The active/total distinction is material for operation counting. ^f1
- The developer reports "2.788M H800 GPU hours for its full training" (Abstract). Introduction/Table 1 and accompanying prose split this into 2.664M pretraining, 119K context extension and 5K post-training H800 GPU-hours (§1, PDF p.5). As reported February 2025; original declaration. The prose independently confirms the flattened table's column alignment. These are chip-hours, not FLOP. ^f2
- Its monetary amount assumes "$2 per GPU hour" to obtain "$5.576M" (§1, Introduction cost paragraph, PDF p.5). As reported February 2025; original conditional cost calculation, not audited expenditure or a FLOP quantity. ^f3
- Scope is "only the official training of DeepSeek-V3", excluding prior research and architecture/algorithm/data ablations (§1, PDF p.5). As reported February 2025; original accounting boundary. ^f4
- Infrastructure uses "2048 NVIDIA H800 GPUs" (§3.1, Compute Clusters, PDF p.11). As reported February 2025; original cluster description rather than independent observation of run duration/utilization. ^f5

## Views

- DeepSeek attributes efficient training to FP8 mixed precision, pipeline/communication overlap and engineering optimizations (Introduction; §§3.1–3.3 framing). This note read selected infrastructure passages, not a replication of those engineering claims. ^v1

## Summary

This is a strong primary source for a training-resource declaration with explicit units and scope. It supplies separate GPU-hour totals for pretraining, context extension and post-training, and excludes prior research and ablations. Its widely repeated dollar figure is calculated at an assumed GPU-hour price. Repeating that price as an audited total development budget would change the claim.

Epoch's October 2026 database reconstructs approximately 3.29e24 pretraining FLOP from six times 37 billion active parameters times 14.8 trillion tokens, adds a small post-training increment and records 3.3e24 FLOP. That is an outside calculation from the developer's disclosed ingredients, rather than a second observed FLOP total. Hardware reconstruction would additionally require an arithmetic-throughput and utilization assumption. The technical report does not itself provide an absolute training-FLOP declaration in the passages read here.

The difference between official-run costs and total research expenditure is especially relevant to disputes about this model's efficiency. Such scope differences are not automatically disagreements about the same run. No EU notification record, computation submitted to the Commission or regulatory accuracy finding is provided by this report.

## Key numbers

- H800 GPU-hours: 2.664M pretraining +119K context extension +5K post-training =2.788M total (f2).
- 671B total/37B active parameters; 14.8T pretraining tokens (f1).

## Methods and limits

Developer technical description, selected sections read. Bibliographic metadata verified against arXiv; report and cost arithmetic were not independently reproduced from logs. FLOP inferred from active parameters/tokens should be labelled an estimator and matched to the training-stage boundary.
