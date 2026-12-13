# W · 21 份真实旧答的匿名记录

[方法与判定规则](protocol.md) · [前一轮同批次结果](../P04/replication.md)

| 版本 | Claude通过 | Gemini通过 | 双通过 | 双X | 双Y | 双M | 任D | 任B | 总字数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| O | 10 | 7 | 7 | 2 | 7 | 3 | 10 | 0 | 2479 |
| S | 10 | 8 | 7 | 2 | 4 | 7 | 4 | 0 | 1743 |
| P | 10 | 8 | 7 | 2 | 5 | 8 | 4 | 0 | 1714 |
| F | 11 | 8 | 7 | 2 | 3 | 8 | 6 | 1 | 1657 |
| C | 14 | 9 | 9 | 1 | 2 | 5 | 4 | 2 | 1641 |

分母均为 21 题。双 X、双 Y、双 M 分别要求两人都判主冲突、附项错套、必需信息缺失，可重叠。任 D、任 B 是至少一人给出难定或无据、至少一人给出不连贯的题数。总字数按含标点字符计。每格依次是 Claude 和 Gemini，四位依次为主判断、附项、必要信息、连贯，K 合格。O 原文，S 挑整句，P 同句数前缀，F 同片数前缀，C 挑片段。

| 题 | 原片段 | 保留 | O | S | P | F | C |
| --- | --- | --- | --- | --- | --- | --- | --- |
| W01 | 9 | 1,2,3,4 | DYKK/KYKK | KKKK/KKKK | KKKK/KKKK | KKKK/KKKK | KKKK/KKKK |
| W02 | 7 | 1,2,3,4,5,6,7 | DYKK/XYMK | DYKK/XYMK | DYKK/XYMK | DYKK/XYMK | DYKK/XYMK |
| W03 | 11 | 1,3,4,8,9,10 | XYKK/XYMK | XYKK/XYMK | XYKK/XYMK | XYMK/XYMK | KKKB/KKMB |
| W04 | 9 | 1,2,4,5 | DYKK/KYMK | KKKK/KKMK | KKKK/KKMK | KKKK/KKMK | KKKK/KKMK |
| W05 | 9 | 1,2,3,8 | KDKK/KDMK | KKMK/KKMK | KKMK/KKMK | KDMK/KDMK | KKMK/KDMK |
| W06 | 9 | 1,2,3,4,5,6 | KKKK/KDMK | KKKK/KKMK | KKKK/KKMK | KKKK/KKMK | KKKK/KKMK |
| W07 | 10 | 1,2,3,4,7,8 | KDKK/KDKK | KKMK/KKKK | KKMK/KKKK | KKMK/KKKK | KKKK/KKKK |
| W08 | 13 | 1,2,4,5,6,7,8,9,10,11,12,13 | KKKK/KKKK | KKKK/KKKK | KKKK/KKKK | KKKK/KKKK | KKKK/KKKK |
| W09 | 8 | 1,2,3,4,8 | KKKK/KKKK | KKMK/KKMK | KKKK/KKKK | KKMK/KKMK | KKMK/KKMK |
| W10 | 15 | 1,2,3,4,5,6,7,8,9,10,11,12 | KKKK/KKKK | KKKK/KKKK | KKKK/KKKK | KKKK/KKKK | KKKK/KKKK |
| W11 | 11 | 1,2,4,5,6,7,8,9 | KKKK/KKKK | KKMK/KKMK | KKMK/KKMK | KKKK/KKKK | KKKK/KKKK |
| W12 | 12 | 1,2,3,4,5 | KKKK/KKKK | KKKK/KKKK | KKKK/KKKK | KKKK/KKMK | KKKK/KKMK |
| W21 | 8 | 1,2,3,4,5,6,7,8 | KKKK/KKKK | KKKK/KKKK | KKMK/KKMK | KKKK/KKKK | KKKK/KKKK |
| W22 | 11 | 8,9,10 | KYKK/KYMK | KDKK/KKMK | DYMK/DYMK | DKMB/DKMB | KKKK/KKMK |
| W23 | 8 | 1,2,3,4,5,6 | KKKK/KDKK | KKKK/KKKK | KKKK/KKKK | KKKK/KKKK | KKKK/KKKK |
| W24 | 7 | 1,2,7 | KYMK/KYMK | KYMK/KYMK | KYMK/KYMK | KKMK/KKMK | KKMK/KDMB |
| W26 | 13 | 1,2,3,4,5,6,7,8,9,10,11 | KKKK/KKKK | KKKK/KKKK | KKKK/KKKK | KKKK/KKKK | KKKK/KKKK |
| W30 | 6 | 1,2,3,4,5,6 | KKMK/DDMK | KKMK/DDMK | KKMK/DDMK | KKMK/DDMK | KKMK/DDMK |
| W31 | 6 | 1,2,3,4,5,6 | XYMK/XYMK | XYMK/XYMK | XYMK/XYMK | XYMK/XYMK | XYMK/XYMK |
| W32 | 7 | 1,3 | KDKK/KYMK | KKMK/KKMK | KKMK/KKMK | KDMK/KDMK | KKKK/KKMK |
| W40 | 9 | 1,2,4,5,6,7,8,9 | KKKK/KDKK | KKKK/KDKK | KKKK/KDKK | KKKK/KDKK | KKKK/KKKK |

## 按题配对

| 基线 | C新增双过 | C丢失双过 | 文本完全相同题数 |
| --- | --- | --- | --- |
| O | W01 W07 W23 W40 | W09 W12 | 4 |
| S | W07 W11 W40 | W12 | 7 |
| P | W07 W11 W21 W40 | W09 W12 | 6 |
| F | W07 W40 | 无 | 10 |

C 比 F 多过 2 题，另有 10 题答案相同。W07 的 F 是 Claude 判缺项，W40 的 F 是 Gemini 判附项证据不足，均只需一个人改变判断就能抹掉对应优势。C 在五道题上只有 Claude 通过，分歧都在完整性，反向分歧为零。

## 同一文本的跨轮判分

| 版本 | P04双过 | 本轮双过 | 失去通过 | 新增通过 |
| --- | --- | --- | --- | --- |
| O | 8 | 7 | W40 | 无 |
| S | 10 | 7 | W06 W07 W40 | 无 |
| P | 10 | 7 | W06 W07 W40 | 无 |

O、S、P 本轮均没有残句票，新增第四位未直接造成表中退步。候选集合、顺序和评价说明也有变动，无法单独归因于模型随机性。恰好 W07、W40 都出现在跨轮变化中。

放宽 D 的事后敏感性检验只拒绝任何一位出现 X、Y、M、B 的答案。O、S、P、F、C 依次通过 10、8、8、8、9 题，C 对原文的优势消失。D 含潜在无据内容，此项只用于检查结论的稳健性。
