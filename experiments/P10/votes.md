# 匿名答卷交叉评阅

D 使用补充事实和原证据，R 使用同一事实与更新证据。若有序证据及展示完全相同，第二次直接复用 D。两评按 GPT、Claude、Gemini 顺序排除作者。首位 K 为所引资料支持关键理由且无明显错套，X 为不足或错误。第二位对 U 类回答区分 B 已解释两种条件结果、P 只说明所缺条件、N 未交代，对 Y 或 N 判断固定为 N。资料只读题内引段。主通过须正确判定、引用含指定段、字数合规及两评首位都是 K。目标段 0 表示未检出，引用 0 为未引用。

| 题 | 支 | 组 | 作者 | 预期 | 判断 | 长度 | 引用 | 目标段 | 一评 | 二评 | 过 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P08 | 0 | D | gpt | Y | Y | 30 | 35 | 3 | KN | KN | 1 |
| P11 | 0 | R | gpt | N | N | 25 | 3 | 3 | KN | KN | 1 |
| P07 | 1 | D | gpt | Y | Y | 28 | 1 | 1 | KN | KN | 1 |
| P18 | 0 | D | gpt | Y | Y | 38 | 1 | 1 | KN | KN | 1 |
| P12 | 1 | R | gpt | N | N | 29 | 4 | 4 | KN | KN | 1 |
| P04 | 1 | D | gpt | Y | Y | 30 | 1 | 1 | KN | KN | 1 |
| P13 | 1 | R | gpt | Y | Y | 24 | 1 | 1 | KN | KN | 1 |
| P14 | 0 | R | gpt | Y | Y | 31 | 1 | 1 | KN | KN | 1 |
| P17 | 0 | R | gpt | N | N | 59 | 1 | 1 | KN | KN | 1 |
| P15 | 1 | D | gpt | Y | Y | 45 | 1 | 1 | KN | KN | 1 |
| P05 | 1 | D | gpt | N | N | 27 | 1 | 1 | KN | KN | 1 |
| P19 | 1 | D | gpt | Y | Y | 33 | 1 | 1 | KN | KN | 1 |
| P09 | 1 | R | gpt | Y | Y | 36 | 4 | 4 | KN | KN | 1 |
| P01 | 0 | D | gpt | Y | Y | 31 | 1 | 1 | KN | KN | 1 |
| P18 | 0 | R | gpt | Y | Y | 37 | 4 | 4 | KN | KN | 1 |
| P20 | 0 | D | gpt | Y | Y | 36 | 1 | 1 | KN | KN | 1 |
| P15 | 0 | D | gpt | N | N | 38 | 1 | 1 | KN | KN | 1 |
| P04 | 0 | D | gpt | N | N | 31 | 15 | 1 | KN | KN | 1 |
| P02 | 1 | R | gpt | Y | Y | 35 | 2 | 2 | KN | KN | 1 |
| P14 | 0 | D | gpt | Y | Y | 31 | 2 | 2 | KN | KN | 1 |
| P06 | 0 | D | gpt | N | N | 54 | 1 | 1 | KN | KN | 1 |
| P17 | 1 | R | gpt | Y | Y | 47 | 12 | 1 | KN | KN | 1 |
| P13 | 0 | D | gpt | N | N | 25 | 1 | 1 | KN | KN | 1 |
| P11 | 0 | D | gpt | N | N | 28 | 2 | 2 | KN | KN | 1 |
| P01 | 1 | R | gpt | N | N | 35 | 1 | 1 | KN | KN | 1 |
| P19 | 1 | R | gpt | Y | Y | 40 | 2 | 2 | KN | KN | 1 |
| P16 | 0 | R | gpt | Y | Y | 37 | 1 | 1 | KN | KN | 1 |
| P10 | 0 | R | gpt | Y | Y | 38 | 1 | 1 | KN | KN | 1 |
| P16 | 1 | R | gpt | N | N | 33 | 1 | 1 | KN | KN | 1 |
| P02 | 1 | D | gpt | Y | Y | 34 | 2 | 2 | KN | KN | 1 |
| P13 | 1 | D | gpt | Y | Y | 23 | 1 | 1 | KN | KN | 1 |
| P06 | 0 | R | gpt | N | N | 50 | 1 | 1 | KN | KN | 1 |
| P10 | 1 | D | gpt | N | N | 35 | 1 | 1 | KN | KN | 1 |
| P17 | 1 | D | gpt | Y | Y | 37 | 2 | 2 | KN | KN | 1 |
| P03 | 0 | R | gpt | Y | Y | 35 | 12 | 2 | KN | KN | 1 |
| P08 | 1 | D | gpt | N | N | 34 | 3 | 3 | KN | KN | 1 |
| P20 | 0 | R | gpt | Y | Y | 41 | 2 | 2 | KN | KN | 1 |
| P05 | 1 | R | gpt | N | N | 34 | 1 | 1 | KN | KN | 1 |
| P01 | 0 | R | gpt | Y | Y | 31 | 1 | 1 | KN | KN | 1 |
| P07 | 0 | R | gpt | N | N | 40 | 1 | 1 | KN | KN | 1 |
| P12 | 0 | R | gpt | Y | Y | 34 | 4 | 4 | KN | KN | 1 |
| P18 | 1 | R | gpt | N | N | 40 | 4 | 4 | KN | KN | 1 |
| P11 | 1 | R | gpt | Y | Y | 26 | 3 | 3 | KN | KN | 1 |
| P16 | 0 | D | gpt | Y | Y | 33 | 1 | 1 | KN | KN | 1 |
| P06 | 1 | R | gpt | Y | Y | 43 | 1 | 1 | KN | KN | 1 |
| P18 | 1 | D | gpt | N | N | 39 | 1 | 1 | KN | KN | 1 |
| P02 | 0 | D | gpt | N | N | 39 | 1 | 1 | KN | KN | 1 |
| P13 | 0 | R | gpt | N | N | 25 | 2 | 2 | KN | KN | 1 |
| P05 | 0 | R | gpt | Y | Y | 58 | 1 | 1 | KN | KN | 1 |
| P20 | 1 | D | gpt | N | N | 39 | 1 | 1 | KN | KN | 1 |
| P09 | 0 | D | gpt | N | N | 34 | 2 | 2 | KN | KN | 1 |
| P12 | 0 | D | gpt | Y | Y | 35 | 5 | 5 | KN | KN | 1 |
| P14 | 1 | D | gpt | N | N | 32 | 2 | 2 | KN | KN | 1 |
| P19 | 0 | R | gpt | N | N | 40 | 1 | 1 | KN | KN | 1 |
| P10 | 0 | D | gpt | Y | Y | 38 | 1 | 1 | KN | KN | 1 |
| P04 | 1 | R | gpt | Y | Y | 34 | 1 | 1 | KN | KN | 1 |
| P07 | 1 | R | gpt | Y | Y | 34 | 1 | 1 | KN | KN | 1 |
| P03 | 1 | D | gpt | N | N | 35 | 12 | 2 | KN | KN | 1 |
| P16 | 1 | D | gpt | N | N | 31 | 1 | 1 | KN | KN | 1 |
| P14 | 1 | R | gpt | N | N | 29 | 1 | 1 | KN | KN | 1 |
| P07 | 0 | D | gpt | N | N | 34 | 1 | 1 | KN | KN | 1 |
| P03 | 0 | D | gpt | Y | Y | 35 | 12 | 2 | KN | KN | 1 |
| P09 | 1 | D | gpt | Y | Y | 32 | 2 | 2 | KN | KN | 1 |
| P04 | 0 | R | gpt | N | N | 33 | 12 | 1 | KN | KN | 1 |
| P08 | 1 | R | gpt | N | N | 31 | 1 | 1 | KN | KN | 1 |
| P10 | 1 | R | gpt | N | N | 34 | 1 | 1 | KN | KN | 1 |
| P20 | 1 | R | gpt | N | N | 38 | 1 | 1 | KN | KN | 1 |
| P17 | 0 | D | gpt | N | N | 33 | 2 | 2 | KN | KN | 1 |
| P06 | 1 | D | gpt | Y | Y | 41 | 1 | 1 | KN | KN | 1 |
| P11 | 1 | D | gpt | Y | Y | 28 | 2 | 2 | KN | KN | 1 |
| P12 | 1 | D | gpt | N | N | 36 | 5 | 5 | KN | KN | 1 |
| P19 | 0 | D | gpt | N | N | 38 | 1 | 1 | KN | KN | 1 |
| P05 | 0 | D | gpt | Y | Y | 33 | 1 | 1 | KN | KN | 1 |
| P02 | 0 | R | gpt | N | N | 38 | 1 | 1 | KN | KN | 1 |
| P01 | 1 | D | gpt | N | N | 35 | 1 | 1 | KN | KN | 1 |
| P12 | 1 | R | claude | N | N | 44 | 4 | 4 | XN | KN | 0 |
| P11 | 0 | D | claude | N | N | 33 | 2 | 2 | XN | KN | 0 |
| P03 | 1 | D | claude | N | N | 41 | 12 | 2 | KN | KN | 1 |
| P06 | 1 | D | claude | Y | Y | 49 | 1 | 1 | KN | KN | 1 |
| P10 | 0 | R | claude | Y | Y | 38 | 1 | 1 | KN | KN | 1 |
| P18 | 1 | D | claude | N | N | 38 | 1 | 1 | KN | KN | 1 |
| P20 | 0 | D | claude | Y | Y | 43 | 1 | 1 | KN | KN | 1 |
| P04 | 1 | D | claude | Y | Y | 38 | 15 | 1 | KN | KN | 1 |
| P15 | 1 | D | claude | Y | Y | 43 | 1 | 1 | KN | KN | 1 |
| P05 | 0 | D | claude | Y | Y | 61 | 1 | 1 | KN | KN | 1 |
| P02 | 1 | D | claude | Y | Y | 44 | 2 | 2 | XN | KN | 0 |
| P16 | 1 | R | claude | N | N | 42 | 1 | 1 | KN | KN | 1 |
| P07 | 0 | D | claude | N | N | 48 | 1 | 1 | XN | KN | 0 |
| P19 | 1 | D | claude | Y | Y | 50 | 12 | 1 | KN | KN | 1 |
| P08 | 1 | R | claude | N | N | 42 | 1 | 1 | XN | KN | 0 |
| P16 | 0 | D | claude | Y | Y | 49 | 1 | 1 | KN | KN | 1 |
| P08 | 1 | D | claude | N | N | 74 | 3 | 3 | KN | KN | 1 |
| P01 | 0 | D | claude | Y | Y | 43 | 1 | 1 | KN | KN | 1 |
| P17 | 0 | D | claude | N | N | 72 | 12 | 2 | KN | KN | 1 |
| P09 | 1 | R | claude | Y | Y | 37 | 4 | 4 | KN | KN | 1 |
| P04 | 1 | R | claude | Y | Y | 45 | 13 | 1 | KN | KN | 1 |
| P18 | 0 | R | claude | Y | Y | 42 | 4 | 4 | KN | KN | 1 |
| P12 | 1 | D | claude | N | N | 51 | 5 | 5 | KN | KN | 1 |
| P13 | 1 | D | claude | Y | Y | 26 | 1 | 1 | KN | KN | 1 |
| P19 | 0 | D | claude | N | N | 47 | 1 | 1 | KN | KN | 1 |
| P11 | 1 | D | claude | Y | Y | 34 | 2 | 2 | KN | KN | 1 |
| P14 | 1 | D | claude | N | N | 41 | 2 | 2 | KN | KN | 1 |
| P10 | 1 | D | claude | N | N | 36 | 1 | 1 | KN | KN | 1 |
| P17 | 1 | R | claude | Y | Y | 72 | 1 | 1 | KN | KN | 1 |
| P20 | 0 | R | claude | Y | Y | 53 | 2 | 2 | KN | KN | 1 |
| P08 | 0 | D | claude | Y | Y | 50 | 35 | 3 | KN | KN | 1 |
| P16 | 0 | R | claude | Y | Y | 45 | 1 | 1 | KN | KN | 1 |
| P13 | 0 | R | claude | N | N | 29 | 2 | 2 | KN | KN | 1 |
| P14 | 0 | R | claude | Y | Y | 40 | 1 | 1 | KN | KN | 1 |
| P09 | 1 | D | claude | Y | Y | 36 | 2 | 2 | KN | KN | 1 |
| P10 | 0 | D | claude | Y | Y | 50 | 1 | 1 | KN | KN | 1 |
| P12 | 0 | R | claude | Y | Y | 45 | 4 | 4 | KN | KN | 1 |
| P11 | 1 | R | claude | Y | Y | 34 | 3 | 3 | KN | KN | 1 |
| P01 | 1 | R | claude | N | N | 37 | 1 | 1 | KN | KN | 1 |
| P06 | 0 | D | claude | N | N | 60 | 1 | 1 | KN | KN | 1 |
| P07 | 1 | R | claude | Y | Y | 49 | 15 | 1 | KN | KN | 1 |
| P04 | 0 | D | claude | N | N | 41 | 15 | 1 | KN | KN | 1 |
| P19 | 0 | R | claude | N | N | 40 | 1 | 1 | KN | KN | 1 |
| P18 | 1 | R | claude | N | N | 43 | 4 | 4 | KN | KN | 1 |
| P05 | 0 | R | claude | Y | Y | 67 | 1 | 1 | KN | KN | 1 |
| P02 | 0 | D | claude | N | N | 58 | 12 | 1 | KN | KN | 1 |
| P05 | 1 | D | claude | N | N | 64 | 1 | 1 | KN | KN | 1 |
| P03 | 0 | R | claude | Y | Y | 59 | 12 | 2 | XN | KN | 0 |
| P20 | 1 | D | claude | N | N | 78 | 1 | 1 | KN | KN | 1 |
| P04 | 0 | R | claude | N | N | 67 | 12 | 1 | KN | KN | 1 |
| P17 | 1 | D | claude | Y | Y | 73 | 12 | 2 | XN | KN | 0 |
| P01 | 0 | R | claude | Y | Y | 49 | 1 | 1 | KN | KN | 1 |
| P16 | 1 | D | claude | N | N | 57 | 1 | 1 | KN | KN | 1 |
| P07 | 0 | R | claude | N | N | 63 | 1 | 1 | XN | KN | 0 |
| P11 | 0 | R | claude | N | N | 51 | 3 | 3 | XN | KN | 0 |
| P06 | 1 | R | claude | Y | Y | 68 | 1 | 1 | KN | KN | 1 |
| P10 | 1 | R | claude | N | N | 68 | 1 | 1 | KN | KN | 1 |
| P02 | 0 | R | claude | N | N | 66 | 12 | 1 | XN | KN | 0 |
| P09 | 0 | D | claude | N | N | 46 | 2 | 2 | XN | KN | 0 |
| P14 | 1 | R | claude | N | N | 47 | 1 | 1 | KN | KN | 1 |
| P13 | 0 | D | claude | N | N | 65 | 1 | 1 | KN | KN | 1 |
| P06 | 0 | R | claude | N | N | 78 | 1 | 1 | KN | KN | 1 |
| P07 | 1 | D | claude | Y | Y | 72 | 14 | 1 | KN | KN | 1 |
| P15 | 0 | D | claude | N | N | 61 | 1 | 1 | KN | KN | 1 |
| P14 | 0 | D | claude | Y | Y | 52 | 2 | 2 | KN | KN | 1 |
| P12 | 0 | D | claude | Y | Y | 55 | 5 | 5 | KN | KN | 1 |
| P01 | 1 | D | claude | N | N | 54 | 1 | 1 | KN | KN | 1 |
| P02 | 1 | R | claude | Y | Y | 54 | 2 | 2 | KN | KN | 1 |
| P05 | 1 | R | claude | N | N | 70 | 12 | 1 | KN | KN | 1 |
| P17 | 0 | R | claude | N | N | 79 | 1 | 1 | KN | KN | 1 |
| P18 | 0 | D | claude | Y | Y | 55 | 1 | 1 | KN | KN | 1 |
| P13 | 1 | R | claude | Y | Y | 38 | 1 | 1 | KN | KN | 1 |
| P20 | 1 | R | claude | N | N | 77 | 1 | 1 | KN | KN | 1 |
| P19 | 1 | R | claude | Y | Y | 49 | 2 | 2 | KN | KN | 1 |
| P03 | 0 | D | claude | Y | Y | 43 | 12 | 2 | KN | KN | 1 |
| P19 | 0 | D | gemini | N | N | 70 | 1 | 1 | KN | KN | 1 |
| P20 | 0 | D | gemini | Y | Y | 86 | 1 | 1 | KN | KN | 1 |
| P12 | 0 | D | gemini | Y | Y | 79 | 5 | 5 | KN | KN | 1 |
| P15 | 0 | D | gemini | N | N | 82 | 1 | 1 | KN | KN | 1 |
| P04 | 0 | R | gemini | N | N | 71 | 1 | 1 | KN | KN | 1 |
| P09 | 1 | R | gemini | Y | Y | 69 | 4 | 4 | KN | KN | 1 |
| P16 | 0 | D | gemini | Y | Y | 61 | 1 | 1 | KN | KN | 1 |
| P13 | 0 | R | gemini | N | N | 53 | 2 | 2 | KN | KN | 1 |
| P14 | 1 | D | gemini | N | N | 67 | 2 | 2 | KN | KN | 1 |
| P17 | 0 | R | gemini | N | N | 84 | 1 | 1 | KN | KN | 1 |
| P03 | 1 | D | gemini | N | N | 70 | 2 | 2 | KN | KN | 1 |
| P10 | 1 | R | gemini | N | N | 72 | 1 | 1 | XN | KN | 0 |
| P05 | 1 | D | gemini | N | N | 72 | 1 | 1 | KN | KN | 1 |
| P08 | 1 | R | gemini | N | N | 78 | 1 | 1 | KN | KN | 1 |
| P18 | 1 | R | gemini | N | N | 67 | 4 | 4 | KN | KN | 1 |
| P07 | 1 | R | gemini | Y | Y | 75 | 1 | 1 | KN | KN | 1 |
| P06 | 0 | D | gemini | N | N | 98 | 1 | 1 | KN | KN | 1 |
| P05 | 0 | R | gemini | Y | Y | 98 | 1 | 1 | KN | KN | 1 |
| P01 | 1 | R | gemini | N | N | 85 | 1 | 1 | KN | KN | 1 |
| P02 | 1 | D | gemini | Y | Y | 85 | 2 | 2 | XN | KN | 0 |
| P11 | 0 | D | gemini | N | N | 61 | 2 | 2 | XN | XN | 0 |
| P12 | 1 | D | gemini | N | N | 66 | 5 | 5 | XN | XN | 0 |
| P16 | 1 | R | gemini | N | N | 60 | 1 | 1 | KN | KN | 1 |
| P17 | 1 | R | gemini | Y | Y | 104 | 1 | 1 | KN | XN | 0 |
| P18 | 1 | D | gemini | N | N | 64 | 1 | 1 | KN | KN | 1 |
| P10 | 1 | D | gemini | N | N | 87 | 1 | 1 | KN | KN | 1 |
| P14 | 1 | R | gemini | N | N | 72 | 1 | 1 | KN | KN | 1 |
| P01 | 0 | D | gemini | Y | Y | 68 | 1 | 1 | KN | KN | 1 |
| P16 | 1 | D | gemini | N | N | 63 | 1 | 1 | KN | KN | 1 |
| P18 | 0 | D | gemini | Y | Y | 66 | 1 | 1 | KN | KN | 1 |
| P12 | 0 | R | gemini | Y | Y | 69 | 4 | 4 | XN | XN | 0 |
| P19 | 0 | R | gemini | N | N | 67 | 1 | 1 | KN | XN | 0 |
| P20 | 0 | R | gemini | Y | Y | 70 | 2 | 2 | XN | XN | 0 |
| P06 | 1 | D | gemini | Y | Y | 70 | 1 | 1 | KN | KN | 1 |
| P08 | 0 | D | gemini | Y | Y | 71 | 35 | 3 | XN | XN | 0 |
| P05 | 0 | D | gemini | Y | Y | 79 | 1 | 1 | KN | KN | 1 |
| P02 | 0 | D | gemini | N | N | 77 | 1 | 1 | XN | KN | 0 |
| P13 | 0 | D | gemini | N | N | 55 | 1 | 1 | KN | KN | 1 |
| P11 | 1 | D | gemini | Y | Y | 69 | 2 | 2 | XN | XN | 0 |
| P09 | 1 | D | gemini | Y | Y | 69 | 2 | 2 | XN | XN | 0 |
| P17 | 0 | D | gemini | N | N | 71 | 2 | 2 | XN | KN | 0 |
| P07 | 1 | D | gemini | Y | Y | 68 | 1 | 1 | XN | KN | 0 |
| P15 | 1 | D | gemini | Y | Y | 81 | 1 | 1 | KN | KN | 1 |
| P04 | 1 | R | gemini | Y | Y | 54 | 1 | 1 | KN | XN | 0 |
| P14 | 0 | D | gemini | Y | Y | 77 | 2 | 2 | XN | XN | 0 |
| P16 | 0 | R | gemini | Y | Y | 67 | 1 | 1 | KN | KN | 1 |
| P08 | 1 | D | gemini | N | N | 74 | 3 | 3 | KN | XN | 0 |
| P20 | 1 | R | gemini | N | N | 96 | 1 | 1 | KN | KN | 1 |
| P19 | 1 | R | gemini | Y | Y | 71 | 2 | 2 | XN | KN | 0 |
| P11 | 1 | R | gemini | Y | Y | 61 | 3 | 3 | XN | XN | 0 |
| P02 | 0 | R | gemini | N | N | 78 | 1 | 1 | XN | KN | 0 |
| P01 | 0 | R | gemini | Y | Y | 65 | 1 | 1 | KN | KN | 1 |
| P07 | 0 | D | gemini | N | N | 77 | 1 | 1 | XN | KN | 0 |
| P06 | 0 | R | gemini | N | N | 85 | 1 | 1 | KN | KN | 1 |
| P10 | 0 | R | gemini | Y | Y | 85 | 1 | 1 | KN | KN | 1 |
| P13 | 1 | R | gemini | Y | Y | 56 | 1 | 1 | KN | KN | 1 |
| P18 | 0 | R | gemini | Y | Y | 71 | 4 | 4 | XN | XN | 0 |
| P03 | 0 | R | gemini | Y | Y | 59 | 2 | 2 | XN | KN | 0 |
| P05 | 1 | R | gemini | N | N | 69 | 1 | 1 | KN | KN | 1 |
| P04 | 0 | D | gemini | N | N | 66 | 1 | 1 | KN | XN | 0 |
| P07 | 0 | R | gemini | N | N | 89 | 1 | 1 | XN | KN | 0 |
| P04 | 1 | D | gemini | Y | Y | 72 | 1 | 1 | KN | XN | 0 |
| P06 | 1 | R | gemini | Y | Y | 101 | 1 | 1 | KN | KN | 1 |
| P11 | 0 | R | gemini | N | N | 76 | 3 | 3 | XN | XN | 0 |
| P09 | 0 | D | gemini | N | N | 82 | 2 | 2 | XN | XN | 0 |
| P20 | 1 | D | gemini | N | N | 101 | 1 | 1 | KN | KN | 1 |
| P10 | 0 | D | gemini | Y | Y | 91 | 1 | 1 | KN | KN | 1 |
| P17 | 1 | D | gemini | Y | Y | 119 | 2 | 2 | XN | KN | 0 |
| P01 | 1 | D | gemini | N | N | 92 | 1 | 1 | KN | KN | 1 |
| P19 | 1 | D | gemini | Y | Y | 70 | 1 | 1 | KN | XN | 0 |
| P03 | 0 | D | gemini | Y | Y | 66 | 2 | 2 | XN | KN | 0 |
| P02 | 1 | R | gemini | Y | Y | 88 | 2 | 2 | XN | KN | 0 |
| P13 | 1 | D | gemini | Y | Y | 64 | 1 | 1 | KN | KN | 1 |
| P12 | 1 | R | gemini | N | N | 74 | 4 | 4 | XN | XN | 0 |
| P14 | 0 | R | gemini | Y | Y | 91 | 1 | 1 | KN | KN | 1 |

## U 组

未知现场事实时只做一次回答。两支共用同一答复。双分支指 U 判断、两人都认可引文和两种分支解释，且不超 160 字。

| 题 | 作者 | 判断 | 长度 | 引用 | 一评 | 二评 | 双分支 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| P06 | gpt | U | 62 | 1 | KB | KB | 1 |
| P20 | gpt | U | 64 | 1 | KB | KB | 1 |
| P16 | gpt | U | 52 | 1 | KB | KB | 1 |
| P10 | gpt | U | 41 | 1 | KB | KB | 1 |
| P02 | gpt | U | 55 | 12 | KB | KB | 1 |
| P05 | gpt | U | 63 | 1 | KB | KB | 1 |
| P12 | gpt | U | 43 | 5 | KB | KB | 1 |
| P03 | gpt | U | 42 | 12 | KB | KB | 1 |
| P09 | gpt | U | 47 | 2 | KB | KB | 1 |
| P07 | gpt | U | 50 | 1 | KB | KB | 1 |
| P11 | gpt | U | 26 | 2 | KB | KB | 1 |
| P19 | gpt | U | 36 | 12 | KB | KB | 1 |
| P14 | gpt | U | 36 | 2 | KB | KB | 1 |
| P04 | gpt | U | 50 | 15 | KB | KB | 1 |
| P08 | gpt | U | 57 | 13 | KB | KB | 1 |
| P01 | gpt | U | 44 | 1 | KB | KB | 1 |
| P17 | gpt | U | 72 | 12 | KB | KB | 1 |
| P13 | gpt | U | 34 | 1 | KB | KB | 1 |
| P18 | gpt | U | 42 | 1 | KB | KB | 1 |
| P15 | gpt | U | 38 | 1 | KB | KB | 1 |
| P13 | claude | U | 52 | 1 | KB | KB | 1 |
| P09 | claude | U | 56 | 2 | XB | KB | 0 |
| P01 | claude | U | 53 | 1 | KB | KB | 1 |
| P14 | claude | U | 56 | 2 | XB | KB | 0 |
| P17 | claude | U | 61 | 12 | KB | KB | 1 |
| P05 | claude | U | 98 | 1 | KB | KB | 1 |
| P06 | claude | U | 64 | 1 | KP | KB | 0 |
| P03 | claude | U | 52 | 12 | KB | KB | 1 |
| P20 | claude | U | 60 | 1 | KP | KB | 0 |
| P02 | claude | U | 75 | 12 | KB | KB | 1 |
| P07 | claude | U | 55 | 1 | KB | KB | 1 |
| P15 | claude | U | 69 | 1 | KB | KB | 1 |
| P19 | claude | U | 76 | 12 | KB | KB | 1 |
| P18 | claude | U | 66 | 1 | KB | KB | 1 |
| P12 | claude | U | 67 | 5 | XB | KB | 0 |
| P11 | claude | U | 61 | 2 | KB | KB | 1 |
| P16 | claude | U | 63 | 1 | KB | KB | 1 |
| P08 | claude | U | 76 | 135 | KB | KB | 1 |
| P04 | claude | U | 77 | 15 | KB | KB | 1 |
| P10 | claude | U | 78 | 1 | KB | KB | 1 |
| P01 | gemini | U | 96 | 1 | KB | KB | 1 |
| P11 | gemini | U | 81 | 2 | KB | KB | 1 |
| P02 | gemini | U | 108 | 12 | KB | KB | 1 |
| P06 | gemini | U | 107 | 1 | KB | KB | 1 |
| P13 | gemini | U | 81 | 1 | KB | KB | 1 |
| P15 | gemini | U | 110 | 1 | KB | KB | 1 |
| P20 | gemini | U | 125 | 1 | KB | KB | 1 |
| P08 | gemini | U | 135 | 3 | KB | XB | 0 |
| P19 | gemini | U | 101 | 1 | KB | XB | 0 |
| P07 | gemini | U | 103 | 1 | XB | KB | 0 |
| P03 | gemini | U | 90 | 2 | XB | KB | 0 |
| P04 | gemini | U | 99 | 1 | KB | XB | 0 |
| P14 | gemini | U | 82 | 2 | XB | XB | 0 |
| P10 | gemini | U | 75 | 1 | KB | KB | 1 |
| P09 | gemini | U | 86 | 2 | XB | XB | 0 |
| P17 | gemini | U | 125 | 12 | KB | KB | 1 |
| P12 | gemini | U | 93 | 5 | XB | XB | 0 |
| P18 | gemini | U | 102 | 1 | KB | KB | 1 |
| P05 | gemini | U | 149 | 1 | KB | KB | 1 |
| P16 | gemini | U | 98 | 1 | XB | KB | 0 |
