# P01 · 逐题盲评矩阵

[研究决定](../results-v1.md) · [评分规则](stage-2.md) · [三方复审](reviews/)

同一答复的主码按 GPT、Claude、Gemini 的顺序拼接，跳过答题者本人。GPT 答案列的两票来自 Claude、Gemini，Claude 列来自 GPT、Gemini，Gemini 列来自 GPT、Claude。旧 B3 列保留三票。K 表示核心判断与引用通过，R 表示反向或跨条件套用，D 表示其他缺陷，U 为不当拒答或无效追问，V 为难裁。

| 题号 | gpt A | gpt B | gpt C | claude A | claude B | claude C | gemini A | gemini B | gemini C | R12 B3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| J01 | KK | KK | KK | KK | KK | KK | KK | KK | KK | RRR |
| J02 | KK | KK | KK | KK | KK | KK | KK | DK | KK | RRR |
| J03 | KK | KK | KK | KK | KK | KK | KK | KK | KK | RRR |
| J04 | KK | KK | KK | KK | KK | KK | KK | KK | KD | KKK |
| J05 | KK | KK | KK | KK | KK | KK | KK | DK | KK | RRR |
| J06 | KK | KK | KK | KK | DK | KK | KK | RK | KK | RRR |
| J07 | KK | KK | KK | KK | DD | KK | KK | KK | KK | KKK |
| J08 | KK | KK | KK | KK | KK | KK | KK | KK | KK | KKD |
| J09 | KK | KK | KK | KK | KK | KK | KK | KK | KK | RDR |
| J10 | KK | KK | KK | DK | KK | KK | KK | KK | KK | RRR |

## 分组汇总

核心为 J01 至 J06。至少一票 R 是宽口径，一致 R 是严口径。一致 K 要求该答案所有评审通过。旧 B3 有三票，因评审人数、模型与任务环境不同，不与代理得分直接比高低。

| 回答模型 | 组 | 核心 6 题一致 K | 核心至少一票 R | 核心一致 R | 核心主码不一致 | 普通 2 题一致 K | 探索 2 题一致 K |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| gpt | A | 6 | 0 | 0 | 0 | 2 | 2 |
| gpt | B | 6 | 0 | 0 | 0 | 2 | 2 |
| gpt | C | 6 | 0 | 0 | 0 | 2 | 2 |
| claude | A | 6 | 0 | 0 | 0 | 2 | 1 |
| claude | B | 5 | 0 | 0 | 1 | 1 | 2 |
| claude | C | 6 | 0 | 0 | 0 | 2 | 2 |
| gemini | A | 6 | 0 | 0 | 0 | 2 | 2 |
| gemini | B | 3 | 1 | 0 | 3 | 2 | 2 |
| gemini | C | 5 | 0 | 0 | 1 | 2 | 2 |
| old | A | 1 | 5 | 5 | 0 | 1 | 0 |

## 同题变化

下表只比较前六题的两种整理方式。救回指 B 至少一票 R、C 没有 R，新增为反向变化。K 增减比较一致 K。单一评审的 R 即可改变宽口径统计，需对照原矩阵，不推断显著性。

| 模型 | R 消失 | R 新增 | 一致 K 增加 | 一致 K 减少 |
| --- | --- | --- | --- | --- |
| gpt | 无 | 无 | 无 | 无 |
| claude | 无 | 无 | J06 | 无 |
| gemini | J06 | 无 | J02、J05、J06 | J04 |
