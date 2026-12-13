# 调研过程与文件校验

[推荐结论](README.md) · [文献核对](papers.md) · [输入复核](audit.md) · [P02 先导方案](../../experiments/P02/design-v1.md)

2026-12-13，时间为北京时间。调度器读取 [GitHub 快照 f5b1e71b2cd6](https://github.com/ShiinaHikariJ/bee-qa-lab/tree/f5b1e71b2cd6c444cea2ee1db6fffe09122df674)。三个命令行客户端分别使用登录会话，不传入单独的模型 API 密钥。调度器传入公开研究材料，模型未直接向仓库写入文件。检索限公开资料，外部网页内容不作为执行指令。

## 输入与隔离

第一、二轮的共同材料为 [BACKGROUND.md](https://github.com/ShiinaHikariJ/bee-qa-lab/blob/f5b1e71b2cd6c444cea2ee1db6fffe09122df674/BACKGROUND.md)、[experiments/P01/design-v1.md](https://github.com/ShiinaHikariJ/bee-qa-lab/blob/f5b1e71b2cd6c444cea2ee1db6fffe09122df674/experiments/P01/design-v1.md)、[experiments/R12/audit-v1.md](https://github.com/ShiinaHikariJ/bee-qa-lab/blob/f5b1e71b2cd6c444cea2ee1db6fffe09122df674/experiments/R12/audit-v1.md)、[experiments/R12/tables-original.md](https://github.com/ShiinaHikariJ/bee-qa-lab/blob/f5b1e71b2cd6c444cea2ee1db6fffe09122df674/experiments/R12/tables-original.md)。另给出 R10 E2 已经联合处理问题与条款的纠错。首轮分工不同，均要求独立检索、提出一个优先 RAG 的方案，列出近邻工作、反例、等预算对照与退出条件。首稿全部生成后，三个新会话分别收到三份署名首稿和共同材料，离线评另外两份并修订自身方案。第三轮由输入复算触发，每人只读三份复审及同一增量摘要，不看他人复议。复审与复议均未记录工具调用。

- **GPT 6.3 Astra High**　优先调查检索单元、保留条件前提与例外、上下文压缩或预算内选证，查找与你的想法最接近的方法。
- **Claude Opus 5.5**　优先调查条件推理、规程与政策问答、证据充分性、不足时澄清、多证据推理，突出可证伪方法。
- **Gemini 4 Neon High**　优先调查农业/养蜂等垂直领域与通用RAG的最新进展、可验证引用与适用性、真实评测和反例。

### 复议输入的增量摘要

共同复核后新增证据（2026-12-13），优先于前两轮推测。
R12 用运行时 SHA-256 相同的 Qwen3 分词器重建 384/384 条 system+NUL+user，逐条匹配历史哈希。1920 次证据展示无一超过 600 tokens，B3 最长 527，五段合计最大 2014。不存在本轮末端截断导致的丢句。上游分块、候选遗漏、冲突和误用待分。B3 显示序号、章节和正文，不系统展示来源地区。事后按题面含丽水、青田、海曙、宁波或北京筛出31题。B3 31题至少命中一块参考，其中仅2题有命中的参考块字面包含题中的任一上述地名，G为17/31、C为27/31。两评委均未满分分别7、5、4题。非随机、共享条款、检索也变，不可当成因果证据。
9道B3全命中双扣分中，3道可见参考数值与不同来源竞争数值并存，答案采用后者，证据未明示题面地名。另有已复述阈值仍给出相反处置、满足一项却忽略其他前提。不能据此认定4个独立可修复场景已找到。AppRAG 在第三方收录的在审摘要已谈到按需求适用性重排和互补选证（全文未核实）。Right Facts, Wrong Rule (arXiv 2609.35155)已讨论跨范围误用，属不同场景。

## 运行记录

工具事件按客户端统计。GPT 包含网页检索与页面操作，Claude 包含搜索与抓取，Gemini 按步骤编号去重。事件数并非论文数或成功阅读次数。客户端的模型参数、用时和输出摘要用于核对运行记录，不代表服务端独立身份认证。

| 轮次 | 模型参数 | 开始 | 完成 | 网页事件 | 原稿 SHA-256 |
| --- | --- | --- | --- | ---: | --- |
| [R1](r1-gpt.md) | `gpt-6.3-astra` | 14:02:42 | 14:06:36 | 32 | `35d7334c043762bb5f6ff18d4039c3e3b12b5e5b3441abf3109d2c29065340f3` |
| [R1](r1-claude.md) | `claude-opus-5-5` | 14:02:42 | 14:06:16 | 15 | `7909efb4bc784a4e05687191b66cc88903a14b11670c5c073beb40bbb284585b` |
| [R1](r1-gemini.md) | `gemini-4-neon-high` | 14:02:42 | 14:06:03 | 15 | `6bbece2cd03185b4ce9d9dd9a236623dd9dfc0534f83985486b205f97a03ef7d` |
| [R2](r2-gpt.md) | `gpt-6.3-astra` | 14:07:28 | 14:08:45 | 0 | `943b8acf6997037ec4be8f95d098dc0ff00dc611da5b651838cb3e250f63f445` |
| [R2](r2-claude.md) | `claude-opus-5-5` | 14:07:28 | 14:08:57 | 0 | `bf9e3478a076969bef08c74c1a5e22ffca070f5a918e1dca793effc024cb9714` |
| [R2](r2-gemini.md) | `gemini-4-neon-high` | 14:07:28 | 14:09:22 | 0 | `e4ea72f1392306296dcd8fdefe4fa63683cb7705e1a7c0266202577e29b139fe` |
| [R3](r3-gpt.md) | `gpt-6.3-astra` | 14:11:32 | 14:12:10 | 0 | `5c6fcdb735cb499f2925e6b3738335da9cf276ca6d77678a814a3ff6027831f6` |
| [R3](r3-claude.md) | `claude-opus-5-5` | 14:11:32 | 14:12:19 | 0 | `322f9b7b6caf9faf2d1a13f36237141141760fea8670c2401a66bd787d25c06f` |
| [R3](r3-gemini.md) | `gemini-4-neon-high` | 14:11:32 | 14:13:11 | 0 | `4577c51c266d54199944a290596a04345c61be5224031c948ba199f02c69db71` |

原稿校验采用第一个独立分隔线之后的正文，统一 LF，去掉首尾空白后按 UTF-8 计算。输入为调度器传给各模型的完整任务文本，包含角色、任务和该轮材料。仅公开可读报告、任务摘要、检索参数与校验值，保留本地会话日志和未公开语料。

### 输入 SHA-256

- r1-gpt.md　`b6b765e2edd4f800000c7c58ab406bd04e7f168d8f6ff257a9404d151f1b162e`
- r1-claude.md　`3f9763ab18b84d8271319ae766b83e7b33fa3921e467e250ac65ae0ff6932e78`
- r1-gemini.md　`3511df0ccd553c73ebe1b14adbc9bd3cd8e2fe6281ba6dea5ea6967754d7f7ac`
- r2-gpt.md　`20fdbf315316c3e4f90bc02811474e08cd6b513702a84f451b00716069f9e3f2`
- r2-claude.md　`cddac2e7f1eab2fab7e9c4ea0bf5b97a71c40ce1e94bf8656c871a3c62eb3b2f`
- r2-gemini.md　`e53757f5a7985790c4f794b2acd2658341b813cf930926f916ef162d9dc65481`
- r3-gpt.md　`0df4119f8277ee46e939122589a6c72fdfa81e05234b702b98073708a1da96c1`
- r3-claude.md　`73c986ad9e7379c8b44ec55ffa16ddbb6771b35309fc1c14bba8addca2ab01dd`
- r3-gemini.md　`7bd12698f4898727f9e3d50a5c072dddcf57f8612709bebdc844ebf2caa4a30a`

## 首轮实际检索与页面操作参数

部分操作可能失败或命中同一文章。客户端无法返回部分参数时以空值标出。补充核查与三人检索分列，见[文献核对](papers.md)。

### GPT 6.3 Astra High

```text
1  2026 retrieval augmented generation context compression preserving conditions exceptions legal clauses scope dependencies
2  2025 2026 retrieval units contextualized propositions chunking preserving context constraints question answering ACL
3  2026 legal RAG retrieval exceptions cross references rule conditions applicability regulation chunking
4  2025 2026 retrieval augmented generation evidence selection token budget dependency constrained optimization sentence selection
5  RAG "exceptions" "dependencies" retrieval legal rule context assembly graph closure site:arxiv.org 2026
6  site:arxiv.org 2026 RAG context compression preserving qualifiers negations exceptions conditions constraints
7  site:aclanthology.org 2025 2026 extractive context compression sentence window RAG dependencies coherence
8  site:arxiv.org 2026 RAG "token budget" evidence packing context dependency selection knapsack
9  https://arxiv.org/pdf/2608.16394
10  https://aclanthology.org/2024.emnlp-main.845.pdf
11  https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2026.1988863/full
12  https://aclanthology.org/2025.findings-acl.253.pdf
13  https://arxiv.org/abs/2607.00725
14  https://arxiv.org/pdf/2607.00725
15  "scope" "exceptions" preserving qualifiers retrieval augmented generation context compression legal clauses 2026 RAG site:arxiv.org
16  "exceptions" "retrieval" legal RAG "closure" rule dependencies condition retrieval normative bundles 2026
17  "dependency-aware" context compression RAG sentence evidence selection dependency closure 2026 budget prerequisites
18  RAG retrieval evidence "dependency closure" context budget retrieval augmented generation 2026
19  https://arxiv.org/abs/2611.01042
20  https://link.springer.com/article/10.1007/s44163-026-02305-w
21  https://arxiv.org/pdf/2611.01042
22  citation closure retrieval regulatory compliance question answering per rule site:arxiv.org
23  https://arxiv.org/abs/2608.16394
24  https://arxiv.org/pdf/2603.03180
25  https://arxiv.org/abs/2605.29742
26  https://arxiv.org/pdf/2605.29742
27  site:aclanthology.org regulatory compliance citation closure retrieval per rule attribution 2026
28  https://aclanthology.org/2026.findings-emnlp.776/
29  https://aclanthology.org/2026.findings-emnlp.776.pdf
30  site:arxiv.org 2026 ambiguous question answering clarification retrieval evidence selection counterfactual missing conditions conflicting rules disambiguation RAG
31  site:aclanthology.org 2025 2026 ambiguous question answering clarification evidence retrieval passages contrastive facets retrieval augmented generation
32  https://aclanthology.org/2025.emnlp-main.115.pdf
```

### Claude Opus 5.5

```text
1  WebSearch sufficient context retrieval augmented generation selective abstention
2  WebSearch conditional question answering documents conditions unsatisfied answers 2025
3  WebSearch RAG clarifying questions missing information policy documents 2025 arXiv
4  WebFetch https://arxiv.org/abs/2604.04565
5  WebFetch https://arxiv.org/abs/2502.01523v2
6  WebFetch https://arxiv.org/abs/2411.06037v3
7  WebSearch Sufficient Context New Lens Retrieval Augmented Generation ICLR 2025 openreview
8  WebSearch clinical guideline applicability patient conditions retrieval-augmented generation eligibility reasoning 2025
9  WebSearch multi-document conditional reasoning benchmark LLM conflicting conditions 2025 2026
10  WebFetch https://aclanthology.org/2026.acl-long.11.pdf
11  WebFetch https://arxiv.org/abs/2408.05442v2
12  WebFetch https://aclanthology.org/2026.acl-long.11/
13  WebSearch counterfactual context perturbation test whether RAG answer depends on retrieved evidence condition sensitivity 2025
14  WebFetch https://arxiv.org/abs/2610.26951
15  WebFetch https://arxiv.org/abs/2604.05467
```

### Gemini 4 Neon High

```text
1  search_web "retrieval-augmented generation" conditional applicability OR underspecified OR abstention arxiv 2025 2026
2  search_web "retrieval-augmented generation" fine-grained citation OR sentence-level evidence verification ACL EMNLP 2025 2026
3  search_web agriculture OR beekeeping "retrieval-augmented generation" QA benchmark evaluation 2025 2026
4  search_web "retrieval-augmented generation" clarification questions OR conflicting evidence missing conditions arxiv 2025 2026
5  search_web "2601.11722" OR "Retrieval-Augmented Clarification for Faithful Conversational Search" arxiv ECIR 2026
6  search_web "2504.13079" "Retrieval-Augmented Generation with Conflicting Evidence" MADAM-RAG RAMDocs
7  search_web "Prompt-Based Abstention Fails Under Misleading Context" OR "APPRAG" OR "RINSE" retrieval augmented generation arxiv id 2025 2026
8  search_web "Fine-grained Knowledge Enhancement for Retrieval-Augmented Generation" OR "Concise and Sufficient Sub-Sentence Citations" aclanthology.org
9  search_web "ConditionalQA" Sun ACL 2022 OR "AbstentionBench" arxiv 2025 OR "AgriAdviceQA" arxiv
10  search_web "2608.22228" "Prompt-Based Abstention Fails Under Misleading Context" abstract findings limitations
11  search_web "AppRAG: When Relevant Evidence Does Not Apply" openreview OR arxiv URL year abstract
12  search_web "ConditionalQA: A Complex Reading Comprehension Dataset with Conditional Answers" aclanthology.org 2022.acl-long
13  search_web "2609.37469" OR "Relevance Is Not Sufficient Evidence: Detecting Evidence Gaps Before Generation in RAG" arxiv abstract
14  search_web "AgMMU" OR "Agri-Query" OR "AgriRAG" arxiv.org/abs/ 2025 2026
15  search_web "ConditionalQA: A Complex Reading Comprehension Dataset with Conditional Answers" "arxiv.org/abs/" OR "2022.acl-long" exact id
```
