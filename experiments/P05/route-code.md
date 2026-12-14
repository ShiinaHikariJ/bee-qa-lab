# 回放选择与简单规则复算

在 experiments/P05 中用 Python 3 执行。读取本轮回放、上轮旧分和 P03 票表。留出序号 0、1、2 对应 GPT、Claude、Gemini。R11 的选择索引 1、2 对应 B4 和 B6。R12 每行末三项分别为留出通过数、J1 分、J2 分的净变化与退步题数。

```python
from pathlib import Path
def mdrows(path):
    for line in Path(path).read_text(encoding='utf8').splitlines():
        if line.startswith(('| H','| W')) and line[3].isdigit():
            yield [t.strip() for t in line.strip('|').split('|')]

def switches(base,alt):
    return all(s == 'K' for s in alt) and any(
        all(k in risk for k in base) for risk in ('XZ','YZ'))

r11 = {a[0]: a[2:5] for a in mdrows('../P04/transfer.md') if a[1]=='8b'}
r12 = list(mdrows('../P03/history-votes.md'))
new = list(mdrows('replay.md'))
assert (len(new),len(r11),len(r12)) == (14,21,96)
for j in range(3):
    idx = [i for i in range(3) if i!=j]
    results = []
    for key,group,*values in new:
        a = [v.split('/') for v in values]
        selected = next((i for i in [1,2] if all(a[i][k]=='KKKK' for k in idx)
            and any(all(c in a[0][k] for k in idx) for c in 'XY')),0)
        if selected:
            delta = int(a[selected][j]=='KKKK') - int(a[0][j]=='KKKK')
            orig = r11[key]
            old = int(orig[selected][-1]) - int(orig[0][-1])
            results.append((key,selected,delta,old))
    print('R11', j,results,'旧净分',sum(v[3] for v in results))
    for limit in [1,3]:
        results = []
        for key,cov,cluster,priority,*parts in r12:
            groups = dict(zip(['B3','G','C','B4f'],parts[:4]))
            order = priority.split(',') if limit==3 else ['G']
            def pair(g):
                return [groups[g][i] for i in idx]
            sel = next((g for g in order if switches(pair('B3'),pair(g))),'B3')
            if sel!='B3':
                results.append([key,int(groups[sel][j]=='K')-int(groups['B3'][j]=='K'),
                    *[int(groups[sel][k])-int(groups['B3'][k]) for k in (-2,-1)]])
        print('R12',j,limit,len(results),[(sum(x[k] for x in results),
            sum(x[k]<0 for x in results)) for k in (1,2,3)])

```

下段可独立运行。any 仅要求备选通过，fail 还要求两人都没通过原答，same 要求同类错。

```python
from pathlib import Path
def mdrows(path):
    for line in Path(path).read_text(encoding='utf8').splitlines():
        if line.startswith(('| H','| W')) and line[3].isdigit():
            yield [t.strip() for t in line.strip('|').split('|')]

def switches(base,alt):
    return all(s == 'K' for s in alt) and any(
        all(k in risk for k in base) for risk in ('XZ','YZ'))

r11 = {a[0]: a[2:5] for a in mdrows('../P04/transfer.md') if a[1]=='8b'}
r12 = list(mdrows('../P03/history-votes.md'))
new = list(mdrows('replay.md'))
assert (len(new),len(r11),len(r12)) == (14,21,96)

for j in range(3):
    ix = [k for k in range(3) if k!=j]
    for rule in ['any','fail','same']:
        for n in [1,3]:
            chosen = []
            for key,cov,cl,p,*rest in r12:
                g = dict(zip(['B3','G','C','B4f'],rest))
                base = [g['B3'][k] for k in ix]
                if rule=='fail' and 'K' in base:
                    continue
                if rule=='same' and not switches(base,'KK'):
                    continue
                order = p.split(',') if n==3 else ['G']
                a = next((t for t in order if all(g[t][k]=='K' for k in ix)),None)
                if a:
                    delta = int(g[a][j]=='K')-int(g['B3'][j]=='K')
                    scores = [int(g[a][i])-int(g['B3'][i]) for i in (-2,-1)]
                    chosen.append([delta,*scores])
                    if rule=='fail' and not switches(base,'KK') and n==3:
                        print('新增',key,a,delta,scores)
            print(j,rule,n,len(chosen),[(sum(z),sum(r<0 for r in z)) for z in zip(*chosen)])
```
