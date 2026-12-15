# P15 离线复算

将 [metrics.md](metrics.md) 和 [audit.md](audit.md) 存到同一目录，把第一段代码保存为 verify.py。在该目录运行 python verify.py。只用 Python 3 标准库。第二段是另行检查的归属规则，不参与主指标计算。

## 逐题核对

~~~python
"""Run next to metrics.md and audit.md. Python 3, no dependencies."""
from pathlib import Path
from collections import Counter
def table(f,n):
 for line in Path(f+'.md').read_text(encoding='utf8').splitlines():
  if line.startswith('| '):
   xs=[x.strip() for x in line.strip('|').split('|')]
   if len(xs)==n and xs[0]!='---':yield xs
arms='BHCL'
truth={};answers={};types={};group={}
for q,p,kind,t,u,g,y,r,c in table('metrics',9):
 if not q.startswith('T'):continue
 assert g in arms and y in 'YNU' and r in '012' and (r=='0')==(y=='U')
 assert truth.setdefault(q,(t,u))==(t,u) and types.setdefault(q,kind)==kind and group.setdefault(q,int(p))==int(p)
 assert (q,g) not in answers
 answers[q,g]=y,r
 assert int(c)==int((y,r)==(t,u))
assert len(truth)==26 and len(answers)==104
valid=[i for i in truth if truth[i][1]!='0']
assert len(valid)==20 and Counter(group[i] for i in valid)==Counter({j:2 for j in range(1,11)})
def ok(i,g):return truth[i]==answers[i,g]
def calc(label,g):
 ks=[i for i in valid if label in ('全部',types[i]) or (label=='同判' and group[i]<=4) or (label=='异判' and group[i]>4) or (label=='局部' and group[i]>7)]
 wrong=[i for i in ks if answers[i,g][1] not in ('0',truth[i][1])]
 return [len(ks),sum(ok(i,g) for i in ks),len(wrong),sum(answers[i,g][1]=='0' for i in ks),
 sum(answers[i,g][0]==truth[i][0] for i in wrong),sum(answers[i,g][0] not in ('U',truth[i][0]) for i in ks),
 sum(all(ok(i,g) for i in ks if group[i]==p) for p in {group[i] for i in ks})]
seen=set()
for label,g,*a in table('metrics',9):
 if label not in ('全部','同判','异判','转述','直称','局部'):continue
 assert calc(label,g)==list(map(int,a))
 seen.add((label,g))
assert len(seen)==24
mis={g:sum(not ok(i,g) for i in truth if i not in valid) for g in arms}
for g,n,k,a,b in table('metrics',5):
 if g not in arms:continue
 assert [int(n),int(k),int(a),int(b)]==[6,mis[g],6-mis[g],20-calc('全部',g)[3]]
 print(g,calc('全部',g),'unsupported assertions',mis[g])
for g in 'HC':
 v=calc('全部',g)
 passed=all(calc('全部',k)[2]>=v[2]+2 and calc('全部',k)[1]<v[1] for k in 'BL') and v[3]<=calc('全部','B')[3] and mis[g]<=mis['B']
 print('screen',g,passed)
for key,q,g,c,a,b in table('audit',6):
 if key.startswith('V'):
  assert ok(q,g)==bool(int(c)) and a in 'KXD' and b in 'KXD'
  print(key,q,g,a,b)
~~~

## 表号定位规则

传入截至当前行末的去空白文本，返回简单向前寻找和加边界判断的两个表号。输入可限本块，或前接同文献上一块。[检查结果及局限](source.md)列出对应的 14 个目标。未附私有文献，无法仅靠公开材料重跑这个定位实验。

~~~python
"""Diagnostic on already inspected sources, never feeds the answer prompts."""
import re
pattern=re.compile(r'表(?:[A-Z]\.)?\d+')
stop=re.compile(r'(?:\d{1,2}\.){1,3}\d{1,2}[\u4e00-\u9fff]|附录[A-Z]（(?:资料性|规范性)）')
def locate(text):
 hits=[]
 for m in pattern.finditer(text):
  tail=text[m.end():]
  if re.match(r'(?:的?规定|表|[.。])',tail):continue
  if not re.match(r'[\u4e00-\u9fff]{2}',tail):continue
  hits.append(m)
 if not hits:return '-','-'
 m=hits[-1]
 return m[0],'-' if stop.search(text[m.end():]) else m[0]
~~~
