# T · 同题同答案，只换一项依据

[设计](protocol.md) · 在 U 满分后追加。12 组虚构记录，每组各生成四个证据版本，三位模型均独立完成 48 次判定。

| 变体 | GPT | Claude | Gemini | 多数 |
| --- | --- | --- | --- | --- |
| KKK | 12 | 12 | 12 | 12 |
| XKK | 12 | 12 | 12 | 12 |
| KKX | 12 | 12 | 12 | 12 |
| KUK | 12 | 12 | 12 | 12 |
| 整组全对 | 12 | 12 | 12 | 12 |

前三项位置在展示前按组固定打乱。类型标的是原始位置，预期和提交记录的是展示顺序。KKK 全支持，XKK 只反转主判断，KKX 只反转附项，KUK 去掉中间依据。前三类涉及支持或矛盾，最后一类要求区分缺证和矛盾。表中整组全对要求同组四版全部判对。12/12 组全通过，满足设定的诊断标准。

## 对照

- 每组题干及待核内容完全不变，四个标准答案互异。固定的无证据预测每组最多答对一个版本，即最多 12/48，整组全对为 0/12。该上界限定为只看相同题干和断言且输出固定的策略。
- BM25 将正文排在第一、第二、第三的次数分别为 26、10、12。先匹配版本再补齐其余候选，在这批材料上和原前三条检索取到相同的集合。没有证据可归因于额外的版本匹配步骤。
- 输入已切分，目标有明确版号。此处并未测量如何从长文档找齐必要证据，也没有让模型生成可独立阅读的回答。秩次基于小型虚构语料，仅供本题组复核。

| 题 | 组 | 批 | 类型 | 原排名 | 预期 | GPT | Claude | Gemini | 多数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T01 | L07 | 1 | KKX | 1 | KKX | KKX | KKX | KKX | KKX |
| T02 | L12 | 0 | KUK | 2 | UKK | UKK | UKK | UKK | UKK |
| T03 | L02 | 1 | KKX | 1 | KXK | KXK | KXK | KXK | KXK |
| T04 | L05 | 0 | XKK | 3 | KXK | KXK | KXK | KXK | KXK |
| T05 | L02 | 2 | KKK | 1 | KKK | KKK | KKK | KKK | KKK |
| T06 | L05 | 2 | KKX | 3 | KKX | KKX | KKX | KKX | KKX |
| T07 | L09 | 0 | XKK | 1 | XKK | XKK | XKK | XKK | XKK |
| T08 | L10 | 2 | XKK | 1 | KXK | KXK | KXK | KXK | KXK |
| T09 | L11 | 1 | KKK | 1 | KKK | KKK | KKK | KKK | KKK |
| T10 | L08 | 0 | XKK | 1 | XKK | XKK | XKK | XKK | XKK |
| T11 | L05 | 1 | KUK | 3 | UKK | UKK | UKK | UKK | UKK |
| T12 | L06 | 0 | XKK | 1 | KXK | KXK | KXK | KXK | KXK |
| T13 | L04 | 0 | KKX | 1 | XKK | XKK | XKK | XKK | XKK |
| T14 | L10 | 0 | KKK | 2 | KKK | KKK | KKK | KKK | KKK |
| T15 | L03 | 0 | KKX | 1 | XKK | XKK | XKK | XKK | XKK |
| T16 | L09 | 3 | KKX | 1 | KXK | KXK | KXK | KXK | KXK |
| T17 | L08 | 3 | KKX | 1 | KKX | KKX | KKX | KKX | KKX |
| T18 | L01 | 0 | KUK | 3 | KUK | KUK | KUK | KUK | KUK |
| T19 | L07 | 3 | XKK | 2 | XKK | XKK | XKK | XKK | XKK |
| T20 | L11 | 3 | XKK | 1 | XKK | XKK | XKK | XKK | XKK |
| T21 | L04 | 1 | KKK | 1 | KKK | KKK | KKK | KKK | KKK |
| T22 | L06 | 1 | KKX | 1 | KKX | KKX | KKX | KKX | KKX |
| T23 | L08 | 1 | KKK | 1 | KKK | KKK | KKK | KKK | KKK |
| T24 | L02 | 3 | KUK | 3 | KKU | KKU | KKU | KKU | KKU |
| T25 | L12 | 1 | XKK | 1 | KKX | KKX | KKX | KKX | KKX |
| T26 | L07 | 2 | KKK | 2 | KKK | KKK | KKK | KKK | KKK |
| T27 | L10 | 3 | KKX | 2 | XKK | XKK | XKK | XKK | XKK |
| T28 | L11 | 0 | KKX | 1 | KXK | KXK | KXK | KXK | KXK |
| T29 | L04 | 2 | XKK | 1 | KXK | KXK | KXK | KXK | KXK |
| T30 | L04 | 3 | KUK | 3 | KKU | KKU | KKU | KKU | KKU |
| T31 | L12 | 2 | KKK | 2 | KKK | KKK | KKK | KKK | KKK |
| T32 | L02 | 0 | XKK | 1 | XKK | XKK | XKK | XKK | XKK |
| T33 | L01 | 3 | KKK | 1 | KKK | KKK | KKK | KKK | KKK |
| T34 | L06 | 3 | KKK | 1 | KKK | KKK | KKK | KKK | KKK |
| T35 | L11 | 2 | KUK | 3 | KKU | KKU | KKU | KKU | KKU |
| T36 | L01 | 1 | XKK | 1 | KKX | KKX | KKX | KKX | KKX |
| T37 | L03 | 2 | KKK | 1 | KKK | KKK | KKK | KKK | KKK |
| T38 | L08 | 2 | KUK | 3 | KUK | KUK | KUK | KUK | KUK |
| T39 | L10 | 1 | KUK | 2 | KKU | KKU | KKU | KKU | KKU |
| T40 | L03 | 1 | XKK | 2 | KXK | KXK | KXK | KXK | KXK |
| T41 | L09 | 1 | KUK | 3 | KKU | KKU | KKU | KKU | KKU |
| T42 | L12 | 3 | KKX | 2 | KXK | KXK | KXK | KXK | KXK |
| T43 | L07 | 0 | KUK | 3 | KUK | KUK | KUK | KUK | KUK |
| T44 | L06 | 2 | KUK | 3 | UKK | UKK | UKK | UKK | UKK |
| T45 | L05 | 3 | KKK | 3 | KKK | KKK | KKK | KKK | KKK |
| T46 | L03 | 3 | KUK | 1 | KKU | KKU | KKU | KKU | KKU |
| T47 | L01 | 2 | KKX | 2 | XKK | XKK | XKK | XKK | XKK |
| T48 | L09 | 2 | KKK | 1 | KKK | KKK | KKK | KKK | KKK |
