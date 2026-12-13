# 文献核对与创新边界

[推荐结论](README.md) · [三方原始检索记录](process.md) · [P02 实验设计](../../experiments/P02/design-v1.md)

检索截止 2026-12-13。三方首稿各自记录检索词、访问深度和原始判断。下表由汇总者追加核对，以能改变设计的工作为主。遇到同篇的预印本和会议版优先列会议页。下文将仅核实到 arXiv 的工作按预印本使用，不据此断言未获录用。此次为定向调研，不能据此声称全球首创。

## 最容易与本项目重叠的工作

| 研究与核对层级 | 已有能力 | P02 须额外回答的问题 |
| --- | --- | --- |
| [Version- and Scope-Aware Question Answering over Normative Documents](https://arxiv.org/abs/2609.18769) · 2026-09，[正文片段](https://arxiv.org/pdf/2609.18769) | 在生成前用规则处理版本、辖区、对象和日期。论文比较的是整体系统 | 固定元数据、候选与回答器后，同一事项的计量口径和适用范围联合比较是否有独立增益？仅增加来源过滤不足以立项 |
| [GeoRisk-RAG](https://arxiv.org/abs/2608.22634) · 2026-08，[正文片段](https://arxiv.org/pdf/2608.22634) | 已用地域层级距离做地理适用性检索和选择性作答 | 加入地区层级排序对照。测试同地不同对象、跨地但可通用两种反例，防止只学地名 |
| [EvoTrustRAG](https://arxiv.org/abs/2608.07933) · 2026-08，[正文片段](https://arxiv.org/pdf/2608.07933) | 已将事实跨度组织成冲突图，区分时间演化、干扰及未决情形，保留未决证据 | 两项数值可能同时正确，只是分母、对象或流程不同。先判可比性，再处理同一口径下的分歧。将未决组保留给回答器 |
| [Right Facts, Wrong Rule](https://arxiv.org/abs/2609.35155) · 2026-09，10 月修订，摘要 | 规则边界可见时也会发生跨范围误用，研究背景为对抗性情境 | 本项目考察自然检索结果中的误套，必须以同题干预验证，不能由该文推导本地错误率 |
| [SkillCDG](https://arxiv.org/abs/2611.01042) · 2026-10-31，[正文片段](https://arxiv.org/pdf/2611.01042) 与 [RefWalk](https://aclanthology.org/2026.findings-emnlp.776/) · Findings of EMNLP 2026，论文页 | 已覆盖必要前提依赖闭包、跨文档引用扩展和逐条规则归因 | 没有显式引文的地方条款是否能区分相似数值？单独搭图或补前提的新颖性弱 |
| [AppRAG](https://openreview.net/forum?id=j0gkwVsX1m) · [第三方摘要](https://acceptodds.com/papers/iclr2027-57563) | 摘要描述按问题需求匹配条件、调整排序、组合互补证据 | 原站触发浏览器验证，未核实全文或最终状态。仅作重叠风险提示，不作为已录用成果或本方案效果证据 |

上述版本范围、地域和冲突归因三篇的具体对照由汇总者补入，第三轮未向三位复议者提供这些论文全文。P02 建议比较可复现的简化机制，不能将简化版成绩冠以原系统名。

## 新近工作如何影响实验

- **12 月的可追溯性工作。** [GovernRAG](https://arxiv.org/abs/2612.02208)（2026-12-01，摘要）针对工业运维中的已批准知识快照、文档变更和回答校验。可借鉴索引和来源版本留档。“允许使用某份资料”和“某条款适用于当前对象”是两个独立判断。
- **11 月的反例控制。** [ChainCheck](https://arxiv.org/abs/2611.11965)（摘要）提醒，构造题中的表面差异可能让不看推理链的方法也得高分。P02 需在相同地名下改变对象或分母，另做无关改写对照。
- **从检索到可见证据。** [Recall Is Not Enough](https://arxiv.org/abs/2607.00725) 与 [The Bottleneck Is Retrieval, Not Reading](https://arxiv.org/abs/2610.26951)（均为 2026 预印本，摘要）分别关注预算后答案可见性、答案与依据联合评价。R12 已实查无末端截断。不能把其他基准的瓶颈平移到养蜂任务。
- **从证据到处置。** [Sufficient Context](https://proceedings.iclr.cc/paper_files/paper/2025/hash/33dffa2e3d2ab74a783d1a8c292f66d9-Abstract-Conference.html)（ICLR 2025）、[RINSE](https://arxiv.org/abs/2609.37469)（2026 预印本）、[子句级引文](https://aclanthology.org/2026.emnlp-main.1082/)（EMNLP 2026）支持拆开充分性、是否作答与引用核验。即使能定位原句，也可能引用了不适用的规则。
- **条件与干预。** [MDCR](https://aclanthology.org/2024.findings-emnlp.667/)、[CondAmbigQA](https://aclanthology.org/2025.emnlp-main.115/)、[Chain of Condition](https://arxiv.org/abs/2408.05442v2) 和 [CUE-R](https://arxiv.org/abs/2604.05467) 已研究多文档条件、条件化答案、前提验证或证据干预。P02 用条件翻转做诊断，不把多次提示本身当作方法贡献。
- **农业外推。** [ReG-RAG](https://www.smartag.net.cn/CN/abstract/article/2096-8094/22597)（2025，期刊摘要）在油菜等任务中研究查询重写与图谱增强。[Agri-Query](https://arxiv.org/abs/2508.18093)（2025，2026 修订，摘要）研究农业机械手册的跨语言定位。二者无法证明养蜂规程跨来源误用可由同一方法改善。

## 如何读首稿

三份首稿中的论文数字来自各自研究任务，不能作为本项目的预期提升。Gemini 首稿所述 [误导上下文下的拒答](https://arxiv.org/abs/2608.22228) 在作者记录中已有 AACL-IJCNLP 2026 会议论文集信息，[RAC](https://arxiv.org/abs/2601.11722) 作者页注明 ECIR 2026。后续写论文应核对正式版本。Claude 首稿只按摘要列出的 MDCR 已找到会议页。三组检索工具次数不能转换为通读论文数。

汇总补查用词包括 `scope applicability normative documents jurisdiction`、`retrieval evidence contextual conflict source metadata attribution`、`RAG 2612 conflicting evidence`、`AppRAG When Relevant Evidence Does Not Apply`、`农业 检索增强 问答 多源冲突`。近期检索截至当日可被索引的材料，未对所有论文逐篇复现。
