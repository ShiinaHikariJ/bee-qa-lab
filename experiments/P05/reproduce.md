# 从公开票表复核

在 experiments/P05 下用 Python 3 执行。只读同目录 Markdown。核对的是汇总和判定，所用私有原答、映射、提示和题库未公开，无法凭票表重新评判领域事实。

```python
from pathlib import Path
from collections import Counter
import re

def table(file, prefix):
    rows = {}
    for line in Path(file + '.md').read_text(encoding='utf8').splitlines():
        if re.match(r'^\| ' + prefix + r'\d\d \|', line):
            key, *values = [x.strip() for x in line.strip('|').split('|')]
            assert key not in rows
            rows[key] = values
    return rows

def passed(pair):
    return set(pair.split('/')) == {'KKKK'}

def both(pair, code):
    return all(code in p for p in pair.split('/'))

w = table('votes','W')
assert len(w) == 21
arms = 'OSPFC'
ok = {}
for i, arm in enumerate(arms):
    col = {k: row[2+i] for k, row in w.items()}
    ok[arm] = {k for k, pair in col.items() if passed(pair)}
    print(arm, len(ok[arm]), [sum(both(p,c) for p in col.values()) for c in 'XYM'])
risk = {k for k,row in w.items() if any(both(row[2],c) for c in 'XY')}
print('独有修复', (ok['C'] & risk).difference(*(ok[a] for a in 'OSPF')))
print('任一版本挽回', risk.intersection(set.union(*ok.values())))
print('伤及原通过', sorted(ok['O'] - ok['C']))
print('任一残句', sorted(k for k,row in w.items() if 'B' in row[-1]))

for file, prefix, total in [('diagnostic','U',36),('counterfactual','T',48)]:
    rows = table(file,prefix)
    assert len(rows) == total
    for row in rows.values():
        x,n = Counter(row[-4:-1]).most_common(1)[0]
        assert row[-1] == (x if n >= 2 else '?' * (3 if prefix == 'T' else 1))
    print(prefix, [sum(row[i] == row[-5] for row in rows.values()) for i in range(-4,0)])
    print('多数整组全对', sum(all(row[-5] == row[-1] for row in rows.values()
                            if row[0] == group) for group in {r[0] for r in rows.values()}))
    if prefix == 'T':
        print('检索排名', Counter(row[3] for row in rows.values()))
    else:
        print('已知长度前缀', sum(row[-5] == '123'[:len(row[-5])] for row in rows.values()))

r = table('repeat','W')
assert len(r) == 12
print('拆分重评', [sum(passed(row[i]) for row in r.values()) for i in range(3)])
print('两轮均胜前缀', sorted(k for k,row in r.items()
    if k in ok['C'] - ok['F'] and passed(row[2]) and not passed(row[1])))
b = table('replay','W')
assert len(b) == 14
for j in (1,2,3):
    restored = [k for k,row in b.items() if k in risk and passed(row[j])
                and any(both(row[1],c) for c in 'XY')]
    print('旧配置', j, restored, '原对照通过', sum(passed(b[k][j]) for k in ok['O']))
```
