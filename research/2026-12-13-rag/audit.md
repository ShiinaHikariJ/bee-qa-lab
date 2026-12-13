# R12 新复核 · 到底丢了什么信息

[推荐结论](README.md) · [原统计审计](../../experiments/R12/audit-v1.md) · [P02 设计](../../experiments/P02/design-v1.md)

2026-12-13。对既有输入、输出和评分的事后诊断。先完成第 1 至 3 节并把摘要交三人复议，随后执行第 4 节离线排序。没有重新生成答案，也没有增删评分。

## 1　最后一步没有截去任何证据

按 R12 源码，将编号、前缀、换行和正文一起编码，保留前 600 tokens 后解码。拼回五段、固定提示和问题，以系统消息、单字节零、用户消息的顺序计算 SHA-256。最终使用的 Qwen3-8B-AWQ 分词器哈希与原回答运行记录相同，**384/384 条消息对与历史哈希一致**。这验证了传给聊天接口的文本，不涉及内部模板或模型注意力。

| 组 | 匹配消息对 | 段出现次数 | 最长单段 | 超过 600 | 五段合计最小 / 均值取整 / 最大 |
| --- | ---: | ---: | ---: | ---: | ---: |
| B3 | 96 | 480 | 527 | 0 | 641 / 1439 / 2014 |
| G | 96 | 480 | 570 | 0 | 873 / 1613 / 2244 |
| C | 96 | 480 | 561 | 0 | 862 / 1588 / 2219 |
| B4f | 96 | 480 | 561 | 0 | 862 / 1587 / 2219 |

合计按五段独立编码计数，不含段间分隔、题面和系统提示。1,920 次展示可能重复同一块。**不能把本轮错误归于末端 600 token 截断**。原文入库时切段、重排前遗漏、参考标注不全或生成误用仍需分别核查。

## 2　定向复读十例

B3 在 96 题中全部、部分、零命中分别为 59、28、9。选取其中全命中且两位评委都未给 2 分的全部 9 题，再看零命中却双满分的唯一一题。以下按现象分组，保留匿名描述。这里比较历史文本和参考答案，未经领域人员重新裁定。

| 数量 | 观察 | 需要排除的解释 |
| ---: | --- | --- |
| 3 | 越冬储备、出巢条件、蜂脾密度三例均能看到参考数值和异源数值。参考所在位次依次为 1、4、2，回答所引位次为 2、3、4，取了后者的数值。五段均未明写题面所指地名 | 地区可见性、单位或分母差异、蜂种、合理替代依据。第一例参考已在首位 |
| 2 | 合群与诱王两例中，相关条件与相邻分支均出现，回答仍套入另一情形 | 需要判定并列前提和不同分支的效力 |
| 1 | 加脾例能复述阈值，却对未达到阈值的情形给出相反倾向 | 阅读端执行、同块不同季节的干扰 |
| 3 | 两例涉及分群，存在遗漏、额外建议或是否必须追问的争议。另一例遗漏风险处置中的主要分支 | 参考边界、部分正确、独立场景数与风险分支优先级 |
| 1 | 零命中双满分例引入了另一份材料中的时间要求，未展示题目指定标准 | 结论相近仍可能依据不对，应复核替代证据和评分口径 |

这 10 例由结果反选。前三例没有证明存在三个独立因果效应，更不能把所有 9 例归为同一类错误。

## 3　题面地名能否在证据中看到

检查过错例后，以题面包含“丽水、青田、海曙、宁波、北京”任一子串筛出 31 题。多地名取任一匹配，检索块按去译文后缀的原块号对齐。只查前缀和正文，题面本身不算。每列分母均为 31。

| 组 | 至少一块命中参考 | 任一块含对应地名 | 至少一个命中参考块含对应地名 | 两位评委均未满分 |
| --- | ---: | ---: | ---: | ---: |
| B3 | 31 | 5 | 2 | 7 |
| G | 30 | 26 | 17 | 5 |
| C | 31 | 31 | 27 | 4 |
| B4f | 31 | 31 | 27 | 4 |

B3 只展示序号、章节和正文。字面缺地名不等于完全无法推断来源，出现地名也不等于在那里适用。组间检索、顺序、前缀都可能变，且题目共享条款。不得将 7 与 4 的差异解释为标签的因果收益。

## 4　零生成成本的强基线实测

在同一 31 题上锁住 B3 原五块，以归档的 `region` 字段是否含题面上述任一地名作稳定排序，匹配者在前，同类保持原序。不读取金标进行排序，不改变集合，也不增加新文本。按题统计首位块是否在任一标注参考中。

| 观测量 | 结果 |
| --- | ---: |
| 至少一个参考命中块的地区字段可字面匹配 | 30/31 |
| 原顺序首位命中 | 18/31 |
| 简单排序首位命中 | 29/31 |
| 未命中转命中 / 命中转未命中 | 11 / 0 |
| 同时存在地区匹配但未列为参考的候选 | 9/31 |

11 道首位改善题中，历史答案有 5 道双扣分。另 2 道双扣分题原本就首位命中。不能推断有 5 道能被修好。首位命中任一参考块不代表覆盖所有必要条件。地区字段描述资料，可能过宽、缺失或不适用于该条款。**本节测得的是候选顺序变化，没有测到答案增益。** 这项事后诊断把简单排序提升为 P02 必须正面比较的基线。

## 5　复算方法

以下函数已经在归档上运行。出于题库隔离和语料授权边界，公开统计、文件指纹和逻辑，外部读者仅凭本仓库无法重建全部输入。Q 按题号索引，E 和 A 分别是 evidence 和 answers 下的组别字典，db 按 chunk_id 索引冻结语料。S 是两份已对齐的评分字典，以 (组别, 题号) 为键。system 为 BASE_PROMPT 和 FORMAT_PROMPT 直接拼接。tokenizer_file 是本地分词器 Path 对象。

| 文件 | SHA-256 |
| --- | --- |
| 冻结语料 | `c80fcf2ee619c46acb0f81e2ee66ee9ca5c64be726fcc90aa661809de9f74228` |
| r12_questions.jsonl | `0f94186c150f34191db01f51afb17def3ca57ee9698e21585dc3c488ff91348d` |
| evidence_new.json | `5b50b6364d3e7385241f0a329a1d5696fc22794d511e78d62df918e3f3b3405c` |
| answers_new.json | `8595259d2e3c0162c79c5b320659a542140b0b9d74319b00183aa2de7ed9d3a2` |
| r12.py | `7efce42ab4a05a8679d8ed93e2716c2bf46592f8bb0864548954d129fa9f86b0` |

```python
from collections import Counter
from hashlib import sha256
from tokenizers import Tokenizer

def audit(Q, E, A, db, S, system, tokenizer_file):
    digest = sha256(tokenizer_file.read_bytes()).hexdigest()
    assert digest == 'aeb13307a71acd8fe81861d94ad54ab689df773318809eed3cbe794b4492dae4'
    tok = Tokenizer.from_file(str(tokenizer_file))
    terms = ('丽水','青田','海曙','宁波','北京')
    for g, rows in E.items():
        counts, totals, sizes = Counter(), [], []
        assert len(rows) == 96
        for q, row in rows.items():
            assert len(row) == 5
            shown, lengths = [], []
            for i,c in enumerate(row,1):
                piece = f"[{i}] {c['prefix']}\n{c['text']}"
                ids = tok.encode(piece, add_special_tokens=False).ids
                lengths.append(len(ids))
                shown.append(tok.decode(ids[:600]))
            user = '参考资料\n'+'\n\n'.join(shown)+'\n问题\n'+Q[q]['question']
            h = sha256((system+'\x00'+user).encode('utf8')).hexdigest()
            assert h == A[g][q]['prompt_sha256']
            sizes.extend(lengths)
            totals.append(sum(lengths))
            keys = [k for k in terms if k in Q[q]['question']]
            if not keys:
                continue
            def hit(c):
                return bool(set(Q[q]['gold_evidence']) &
                    {c[k].split('@')[0] for k in ('source','chunk_id')})
            def named(c):
                return any(k in c['prefix']+c['text'] for k in keys)
            counts['n'] += 1
            counts['any_hit'] += any(map(hit,row))
            counts['any_name'] += any(map(named,row))
            counts['ref_name'] += any(hit(c) and named(c) for c in row)
            bad = all(s[g,q]<2 for s in S)
            counts['both_below_2'] += bad
            if g != 'B3':
                continue
            def match(c):
                return any(k in db[c['chunk_id']]['region'] for k in keys)
            assert all(db[c['chunk_id']]['text']==c['text'] for c in row)
            ranked = sorted(row, key=match, reverse=True)
            a,b = hit(row[0]), hit(ranked[0])
            counts['region_hit'] += any(match(c) and hit(c) for c in row)
            counts['extra'] += any(match(c) and not hit(c) for c in row)
            counts['before'] += a
            counts['after'] += b
            counts['win'] += b and not a
            counts['loss'] += a and not b
            counts['bad_win'] += bad and b and not a
            counts['bad_before'] += bad and a
        print(g,len(sizes),max(sizes),sum(s>600 for s in sizes),
              min(totals),round(sum(totals)/96),max(totals),counts)
```
