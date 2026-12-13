# P02 v1 · 无租卡归因流程与复算说明

2026-12-13　[研究决定](../results-v1.md) · [逐题表](matrix.md) · [干预记录](probes.md) · [输入与输出摘要](runs.md) · [方案原文](../design-v1.md)

## 输入冻结与抽样

采用 [0696a27 的 P02 方案](https://github.com/ShiinaHikariJ/bee-qa-lab/blob/0696a27d33b3e543e7d8903ea79d72f7a146b5e3/experiments/P02/design-v1.md)。重验 [R12 原始文件指纹与输入](../../../research/2026-12-13-rag/audit.md)，96 题 × 4 组的 384 条消息哈希均一致，五段正文与对应的冻结块相同。未改旧分。检查旧 40 题只用于来源重合筛查，未将旧答案混入抽样。

B3 前五命中全部参考的 59 题中，取两位评委均未满分的 9 题，未命中 9 题中取双满分的 1 题。去掉这 10 题后，完整、部分和零命中池分别剩 50、28、8 题。各层按原题号排序，使用同一个随机数生成器依次抽取 6、5、3 题。固定分层抽样先于新增归因。匿名代号不含难度与分组。

```python
from random import Random

# Q 为题号索引，E 为原 B3 五块，scores 按题号返回两位评委的整数评分
def level(q):
    refs = set(Q[q]["gold_evidence"])
    retrieved = {c[k].split("@")[0] for c in E[q] for k in ("chunk_id", "source")}
    hit = refs & retrieved
    return "F" if hit == refs else "P" if hit else "Z"

fixed = sorted(q for q in Q if
               (level(q) == "F" and max(scores[q]) < 2) or
               (level(q) == "Z" and min(scores[q]) == 2))
rng = Random(20261213)
pools = [sorted(q for q in Q if q not in fixed and level(q) == x) for x in "FPZ"]
assert len(fixed) == 10 and list(map(len, pools)) == [50, 28, 8]
sample = fixed + sum((rng.sample(p, k) for p, k in zip(pools, [6, 5, 3])), [])
```

按共用参考原块或同一原题对连边，在抽中题内取连通分量，得到 15 组。13 题的参考至少有一块与旧 40 题候选来源重合。这个筛查未覆盖所有同义改写，连通组不能当作已核实的独立场景。定向组和随机组均属开发资料。

## 三位模型怎样协作

调度器通过各自登录会话提交材料。各阶段使用新会话，任务要求离线审查，成功输出未记录工具调用。未使用另购的模型 API 密钥。审查者为 GPT 6.3 Astra High、Claude Opus 5.5 High、Gemini 4 Neon High。

1. **出处初判**。按混排代号给出题面、原参考候选块、来源、地区和档案状态，不给参考答案、模型答复、旧分、组名或同行意见。先看候选集这一做法仍有标注选择偏差，不等于从全库独立找证。
2. **独立归因**。各自读取本人初判、题面和候选出处、B3 五段与历史原答。另给审查专用来源，不假定回答者看到了这些字段。按一个主码和文字次因登记。两道健康类题只做结构性覆盖核查，不给操作内容，见[逐题表](matrix.md)。其余 22 题三方均逐项审查。
3. **交叉审查**。三份独立稿齐备后，各自收到全部独立归因、原方案、9 个重点案例的档案及汇总结果，逐一评另外两位并自我修订。重点编号为 X01、X02、X09、X12、X13、X15、X20、X21、X24。为避免等待造成输入不一致，共同材料只纳入当时已完成的 Claude、GPT 两组定位结果。Gemini 的完整定位结果在最终汇总时单独计入。复审者未互看复审稿。
4. **判定**。保留模型的分歧与原始主码，另行核对引用位置、原 PDF 版本及计量口径。没有人类领域审定，也没有在原 Qwen3-8B 上做相同五块的成对重答。没有将其他模型判定替代这两项要求。此阶段只决定是否值得扩大。

## 追加检查一　文档编号和地区排序

这是在看过线索之后选用的工程对照。保留原文、原五块和组内顺序，仅把归档标题含显式指定编号的条款优先，其次地区字面匹配。地区不自动代表适用性。首位命中用原参考集合计，不做回答评分。

```python
import re
def reorder(question, row, metadata):
    clean = lambda s: re.sub(r"\s+", "", s.upper())
    explicit = "T/QSFY001" in clean(question)
    keys = [k for k in ("丽水", "青田", "海曙", "宁波", "北京") if k in question]
    def score(c):
        d = metadata(c)
        return (explicit and "T/QSFY001" in clean(d["title"]),
                any(k in d["region"] for k in keys))
    return sorted(row, key=score, reverse=True)
```

| 样本 | 原首位命中 | 排序后 | 新增 / 丢失 |
| --- | ---: | ---: | ---: |
| 定向 10 | 6 | 9 | 3 / 0 |
| 分层随机 14 | 9 | 10 | 1 / 0 |
| 其余 72 | 48 | 56 | 8 / 0 |
| 全部 96 | 63 | 75 | 12 / 0 |

其中 8 道显式编号题首位命中从 4 到 5。结果沿用 R12 既有标注，未对等价来源重新打分。五块集合不变，不能补回缺失来源。这项规则只覆盖上述词表，尚未评估对其他地区或文号的泛化。

## 追加检查二　剩余题的数值线索

其余 72 题中，至少命中一块参考且至少一位未给满分的有 29 题。用下述规则筛得 8 题，再逐项对照题面与回答，保留 1 条较强的异源门槛引用线索 Y01。其他 7 题主要涉及附加数字、条款编号、相邻条件或非同项主张。筛查不是穷举，不能据此断言剩余题没有误用。

```python
def nums(text):
    return set(re.findall(r"\d+(?:\.\d+)?", re.sub(r"\[\d+\]", "", text)))

# 与实际筛查一致。原块匹配按译文后缀归一，source 使用原始来源号
def flag(q, answer, row, hit):
    extra = nums(answer) - nums(q["question"] + q["reference"])
    return any(extra & nums(c["text"]) for c in row if c["source"] not in hit)
```

此规则漏掉中文数字和同值不同单位，也可能把编号或巧合当作候选。Y01 经过结果筛选，不并入原样本，原结论方向未改变，错在采用另一门槛。不得用它事后补足四族条件。

## 复核范围

[运行摘要](runs.md)记录每次成功运行的模型参数、时间和哈希。公开文件只含匿名证据分析与代码片段。完整源文、原题、答案、对照改写、盲号映射与会话日志留在本地。无本地档案可复核表内计数和决策逻辑，无法仅靠公开仓库重建全部输入。
