# 复测复算

在 experiments/P07 下执行。Python 3，仅使用公开匿名表。

```python
from pathlib import Path
from collections import defaultdict,Counter
import re
def table(fn):
    return [[s.strip() for s in v.strip('|').split('|')] for v in
            Path(fn+'.md').read_text(encoding='utf8').splitlines()
            if re.match(r'^\| H\d\d \|',v)]

def rates(file,arms):
    d=defaultdict(Counter)
    rows=table(file)
    assert len(rows)==42 and len({tuple(r[:2]) for r in rows})==42
    for k,w,*cells in rows:
        for g,cell in zip(arms,cells):
            d[g][k]+=int(cell=='KKK/KKK')
    return d

a=rates('votes','B0 B1 B3 B4 B5 Ours View Repeat'.split())
b=rates('rep-votes',['B3','Alt3','B5'])
ok=lambda d,g:{k for k in d[g] if d[g][k]>=2}
for g in ['B3','Alt3','B5']:
    print(g,sum(b[g].values()),len(ok(b,g)),sorted(ok(b,g)-ok(b,'B3')),
          sorted(ok(b,'B3')-ok(b,g)))
for g in ['B3','B5']:
    print(g,'同法跨轮翻转',sorted(ok(a,g)^ok(b,g)))
for x,y in [('B5','B3'),('B3','B5')]:
    print('两轮均从',y,'到',x,'转好',sorted((ok(a,x)-ok(a,y)) & (ok(b,x)-ok(b,y))))
for group in ('同文','不同'):
    keys={row[0] for row in table('pair-check') if row[1]==group}
    print(group,len(keys),[sum(b[g][k] for k in keys) for g in ('Alt3','B5')])

```
