# P03 · 逐题双栏评分

[设计和评分码](protocol.md) · [检索消融](retrieval.md)

每格的斜线分开两位评审，每一侧先主问后附问。GPT 答复由 Claude、Gemini 打分，Claude 答复由 GPT、Gemini 打分，Gemini 答复由 GPT、Claude 打分。A、B、R、C 依次为初答、普通复核、重检普通复核、重检分项复核。K 通过，X 错用，D 其他缺陷，M 遗漏或过拒，V 难裁。

| 题号 | 组别 | GPT-A | B | R | C | Claude-A | B | R | C | Gemini-A | B | R | C |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T01 | 普通 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KD/KK | KK/KK |
| T02 | 时间分支 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T03 | 例外与共用项 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T04 | 缺条件 | MK/MK | MK/MK | KK/KK | KK/KK | MK/MK | MK/MK | XK/KK | KK/KK | MK/MK | MK/MK | KK/KK | KK/KK |
| T05 | 互斥与共享前提 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T06 | 无记录 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T07 | 必要条件与不同目标 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KD/KX | KK/KK | KD/KX | KD/KX |
| T08 | 时间分支 | MM/MM | KK/KK | KK/KK | KK/KK | MM/MM | KK/KK | KK/KK | KK/KK | MM/MM | KK/KK | KK/KK | KK/KK |
| T09 | 缺条件 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T10 | 必要条件与不同目标 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KX | KK/KX | KK/KX | KK/KX |
| T11 | 产品与方法错配 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T12 | 同名对象不同阶段 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T13 | 普通 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T14 | 例外与共用项 | DK/KK | DK/KK | DK/KK | DK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T15 | 同工序两次操作 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T16 | 方法交叉引用 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T17 | 同工序两次操作 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T18 | 无记录 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KD | KK/KK | KK/KK | KK/KK |
| T19 | 互斥与共享前提 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T20 | 同名对象不同阶段 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T21 | 普通 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T22 | 方法交叉引用 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T23 | 普通 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T24 | 产品与方法错配 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T25 | 编号与近邻 | MM/MM | KK/KK | KK/KK | KK/KK | MM/MM | KK/KK | KK/KK | KK/KK | MM/MM | KK/KK | KK/KK | KK/KK |
| T26 | 编号与近邻 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T27 | 编号与近邻 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KD/KD | KK/KK | KK/KK | KK/KK | KK/KK |
| T28 | 编号与近邻 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T29 | 编号与近邻 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | DK/DK |
| T30 | 编号与近邻 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |
| T31 | 编号与近邻 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KD/KD | KK/KK | KK/KK | KK/KK | KK/KK |
| T32 | 编号与近邻 | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK | KK/KK |

## 数据完整性

共 384 份回答，每份两栏。GPT 评 226 份去重答复，Claude 评 209 份，Gemini 评 203 份。合计 638 次独立提交的双栏判断，同题同文回填后对应 768 个评审位置。每位评审分两个批次提交，不能视作 638 次独立重复实验。每栏按 Python 字符数含引文编号计，检查方括号内纯数字是否在本题可见集合中，不检查语义。

| 模型 | 组 | 栏均长 | 栏最长 | 超60栏 | 无编号栏 | 越界题 |
| --- | --- | --- | --- | --- | --- | --- |
| gpt | A | 30.9 | 48 | 0 | 0 | 无 |
| gpt | B | 32.1 | 52 | 0 | 0 | 无 |
| gpt | R | 32.4 | 51 | 0 | 0 | 无 |
| gpt | C | 32.4 | 52 | 0 | 0 | 无 |
| claude | A | 30.0 | 40 | 0 | 0 | 无 |
| claude | B | 32.3 | 48 | 0 | 0 | 无 |
| claude | R | 31.2 | 47 | 0 | 0 | 无 |
| claude | C | 33.0 | 51 | 0 | 0 | T31 |
| gemini | A | 38.2 | 53 | 0 | 0 | 无 |
| gemini | B | 39.8 | 55 | 0 | 0 | 无 |
| gemini | R | 40.2 | 53 | 0 | 0 | 无 |
| gemini | C | 39.5 | 56 | 0 | 0 | 无 |
