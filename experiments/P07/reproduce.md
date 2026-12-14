# 匿名结果复算

在 experiments/P07 运行以下 Python 3 代码。可从公开票表与命中明细复算题过、配对增减、三组关键检索对照和小试条件。不能复原私人原答、全文检索和专业事实判断。

```python
import re
import random
from pathlib import Path
from collections import defaultdict,Counter

def load(name):
    lines=Path(name+'.md').read_text(encoding='utf8').splitlines()
    return [[s.strip() for s in row.strip('|').split('|')]
            for row in lines if re.match(r'^\| H\d\d \|',row)]

matrix=load('matrix')
assert len(matrix)==96 and len({a[0] for a in matrix})==96
cl={r[0]:int(r[1]) for r in matrix}
rank='B1 B3 B4 B5 Ours Alt3 Alt4 View'.split()
full={}
for j,g in enumerate(rank,3):
    full[g]={r[0] for r in matrix if r[j]==r[2]}
    print(g,len(full[g]),sum(int(r[j]) for r in matrix))
for left,right in [('Ours','B3'),('B5','B3'),('Ours','B4'),('Ours','B5')]:
    sizes=Counter(cl.values())
    delta=Counter(cl[k] for k in full[left]-full[right])
    delta.subtract(cl[k] for k in full[right]-full[left])
    rng=random.Random(20261214)
    s=[]
    for _ in range(20000):
        sample=rng.choices(sorted(sizes),k=len(sizes))
        s.append(100*sum(delta[i] for i in sample)/sum(sizes[i] for i in sample))
    s.sort()
    print(left,right,round(s[499],2),round(s[19499],2))

arms='B0 B1 B3 B4 B5 Ours View Repeat'.split()
rows=load('votes')
assert len(rows)==42 and len({tuple(r[:2]) for r in rows})==42
wins=defaultdict(Counter)
for key,author,*values in rows:
    assert len(values)==8
    for a,val in zip(arms,values):
        wins[a][key]+=int(val=='KKK/KKK')
good={g:{k for k,c in wins[g].items() if c>=2} for g in arms}
for g in arms:
    print(g,sum(wins[g].values()),len(good[g]),sorted(good[g]-good['B3']),sorted(good['B3']-good[g]))
assert len(load('reading'))==14
for k,*values in load('reading'):
    assert [wins[g][k] for g in arms]==list(map(int,values))
def enough(g):
    return (len(good[g])-len(good['B3'])>=2
            and len({cl[k] for k in good[g]-good['B3']})>=2
            and len(good['B3']-good[g])<=1)
print('完整方案小试门槛',all(enough(g) for g in ['Ours','Repeat'])
      and len(full['Ours'])>=len(full['B3']))
```
