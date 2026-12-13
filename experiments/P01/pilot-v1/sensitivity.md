# 逐个移除评审的敏感性检查

[阶段结论](../results-v1.md) · [评分表](votes.md)

将代码保存为与 votes.md 同目录的 sensitivity.py，用 Python 3.9 或以上运行 `python sensitivity.py`。每行 exclude 后为移除对象，None 保留原票。三列依次表示所剩票均通过、还有错用票、所剩票全为错用。只剩一票的情况无法反映评审共识。最后打印每人在该臂各类主码的数量。

```python
"""Read only the public votes.md. Run with Python 3.9+."""
from collections import Counter
from pathlib import Path

models = ["gpt", "claude", "gemini"]
columns = [m + " " + a for m in models for a in "ABC"] + ["R12 B3"]
lines = Path(__file__).with_name("votes.md").read_text(encoding="utf-8").splitlines()
rows = [[s.strip() for s in line.strip("|").split("|")] for line in lines if line.startswith("| ")]
assert rows[0][1:] == columns
items = rows[2:12]
assert [r[0] for r in items] == [f"J{i:02d}" for i in range(1, 11)]
votes = {}
for item, *codes in items:
    assert len(codes) == len(columns)
    for col, code in zip(columns, codes):
        author, arm = col.split()
        peers = [m for m in models if m != author]
        assert len(code) == len(peers) and set(code) <= set("KRDUV")
        votes[item, author, arm] = dict(zip(peers, code))
assert sum(map(len, votes.values())) == 210
print("Core items only. All K / at least one R / all R")
for arm in "ABC":
    group = [v for (i, m, a), v in votes.items() if i <= "J06" and a == arm]
    assert len(group) == 18
    for drop in [None] + models:
        sets = [{c for peer, c in v.items() if peer != drop} for v in group]
        print(arm, "exclude", drop, sets.count({"K"}), sum("R" in s for s in sets),
              sets.count({"R"}))
    for judge in models:
        print(arm, judge, Counter(v[judge] for v in group if judge in v))
```
