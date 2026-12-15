# 三个强模型为什么没能及时纠偏？

本次分开复盘了两个问题。建议先读第二项。各原稿在互评前单独锁定，讨论摘要另列。以下均为阶段意见，项目路线和实验流程尚未变更。

## 第二项 · 协作架构与决策

[讨论版结论](2-discussion.md) · [共同事实简报](2-brief.md) · [运行与校验](audit.md)

| 模型 | 独立结论 | 互评后 |
| --- | --- | --- |
| GPT 6.3 Astra High | [汇总者如何决定继续](2-solo-gpt.md) | [区分没发现与没采纳](2-debate-gpt.md) |
| Claude Opus 5.5 | [简报如何限制可回答的问题](2-solo-claude.md) | [改变判断的理由](2-debate-claude.md) |
| Gemini 4 Neon High | [谁能否决立项前提](2-solo-gemini.md) | [对另外两份的回应](2-debate-gemini.md) |

### 主持人另查的历史记录

这次核查未送入三方讨论。它有助于区分“没意识到局限”和“意识到了，但后续决策仍依赖代理结果”。

1. [P01 结论](https://github.com/ShiinaHikariJ/bee-qa-lab/blob/d21713fc88ba4bcdf70c9205b02c960413bb8407/experiments/P01/results-v1.md#L47)已说明验证旧模型能否修复错误需要同模型复核。
2. [P03 后续建议](https://github.com/ShiinaHikariJ/bee-qa-lab/blob/d21713fc88ba4bcdf70c9205b02c960413bb8407/experiments/P03/results.md#L28)和[P05 后续建议](https://github.com/ShiinaHikariJ/bee-qa-lab/blob/d21713fc88ba4bcdf70c9205b02c960413bb8407/experiments/P05/results.md#L32)都写过先在其他评测中取得稳定改善，再考虑小规模 8B 验证。这可用于筛选特定候选，但不能回答目标模型的问题有多严重、缺哪类证据、强模型上的排序能否迁移。这两处是当时的建议，不能据此断言所有轮次都有同一硬性规定。
3. [P19 结果](https://github.com/ShiinaHikariJ/bee-qa-lab/blob/d21713fc88ba4bcdf70c9205b02c960413bb8407/experiments/P19/results.md#L14)明确保留不可达的预设门槛。按原计划报分是合理的。基线已达 18/20 后，净增 3 题已不可能，该结果就不能用来判断 8B 上还有多少改善空间。报告只建议继续检索对照，未证明这种对照足以给 8B 选方案。

## 第一项 · 研究路线复盘

[讨论版结论](1-discussion.md) · [共同事实简报](1-brief.md)

| 模型 | 独立稿 | 匿名互评 |
| --- | --- | --- |
| GPT 6.3 Astra High | [区分证据缺失与错用](1-solo-gpt.md) | [固定预算与替换对照](1-debate-gpt.md) |
| Claude Opus 5.5 | [拆开检索、阅读、评分误差](1-solo-claude.md) | [收缩首轮规模](1-debate-claude.md) |
| Gemini 4 Neon High | [优先视觉与箱档](1-solo-gemini.md) | [撤回立即转向建议](1-debate-gemini.md) |

原文中个别表述应结合分母理解。P01 的五题错误来自定向六题。P06 的补齐按标注指定，没有专家定标保证。P13 的 8/12 属于模拟记录与单图核查并列的复合任务。P19 的 10/24 来自换目标的检索诊断，单词与双词都为 10/24。既不能把这些读数当作 8B 实测，也不能说全部旧实验都被天花板限制。
