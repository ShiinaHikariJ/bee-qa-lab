# 从匿名矩阵复算

将以下代码保存为与 [votes.md](votes.md) 同目录的 audit.py，运行 `python audit.py`。仅依赖 Python 3.9 以上标准库。O、F、E 为按匹配评审累加的双票全通过数。repairs 按至少两编辑者同题修复计一次。omission、main、extra、lost 按题与编辑者组合统计新增遗漏、主冲突、附项越界和原来通过的答复转为未全过。

```python
"""Place beside votes.md, run with Python 3.9+."""
from pathlib import Path
from collections import Counter
import re

def ok(v):
    return all(t == "KKK" for t in v)

def both(v, code):
    return all(code in t for t in v)

seen = set()
totals = Counter()
for line in Path("votes.md").read_text(encoding="utf8").splitlines():
    if not re.match(r"^\| H[0-9]{2} \|", line):
        continue
    i, src, group, n, o, f, *cols = map(str.strip, line.strip("|").split("|"))
    assert i not in seen and len(cols) == 6
    seen.add(i)
    fixed = 0
    for w in range(3):
        mask, e = cols[2*w:2*w+2]
        assert list(mask) == sorted(set(mask))
        assert all(1 <= int(k) <= int(n) for k in mask)
        v = e.split("/")
        assert len(v) == 2
        a, b = [[x for j,x in enumerate(s.split("/")) if j != w] for s in [o, f]]
        assert len(a) == len(b) == 2
        assert all(re.fullmatch("[KXD][KYD][KM]", x) for x in a+b+v)
        if len(mask) == int(n):
            assert a == v
        if mask == "1":
            assert b == v
        fixed += both(a, "Y") and ok(v)
        for arm, votes in zip("OFE", [a,b,v]):
            totals[group,arm] += ok(votes)
        for label, code in [("omission","M"), ("main","X"), ("extra","Y")]:
            totals[group,label] += both(v,code) and not both(a,code)
        totals[group,"lost"] += ok(a) and not ok(v)
    if fixed >= 2 and group.endswith("风险"):
        print("repair", group, i, fixed)
        totals[group,"repairs"] += 1
assert len(seen) == 32
for group in sorted({key[0] for key in totals}):
    print(group, {k:totals[group,k] for k in ("O","F","E","repairs","omission","main","extra","lost")})


```
