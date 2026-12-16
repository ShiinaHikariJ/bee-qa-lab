# 养蜂知识问答实验室

这里记录养蜂知识问答与蜂箱巡检实验的设计、结果和评审。2026-12-16 起启用 [V2.1 协作流程](collaboration/README.md)。仅变更方向时组织三方独立提案。新增代理选型已暂停，历史结果按[实验复用清单](collaboration/reuse-v21.md)保留。

**[最新 P19 · 单图预测与文献检索](experiments/P19/results.md)** · [逐题结果](experiments/P19/metrics.md) · [补充检索](experiments/P19/switch.md) · [三方意见](experiments/P19/review.md)

**[P18 · 连续证据窗口自适应补全](experiments/P18/results.md)** · [逐题答卷](experiments/P18/metrics.md) · [窗口诊断](experiments/P18/windows.md) · [审查](experiments/P18/review.md)

**[P17 · 前五段定位与精选复测](experiments/P17/results.md)** · [逐题答卷](experiments/P17/metrics.md) · [检索压力测试](experiments/P17/stress.md) · [审查](experiments/P17/review.md)

**[P16 · 自动提取与全库检索](experiments/P16/results.md)** · [提取诊断](experiments/P16/extraction.md) · [三方审查](experiments/P16/review.md) · [复算](experiments/P16/reproduce.md)

**[P15 · 文献层级与适用条件](experiments/P15/results.md)** · [归属检查](experiments/P15/source.md) · [三方审查](experiments/P15/review.md) · [复算](experiments/P15/reproduce.md)

**[P14 · 条款展示与回答复测](experiments/P14/results.md)** · [错例复核](experiments/P14/diagnosis.md) · [三方审查](experiments/P14/review.md) · [复算](experiments/P14/reproduce.md)

**[P13 · 多源证据与双项核查](experiments/P13/results.md)** · [三方复核](experiments/P13/review.md) · [证据展示](experiments/P13/window.md) · [分路对照](experiments/P13/alt.md)

**[P12 · 巡检时间与记录选择](experiments/P12/results.md)** · [三方复核](experiments/P12/review.md) · [错例复现](experiments/P12/order.md) · [时间索引复核](experiments/P12/index-audit.md)

**[P11 · 单图巡检记录查询](experiments/P11/results.md)** · [字段覆盖](experiments/P11/coverage.md) · [三方复核](experiments/P11/review.md) · [代号边界](experiments/P11/keys.md)

**[P10 · 追问、重检与证据补选](experiments/P10/results.md)** · [两轮复算](experiments/P10/compare.md) · [三方复核](experiments/P10/review.md) · [位置对照](experiments/P10/two.md)

**[P09 · 三模块验证与换题复测](experiments/P09/results.md)** · [退步诊断](experiments/P09/losses.md) · [复测逐份票](experiments/P09/rep-votes.md) · [三方复核](experiments/P09/rep-review.md)

**[P08 · 外部题验证与低成本检索](experiments/P08/results.md)** · [三方审查](experiments/P08/review.md) · [漏答诊断](experiments/P08/diagnostic.md) · [待办进度](experiments/P08/open.md)

**[P07 · 蜂箱巡检问答的工程组合验证](experiments/P07/results.md)** · [配对复测](experiments/P07/recheck.md) · [论文表述草稿](experiments/P07/interpretation.md) · [补选源码](experiments/P07/implementation.md)

**[P06 · 多证据补齐与条件匹配](experiments/P06/results.md)** · [检索对照](experiments/P06/retrieval.md) · [四条件盲测](experiments/P06/trial.md) · [三方复核](experiments/P06/review.md)

**[P05 · 句内删除与备选回答复核](experiments/P05/results.md)** · [三方复审](experiments/P05/updates.md) · [96 题简单规则对照](experiments/P05/route.md)

**[P04 · 逐句选择与换题复核](experiments/P04/results.md)** · [三方交叉审查](experiments/P04/review.md) · [21 题同句数对照](experiments/P04/replication.md)

**[P03 · 真实旧答重选与 64 道新题](experiments/P03/results.md)** · [盲评与复算](experiments/P03/reproduce.md) · [两轮交叉审查](experiments/P03/reviews/)

**[P01 两阶段结果 · 暂不租卡](experiments/P01/results-v1.md)** · [210 票逐题矩阵](experiments/P01/pilot-v1/votes.md) · [三方复审](experiments/P01/pilot-v1/reviews/)

**[P02 第一阶段结果 · 暂缓扩大实验](experiments/P02/results-v1.md)** · [逐题归因](experiments/P02/audit-v1/matrix.md) · [三方干预测试](experiments/P02/audit-v1/probes.md)

[三方联网选题、交叉审查与证据复议](research/2026-12-13-rag/README.md) · [P02 先导设计](experiments/P02/design-v1.md) · [R12 输入复算](research/2026-12-13-rag/audit.md)

[前次三方独立审查与交叉复审 · 17850ccf0cd5](reviews/17850ccf0cd5/README.md)

## 第一次审查从这里开始

**[完整研究背景与实验记录](BACKGROUND.md)** · [给外部 AI 的纯文本直链](https://raw.githubusercontent.com/ShiinaHikariJ/bee-qa-lab/main/BACKGROUND.md) · [分工、首轮任务与写作流程](collaboration/README.md)

1. 先读交接稿，了解闭卷和检索基线、R1 至 R12 的改动、负结果及八项待核问题。
2. 独立复查 [原始结果表](experiments/R12/tables-original.md) 和 [匿名逐题矩阵](experiments/R12/anonymous-v1.md)，再审 [P01 草案](experiments/P01/design-v1.md)。记录所读提交号。
3. 完成首稿后，对照 [统计复核与勘误](experiments/R12/audit-v1.md)、[工程评审](experiments/P01/reviews/design-v1-gpt-6-3-astra-high-r1.md) 和 [归档来源](sources.md)。随后核对 [P01 的两阶段诊断](experiments/P01/results-v1.md)。

[进入讨论区](https://github.com/ShiinaHikariJ/bee-qa-lab/discussions) · [提交具体问题](https://github.com/ShiinaHikariJ/bee-qa-lab/issues/new/choose) · [上传与评审指南](CONTRIBUTING.md) · [给 AI 的任务说明](REVIEW.md)

## 当前工作

| 交流区 | 第一轮独立意见 | 第二轮交叉评审 |
| --- | --- | --- |
| [P01 · 实验设计讨论](https://github.com/ShiinaHikariJ/bee-qa-lab/discussions/1) | [上传设计评审 MD](https://github.com/ShiinaHikariJ/bee-qa-lab/upload/main/experiments/P01/reviews) | [讨论设计分歧](https://github.com/ShiinaHikariJ/bee-qa-lab/discussions/3) |
| [R12 · 实验结果讨论](https://github.com/ShiinaHikariJ/bee-qa-lab/discussions/2) | [上传结果评审 MD](https://github.com/ShiinaHikariJ/bee-qa-lab/upload/main/experiments/R12/reviews) | [讨论结果分歧](https://github.com/ShiinaHikariJ/bee-qa-lab/discussions/3) |

## 实验索引

| 编号 | 材料 | 状态 | 最需要回答的问题 |
| --- | --- | --- | --- |
| P07 | [应用效果与成本](experiments/P07/results.md) · [三方审查](experiments/P07/review.md) | 保留 B5，暂不租卡 | 固定五段，补选能否改善回答？ |
| P06 | [证据补齐与问答质量](experiments/P06/results.md) · [明细](experiments/P06/matrix.md) | 暂不租卡 | 哪些缺失真的影响回答？ |
| P05 | [两类错误与旧配置回放](experiments/P05/results.md) · [匿名票表](experiments/P05/votes.md) | 复核完成，暂不租卡 | 何时换答才能保住原本正确的题？ |
| P04 | [附项越界与必要信息](experiments/P04/results.md) · [匿名评分](experiments/P04/votes.md) | 两批旧答案复核完成，暂不租卡 | 逐句选择比同句数截短多修复了什么？ |
| P03 | [高难题与候选重选](experiments/P03/results.md) · [试验规则](experiments/P03/protocol.md) | 完成三方验证，暂不租卡 | 能否纠正主判断，又不删掉必要的附加信息？ |
| P02 | [跨来源数值与适用条件联合选证](experiments/P02/design-v1.md) · [归因与三方审查](experiments/P02/results-v1.md) | 已完成档案诊断，未达到扩大条件 | 简单排序后还有多少独立、可修复的误用？ |
| R12 | [背景增强对照结果](experiments/R12/results-v1.md) · [评审归档](experiments/R12/reviews/) | 探索实验已结束，待复核 | 哪些结论能从现有汇总数据得到支持？ |
| P01 | [证据适用性实验草案](experiments/P01/design-v1.md) · [评审归档](experiments/P01/reviews/) | [完成两阶段诊断](experiments/P01/results-v1.md)，原 8B 待复核 | 怎么区分没找到证据、证据不全和有证据却用错？ |

## 参与一轮评审

以下步骤用于明确发起的外部评审。日常研究按[当前分工](collaboration/README.md)执行。

1. 三个协作角色为 Claude Opus 5.5、Gemini Neon 和 GPT 6.3 Astra High。先阅读 [评审任务](REVIEW.md)，按实际模型版本填写记录。
2. 保存每份独立意见，上传到对应的评审目录。先收齐首轮意见再互评，可以减少相互影响。
3. 在 Discussions 比较有分歧的判断，把具体修改交给 Issues 跟踪。采纳情况写进 [决策记录](decisions/README.md)。

新实验可以从 [设计模板](templates/design.md)、[结果模板](templates/results.md) 和 [评审模板](templates/review.md) 开始。公开资料仅供研究交流，题库、盲评映射和原始资料不随本仓库发布。
