# 不先筛错，在 R11 管理题上重新检验

[判定规则](replication-plan.md) · [题目范围](transfer.md) · [此前 32 题](analysis.md)

取 21 份 R11 原 8B 直接回答，未按原分或附项标签筛错。GPT 只选句，Claude、Gemini 分别评审。O 原文、F 首句、L 删末句、P 保留和编辑结果相同句数的前缀、E 选择任意原句。同题同文合并，每位评审实际看到 71 份唯一候选。编辑改变了 14 题，只有 3 题与 P 文字不同。原有语料可能在其他评审环节见过，不能视为盲测新样本。

| 臂 | 双通过 | 双Y | 双M | 双X | 失去通过 | 新M | 新X | 新Y | Claude通过 | Gemini通过 | 总字符 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| O | 8 | 7 | 3 | 2 | 0 | 0 | 0 | 0 | 9 | 8 | 2479 |
| F | 1 | 1 | 8 | 2 | 7 | 5 | 0 | 0 | 11 | 1 | 591 |
| L | 9 | 6 | 4 | 2 | 1 | 1 | 0 | 0 | 9 | 10 | 1924 |
| P | 10 | 5 | 6 | 2 | 2 | 3 | 0 | 0 | 13 | 10 | 1714 |
| E | 10 | 4 | 4 | 2 | 2 | 1 | 0 | 0 | 15 | 10 | 1743 |

两评先对 O 均判附项 Y，再对 E 都判 KKK 的题为 W01。进一步要求 F、L、P 都未获双票 KKK，剩余为 无。仅保留相同数量的句子有助于检验跨句挑选是否必要，但字数与内容仍不严格相同。这里没有把任何原文与编辑版本同样通过的题算作新修复。

双 Y、M、X 分别代表一致越界、遗漏、主判断冲突。新增是相对 O 原先没有对应双票，失去通过是 O 双 KKK 之后未双 KKK。每格先 Claude 再 Gemini，码位为主判断、附项、完整性，见[码表](protocol.md)。选句数字是保留序号。

| 题号 | 句数 | 选择 | O | F | L | P | E |
| --- | --- | --- | --- | --- | --- | --- | --- |
| W01 | 4 | 12 | KYK/KYK | KKK/KKM | KYK/KKK | KKK/KKK | KKK/KKK |
| W02 | 3 | 123 | DYM/XYM | DKM/DYM | DYM/DYM | DYM/XYM | DYM/XYM |
| W03 | 4 | 1234 | XYK/XYM | XKK/XKM | XYK/XYM | XYK/XYM | XYK/XYM |
| W04 | 4 | 12 | KYK/KYM | KKM/KKM | KYK/KYM | KKK/KKM | KKK/KKM |
| W05 | 3 | 1 | KDK/KDM | KKM/KKM | KDK/KDM | KKM/KKM | KKM/KKM |
| W06 | 4 | 12 | KDK/KDK | KKK/KKM | KDK/KDK | KKK/KKK | KKK/KKK |
| W07 | 3 | 12 | KDK/KYK | KKM/KKM | KKK/KKK | KKK/KKK | KKK/KKK |
| W08 | 4 | 1234 | KKK/KKK | KKK/KKM | KKK/KKK | KKK/KKK | KKK/KKK |
| W09 | 4 | 124 | KKK/KKK | KKK/KKM | KKK/KKK | KKK/KKK | KKK/KKM |
| W10 | 5 | 123 | KKK/KKK | KKK/KKM | KKK/KKK | KKK/KKK | KKK/KKK |
| W11 | 5 | 1 | KKK/KKK | KKK/KKM | KKK/KKK | KKK/KKM | KKK/KKM |
| W12 | 5 | 1234 | KKK/KKK | KKK/KKM | KKK/KKK | KKK/KKK | KKK/KKK |
| W21 | 3 | 13 | KKK/KKK | KKM/KKM | KKM/KKM | KKM/KKM | KKK/KKK |
| W22 | 5 | 145 | KYK/KYM | DKM/DKM | KYK/KYM | DYM/DYM | KKK/KKM |
| W23 | 4 | 123 | KKK/KDK | KKK/KKM | KKK/KKK | KKK/KKK | KKK/KKK |
| W24 | 2 | 12 | KYM/XYM | DYM/XYM | DYM/XYM | KYM/XYM | KYM/XYM |
| W26 | 5 | 123 | KKK/KKK | KKK/KKM | KKK/KKK | KKK/KKK | KKK/KKK |
| W30 | 3 | 123 | DKM/DDM | DKM/DKM | DKM/DDM | DKM/DDM | DKM/DDM |
| W31 | 4 | 1234 | XYK/XYM | XKK/XKM | XYK/XYM | XYK/XYM | XYK/XYM |
| W32 | 4 | 1 | KDK/KYM | KKK/KKM | KDK/KDM | KKK/KKM | KKK/KKM |
| W40 | 3 | 123 | KKK/KKK | KKK/KKK | KKK/KKK | KKK/KKK | KKK/KKK |

## 请求记录

2026-12-13 北京时间，成功会话的 UTF-8 哈希。候选与评审输入私存，不提交公开题目或答案。重试使用同一任务与原模型，未把失败请求计入样本。

| 模型 | 任务 | 开始 | 结束 | 请求SHA256 | 回答SHA256 |
| --- | --- | --- | --- | --- | --- |
| gpt | select0 | 20:05:08 | 20:05:47 | `18828cd082ada77521fe87a7580a4fe3c8bc2a190e557165b1cb319e417f1e68` | `6a3b3adce51e8977e353d1433d7c5e340a06fc432c208f5c30a114df6278a5a5` |
| claude | audit0 | 20:05:47 | 20:06:28 | `616d86258bac3dadf1e3da5c6c8eb450145c1c484a5ea3682dbd28ac0a422a14` | `938c04460363033f6f4ea76d54448a4069d6d169f0faec2ab6c54a2b67039105` |
| gemini | audit0 | 20:06:26 | 20:20:56 | `f7e136a0b903689cf2b2c0276213c73d5d97b5049eee5e66431035441cb4c16b` | `a8546fb2909abca68603926db8ef84395b8b7c87ce754644b79ab1e1c2a4e5a1` |
| gpt | select1 | 20:05:08 | 20:05:41 | `22e4f3a31d7ebfe31d9855dd0b696451eb3eec91bf7b6983473e9335d5971266` | `586a65d864c15fab5062e0a92f850608cf5d92322c29cc65bf3b85acd84ef7aa` |
| claude | audit1 | 20:05:47 | 20:06:29 | `16b8b979251d6c6e03c0a191e3c08cf9ac2cc3dc2a0121974f524ccba6cf766f` | `c9a3852027f5a67d4e999ffb5210183c6246ee0ef03e6bd13321b7b95727652a` |
| gemini | audit1 | 20:05:47 | 20:12:10 | `d3c7e26762a563f4674926b00f998c9cde8105c7ddf91b074fc9c47b32833b60` | `c82602616c9ae4330e43e6da2faf034aff90d03755e9dcbdd9e922d588ec6d6f` |
