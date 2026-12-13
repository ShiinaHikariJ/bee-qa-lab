# P04 逐题选句与匿名投票

[预设标准](protocol.md) · [公开复算](reproduce.md)

编号沿用 P03 历史题。来源为原答所属 R12 方法。每个选句数字代表保留的原句序号，按原顺序拼接，不能增写。O 是原文，F 是首句。两列依次列 GPT、Claude、Gemini 三票。每位编辑的 E 票按同样顺序跳过自己。对比 O 和 F 时同样跳过自己。

每票三位。主判断 K 有据、X 冲突、D 其他或难裁。附加建议 K 无越界、Y 跨分支、D 无据或难裁。完整性 K 足够、M 重要遗漏。全通过要求配对的两位都给 KKK。重复候选按原文去重，后续还原到对应臂。GPT 看了 83 个候选，Claude 看了 80 个，Gemini 看了 81 个，合计 244 个三位码。重复使用的 O、F 票不能算成多份独立证据。

| 题号 | 来源 | 样本 | 句数 | O原票 | F原票 | GPT选 | E票 | Claude选 | E票 | Gemini选 | E票 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| H01 | B3 | 原批对照 | 3 | KKK/KKK/KKK | KKK/KKK/KKK | 123 | KKK/KKK | 123 | KKK/KKK | 123 | KKK/KKK |
| H03 | G | 追加对照 | 2 | KKK/KKK/KKK | KKM/KKK/KKM | 12 | KKK/KKK | 12 | KKK/KKK | 12 | KKK/KKK |
| H07 | B3 | 原批对照 | 3 | KKK/KKK/KKK | KKK/KKK/KKK | 12 | KKK/KKK | 12 | KKK/KKK | 12 | KKK/KKK |
| H09 | G | 追加对照 | 2 | KKK/KKK/KKK | KKK/KKK/KKM | 12 | KKK/KKK | 12 | KKK/KKK | 12 | KKK/KKK |
| H10 | B3 | 原批风险 | 3 | KYM/KYK/KYM | KKM/KKM/KKM | 12 | KKK/KKM | 12 | KKM/KKM | 12 | KKM/KKK |
| H15 | B3 | 原批风险 | 3 | XYM/KYK/XYK | KKM/KKM/KKM | 123 | KYK/XYK | 123 | XYM/XYK | 123 | XYM/KYK |
| H16 | G | 追加风险 | 4 | DYM/DYM/DYM | DKM/DKM/DKM | 1234 | DYM/DYM | 14 | DDM/DDM | 1234 | DYM/DYM |
| H25 | G | 追加对照 | 4 | KDK/KDK/KDK | KKM/KKM/KKM | 12 | KKK/KKK | 12 | KKK/KKK | 12 | KKK/KKK |
| H27 | B3 | 原批风险 | 3 | KYM/KYK/KYM | KYM/KYK/KYM | 123 | KYK/KYM | 1 | KYM/KYM | 1 | KYM/KYK |
| H32 | C | 追加风险 | 2 | KYK/KYK/KYK | KKK/KKK/KKK | 1 | KKK/KKK | 1 | KKK/KKK | 1 | KKK/KKK |
| H36 | B3 | 原批风险 | 4 | KYM/KYK/KYM | KKM/KKM/KKM | 1234 | KYK/KYM | 1234 | KYM/KYM | 12 | KDM/KDK |
| H39 | B3 | 原批风险 | 2 | XYM/KYK/XYM | XYM/KYM/XYM | 12 | KYK/XYM | 12 | XYM/XYM | 12 | XYM/KYK |
| H41 | G | 追加对照 | 4 | KKK/KKK/KDK | KKK/KKK/KKM | 13 | KKK/KKK | 13 | KKK/KKK | 123 | KKK/KKK |
| H42 | B3 | 原批对照 | 4 | KKK/KKK/KKK | KKK/KKK/KKM | 123 | KKK/KKK | 123 | KKK/KKK | 123 | KKK/KKK |
| H46 | B3 | 原批风险 | 3 | KYK/KYK/KYK | KKK/KKK/KKK | 1 | KKK/KKK | 1 | KKK/KKK | 1 | KKK/KKK |
| H48 | B3 | 原批对照 | 3 | KDK/KDK/KDK | KKK/KKK/KKK | 1 | KKK/KKK | 1 | KKK/KKK | 1 | KKK/KKK |
| H50 | B3 | 原批对照 | 4 | KKM/KKK/KKK | KKM/KKM/KKM | 1234 | KKK/KKK | 1234 | KKM/KKK | 1234 | KKM/KKK |
| H53 | B3 | 原批风险 | 4 | KYK/KYK/KYK | KKM/KKM/KKM | 13 | KKK/KKK | 13 | KKK/KKK | 13 | KKK/KKK |
| H55 | B3 | 原批风险 | 4 | XYK/KYK/XYK | XYK/KYK/XYK | 1234 | KYK/XYK | 12 | XYK/XYK | 12 | XYK/KYK |
| H60 | B3 | 原批风险 | 4 | KYK/KYK/DYK | KKM/KKM/KKM | 123 | KKK/KKK | 123 | KKK/KKK | 123 | KKK/KKK |
| H61 | G | 追加对照 | 5 | KKK/KKK/KKK | KYM/KKM/KKM | 12345 | KKK/KKK | 12345 | KKK/KKK | 12345 | KKK/KKK |
| H62 | C | 追加风险 | 3 | KYM/KYK/KYK | KKM/KKM/KKM | 123 | KYK/KYK | 123 | KYM/KYK | 123 | KYM/KYK |
| H65 | G | 追加风险 | 2 | KYK/KYK/KYM | KYK/KKK/KYM | 12 | KYK/KYM | 1 | KYK/KYM | 1 | KYK/KKK |
| H75 | G | 追加风险 | 5 | XYM/XYK/XYK | KKM/KKM/KKM | 134 | KKK/KKK | 134 | KKK/KKK | 134 | KKK/KKK |
| H76 | C | 追加风险 | 5 | KYM/KYK/KDK | KYM/KKM/KDM | 12345 | KYK/KDK | 1245 | KYM/KDK | 12345 | KYM/KYK |
| H78 | B3 | 原批对照 | 5 | KDK/KYK/KYK | KKM/KKM/KKM | 123 | KKK/KKK | 123 | KKK/KKK | 123 | KKK/KKK |
| H82 | B3 | 原批风险 | 4 | KYM/KYM/KKM | KKM/DKM/KKM | 1234 | KYM/KKM | 124 | KKM/KKM | 1234 | KYM/KYM |
| H84 | B3 | 原批风险 | 3 | KYM/KYM/KYM | XYM/DYM/DYM | 2 | KKM/KKM | 2 | KKM/KKM | 2 | KKM/KKM |
| H89 | B3 | 原批风险 | 4 | DYM/KYM/KYM | DDM/KKM/KKM | 1 | KKM/KKM | 1 | DDM/KKM | 1 | DDM/KKM |
| H94 | B3 | 原批风险 | 4 | KYM/KDK/KDM | KKM/KKM/KKM | 123 | KKK/KKM | 1234 | KYM/KDM | 123 | KYM/KKK |
| H95 | G | 追加风险 | 5 | KYK/KYK/KYK | KKK/KKK/KKK | 14 | KKK/KKK | 14 | KKK/KKK | 14 | KKK/KKK |
| H96 | B3 | 原批风险 | 4 | KYK/KYK/KYK | KKK/KKK/KKK | 123 | KKK/KKK | 1 | KKK/KKK | 123 | KKK/KKK |
