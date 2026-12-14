# 复算匿名结果

在 experiments/P08 下运行以下 Python 3 代码即可重算主试验和旧题命中数。公开数据可核查多数票、同文复用、引用覆盖和题级增减。私人库、原题、模型权重和回答全文未随仓库发布，无法从公开记录重建检索或判断具体事实。五段补选逻辑见 [P07](../P07/implementation.md)，本轮检索参数见[方案](protocol.md)。

~~~python
from pathlib import Path
from collections import defaultdict
from itertools import product
import re
base=Path.cwd()
def table(name,head):
 rows=base.joinpath(name+'.md').read_text(encoding='utf8').splitlines()
 i=next(j for j,r in enumerate(rows) if r.startswith('| '+head+' |'))
 out=[]
 for r in rows[i+2:]:
  if not r.startswith('| '):break
  out.append([x.strip() for x in r.strip('|').split('|')])
 return out
arms='B1 B2 B3 Alt3 B5'.split()
old=table('dense','旧题')
assert len(old)==96 and sum(int(r[2]) for r in old)==180
for j,g in enumerate(arms,3):
 x=[int(r[j]) for r in old]
 print(g,'R12',sum(r[2]==r[j] for r in old),sum(x),sum(i>0 for i in x))
cur=table('curation','编号')
allq=[r[0] for r in cur]
clear=[q for q,k,f,v,t in cur if v.count('A')>=2 and 'C' not in v]
assert len(clear)==10 and len(allq)==len(set(allq))==22
block={}
for q,n,a,b,c,d in table('support','编号 | 段'):
 assert len(a)==len(b)==len(c)==len(d)
 assert d==''.join('1' if s.count('1')>=2 else '0' for s in zip(a,b,c))
 assert (q,n) not in block
 block[q,n]={i for i,b in enumerate(d) if b=='1'}
rank={}
for q,*cols in table('support','编号 | B1'):
 for g,s in zip(arms,cols):
  rank[q,g]=s.split()
  assert len(rank[q,g])==5
 assert rank[q,'B3'][:3]==rank[q,'Alt3'][:3]==rank[q,'B5'][:3]
def points(q,g,ref='12345'):
 return set().union(*(block[q,rank[q,g][int(i)-1]] for i in ref if i!='0'))
z={}
for q,g,w,h,ref,a,b,y in table('grades','编号'):
 assert y==str(int(a==b=='KKK'))
 assert rank[q,g]==rank[q,h]
 assert (q,g,w) not in z
 z[q,g,w]=(int(y),ref,h)
authors=['gpt','claude','gemini']
assert len(z)==330
for (q,g,w),(y,r,h) in z.items():assert (y,r,h)==z[q,h,w]
def passed(q,g):return sum(z[q,g,w][0] for w in authors)
need={}
for q,t,n,p,*cells in table('metrics','题 | 分组'):
 need[q]=int(n)
 assert int(p)==len(set.union(*(points(q,g) for g in arms)))
 for g,v in zip(arms,cells):
  assert v==f'{len(points(q,g))}/{passed(q,g)}'
for subset in [clear,allq]:
 for g in arms:
  full=sum(len(points(q,g))==need[q] for q in subset)
  cited=sum(len(points(q,g,z[q,g,w][1]))==need[q] for q,w in product(subset,authors))
  print(len(subset),g,'全点题、双过卷、过题、引段全点卷',full,sum(passed(q,g) for q in subset),sum(passed(q,g)>=2 for q in subset),cited)
 for g in ['B3','Alt3']:
  print('B5 对',g,'新过',[q for q in subset if passed(q,'B5')>=2>passed(q,g)],'失去',[q for q in subset if passed(q,g)>=2>passed(q,'B5')])


~~~
