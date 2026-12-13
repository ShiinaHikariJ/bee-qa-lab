# 追加试验复算

下载同目录的 [replication.md](replication.md)，将下面的代码保存为 audit_second.py 并在同目录运行 `python audit_second.py`。只需要 Python 3.9 或更新版。脚本还会核对同一题选择相同原句时是否得到完全一致的回填票。

```python
"""Run next to replication.md, standard library only."""
import re
from pathlib import Path

table = {}
for line in Path("replication.md").read_text(encoding="utf8").splitlines():
    if not re.match(r"^\| W[0-9]{2} \|", line):
        continue
    name,n,s,*codes = map(str.strip, line.strip("|").split("|"))
    assert name not in table and len(codes) == 5
    assert all(re.fullmatch(r"[KXD][KYD][KM]/[KXD][KYD][KM]", c) for c in codes)
    versions = dict(zip("OFLPE", codes))
    all_ids = "".join(str(i) for i in range(1,int(n)+1))
    assert "".join(k for k in all_ids if k in s) == s and s
    prefix = all_ids[:len(s)]
    keys = [all_ids, "1", all_ids[:-1], prefix, s]
    for i,k in enumerate(keys):
        assert codes[i] == codes[keys.index(k)]
    table[name] = (versions, s, prefix)
assert len(table)==21
def passed(p):
    return p=="KKK/KKK"
def both(p, code):
    return all(code in x for x in p.split("/"))
for tag in "OFLPE":
    values = [r[tag] for r,s,p in table.values()]
    print(tag, "pass", sum(map(passed,values)),
          "YY",sum(both(z,"Y") for z in values),
          "MM",sum(both(z,"M") for z in values),
          "lost", [i for i,(r,s,p) in table.items() if passed(r["O"]) and not passed(r[tag])])
print("same as prefix",sum(s==p for r,s,p in table.values()))
print("unique repairs",[i for i,(r,s,p) in table.items() if both(r["O"],"Y") and
      passed(r["E"]) and not any(passed(r[a]) for a in "FLP")])

```
