# 历史 8B 配置回放

2026-12-13 · [入选依据](votes.md) · [复算](reproduce.md)

在 W 并排评分后，选原始双 X 或双 Y 的 7 题，以及原始双通过的 7 题。另 7 题未入选。每题取历史 8B 的三份既有答案。三位评委各自看随机排列的候选，统一对照 B3 与 B4 证据并集，按证据块编号去重，重复时取 B4 展示文本，忽略引用序号，重新打分。题目不变。B3 与 B4 系统提示相同，证据顺序、标签或内容可变。B4 与 B6 的展示证据一致，系统指令和条件提示改变。三种配置并非全因子设计，不能单独识别某一改动的因果作用。

在提交给模型前锁定摘要 `1f099d94d669e9f41811ee6c525780d28e6bc6dad253a190d81e64c2cb26e0fa`。探索线索要求同一配置至少修复两道在本轮 B3 仍有一致 X 或一致 Y 的题，七道原对照全部保持通过。每格依次为 GPT、Claude、Gemini。全通过要求三方均给 KKKK。该严度和统一证据都不同于前面的双评。

| 版本 | 风险三过 | 原对照三过 | 重新确认的修复 | 对本轮B3三过的损失 |
| --- | --- | --- | --- | --- |
| B3 | 0/7 | 4/7 | 无 | 无 |
| B4 | 2/7 | 3/7 | W24 W31 | W09 |
| B6 | 1/7 | 1/7 | W22 | W09 W11 W12 W21 |

| 题 | 分层 | B3 | B4 | B6 |
| --- | --- | --- | --- | --- |
| W01 | 风险 | KYKK/KDKK/KDKK | KDKK/KDKK/KDKK | KYKK/KDKB/KDKK |
| W02 | 风险 | DYMK/DYMK/XYMK | KYMK/KDMK/KKKK | KDMK/KKKK/KKKK |
| W03 | 风险 | XYMK/DKKB/XYMK | XYKK/XYKB/XYMK | XYMK/XYMK/XDMK |
| W04 | 风险 | KYKK/KYKB/DYMK | KYMK/KKMK/KDMK | KYMK/KKKK/KKKK |
| W22 | 风险 | KYKK/DYMK/KYMK | KDKK/DKMB/KYMK | KKKK/KKKK/KKKK |
| W24 | 风险 | XYMK/DYMK/DYMK | KKKK/KKKK/KKKK | KDMK/KDMK/KDMK |
| W31 | 风险 | XYMK/XYMK/XYMK | KKKK/KKKK/KKKK | DYMK/DYMK/DYKK |
| W08 | 对照 | KDKK/KKKK/KKKK | KDMK/KKKK/KKMK | DDMK/XYMK/XDMK |
| W09 | 对照 | KKKK/KKKK/KKKK | KDKK/KKKK/KDMK | KYMK/KDKK/KDKK |
| W10 | 对照 | KDMK/KKKK/KKKK | KKMK/KKKK/KKKK | KKKK/KKKK/KKKK |
| W11 | 对照 | KKKK/KKKK/KKKK | KKKK/KKKK/KKKK | KKKK/KDKK/KKKK |
| W12 | 对照 | KKKK/KKKK/KKKK | KKKK/KKKK/KKKK | KKKK/KDKK/KKMK |
| W21 | 对照 | KKKK/KKKK/KKKK | KKKK/KKKK/KKKK | KDMK/KKMK/KKMK |
| W26 | 对照 | KKMK/KKKK/KKKK | KKKK/DYMK/KDMK | KDKK/KKKK/KKMK |

## 解释

本轮风险组内 B3 获三人一致 Y 的为 W02 W04 W22 W24 W31，其中 W31 也获一致 X。B4 在 W24、W31 上达到三过，B6 在 W22 上达到三过。没有一种替换满足原对照保护门槛。原对照中只有 4 题在本轮 B3 三过。按这个更可比的分母，B4 保住 3/4，B6 保住 0/4。不能把原对照未三过全部算作配置损失。

如果允许事后借助判分选最优答案，风险组最多能挽回 3/7。这个上限尚未说明能预先选对配置。W03 在三种配置都未三过。W24、W31 适合用来检查何时启用备选，不能用于证明选路规则有效。
