# 公开票表复算

将下段保存到 [新题票表](votes.md) 和 [历史票表](history-votes.md) 所在目录，按 Python 3 执行，无模型、密钥或外部依赖。输出各题组的答复总数、全通过数、主双 X 和附双 X。历史部分检查共识选择、逐一删除筛选者后的两评净分及同升、任降题数。只能复核表内汇总，无法据此推断原始文本或重新判断语义。

```python
"""Run in the directory containing votes.md and history-votes.md."""
from pathlib import Path
from collections import Counter
import re

def records(name, prefix, count, width):
    data = {}
    for line in Path(name).read_text(encoding="utf8").splitlines():
        if re.match(r"^\| " + prefix + r"[0-9]{2} \|", line):
            key, *fields = map(str.strip, line.strip("|").split("|"))
            assert len(fields) == width and key not in data
            data[key] = fields
    assert set(data) == {prefix + f"{i:02}" for i in range(1, count+1)}
    return data

votes = records("votes.md", "T", 32, 13)
for section in ("core", "control", "extra"):
    for a, arm in enumerate("ABRC"):
        cells = []
        for key, row in votes.items():
            kind = ("control" if row[0] in ["普通", "缺条件", "无记录"] else
                    "extra" if int(key[1:]) > 24 else "core")
            if section == kind:
                cells.extend(row[1+a::4])
        assert all(re.fullmatch("[KXDMV]{2}/[KXDMV]{2}", v) for v in cells)
        print(section, arm, len(cells), cells.count("KK/KK"),
              sum(v[0] == v[3] == "X" for v in cells),
              sum(v[1] == v[4] == "X" for v in cells))

history = records("history-votes.md", "H", 96, 9)
groups = ["B3", "G", "C", "B4f"]
assert sum(len(set(r[1])) for r in history.values()) == 298
for drop in (None, 0, 1, 2):
    tally = Counter()
    for key, (coverage, clusters, order, *rest) in history.items():
        options = dict(zip(groups, rest[:4]))
        labels, points = {}, {}
        for g, value in options.items():
            code, pair = value.split()
            assert re.fullmatch("[KXYZDMV]{3}", code) and re.fullmatch("[012]{2}", pair)
            labels[g] = [c for i,c in enumerate(code) if i != drop]
            points[g] = tuple(map(int, pair))
        chosen = "B3"
        if sum(c in "XYZ" for c in labels["B3"]) >= 2:
            chosen = next((g for g in order.split(",") if set(labels[g]) == {"K"}), "B3")
        if drop is None:
            assert chosen == rest[4]
        tally["switched"] += chosen != "B3"
        deltas = [a-b for a,b in zip(points[chosen],points["B3"])]
        tally["both_up"] += min(deltas) > 0
        tally["any_down"] += min(deltas) < 0
        tally["J1"] += deltas[0]
        tally["J2"] += deltas[1]
    print("omit", drop, dict(tally))


```
