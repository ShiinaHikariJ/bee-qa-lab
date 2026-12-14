# 匿名统计复算

在 experiments/P06 目录中直接运行以下 Python 3 代码。使用公开票表与匿名组号复算。检索排序和模型生成依赖本机原始资料与既有项目，未随公开仓库提供。

```python
from pathlib import Path
from collections import defaultdict, Counter
import random, re

def rows(file, prefix):
    for line in Path(file+'.md').read_text(encoding='utf8').splitlines():
        if re.match(r'^\| '+prefix+r'\d+ \|',line):
            yield [x.strip() for x in line.strip('|').split('|')]

for n in (4,5):
    table = list(rows('rank'+str(n),'H'))
    assert len(table)==96
    names='base dedup near cap mmr doc res slot noA mix'.split()
    for j,mode in enumerate(names,3):
        print(n,mode,sum(a[j]==a[2] for a in table),sum(int(a[j]) for a in table),
              sum(int(a[j])>0 for a in table))
    if n==5:
        for m,b in [('mix','base'),('mix','slot'),('slot','base')]:
            groups=defaultdict(list)
            for k,g,need,*scores in table:
                groups[int(g)].append(int(scores[names.index(m)]==need)-
                                      int(scores[names.index(b)]==need))
            rng=random.Random(20261214)
            samples=[]
            for _ in range(20000):
                chosen=rng.choices(sorted(groups),k=len(groups))
                total=sum(sum(groups[j]) for j in chosen)
                samples.append(total/sum(len(groups[j]) for j in chosen)*100)
            samples.sort()
            print(m,b,len(groups),round(samples[499],2),round(samples[19499],2))

v=list(rows('answers','H'))
assert len(v)==36
passes=defaultdict(Counter)
for key,w,*labels in v:
    for arm,p in zip('OBGP',labels):
        passes[key][arm]+=int(p=='KKK/KKK')
main=set(passes)-{'H65','H84'}
assert len(main)==10
ok={arm:{k for k in main if passes[k][arm]>=2} for arm in 'OBGP'}
for a in 'OBGP':
    print(a,len(ok[a]),sorted(ok[a]-ok['O']),sorted(ok['O']-ok[a]))
print('严格新增',sorted((ok['B'] & ok['G']) - ok['O'] - ok['P']))
counts=[r for r in rows('trial','H') if len(r)==5]
assert len(counts)==12
for k,orig,b,g,p in counts:
    assert [int(x) for x in (orig,b,g,p)]==[passes[k][a] for a in 'OBGP']
print('四条件票表一致')
for key,mode,orig,b,s in rows('compare','H'):
    vv=[a for a in rows('compare-votes','H') if a[0]==key]
    assert len(vv)==3
    assert [int(b),int(s)]==[sum(a[j]=='KKK/KKK' for a in vv) for j in (2,3)]
print('追加票表一致')
```
