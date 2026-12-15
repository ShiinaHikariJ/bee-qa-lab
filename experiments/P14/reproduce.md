# 离线复算

下载 [目标表](display.md)、[答卷表](metrics.md)、[盲审票](audit.md) 到同一目录。用 Python 3 在该目录运行下方代码，可复算 76 份、各层统计、三道历史规则、字符数和抽查标记。没有公开题目与原文，复算不能重新判定关键短语本身是否选得恰当。

~~~python
from pathlib import Path
from collections import Counter
def rows(name,size):
 for s in Path(name+'.md').read_text(encoding='utf8').splitlines():
  if not s.startswith('| '):continue
  items=[w.strip() for w in s.strip('|').split('|')]
  if len(items)==size and items[0]!='---':yield items
arms='BSAL'
refs={}
for i,src,y,ref,*a in rows('display',13):
 if not i.startswith(('N','H')):continue
 assert i not in refs
 refs[i]=src,y,ref,list(map(int,a[:4])),list(map(int,a[4:8]))
assert len(refs)==19
ans={}
for i,g,y,r,n,d,c,v,p in rows('metrics',9):
 if i not in refs:continue
 src,t,u,seen,length=refs[i]
 z=arms.index(g)
 assert (i,g) not in ans and (int(d),int(c),int(v))==(int(y==t),int(r==u),seen[z])
 assert int(p)==int(y==t and r==u and seen[z] and int(n)<=50)
 ans[i,g]=int(p),int(y==t and r==u and int(n)<=50),int(d),int(v),int(y=='U'),int(y!=t and y!='U')
assert len(ans)==76
for label,g,*expected in rows('metrics',10):
 if g not in arms:continue
 pairs={'新题':range(1,9),'数值':range(1,5),'其余':range(5,9)}[label]
 def result(j,b):return ans['N%d%d'%(j,b),g]
 def cnt(k):return sum(result(j,b)[k] for j in pairs for b in (0,1))
 totals=[cnt(0)]+[sum(result(j,0)[k]*result(j,1)[k] for j in pairs) for k in range(4)]+[cnt(k) for k in (2,4,5)]
 assert totals==list(map(int,expected)),(label,g,totals)
 print(label,g,totals)
for g in arms:
 print(g,'historical',sum(ans[i,g][0] for i in refs if i.startswith('H')),'chars',sum(v[-1][arms.index(g)] for i,v in refs.items() if i.startswith('N')))
for v,g,i,p,a,b in rows('audit',6):
 if v.startswith("V"):
  assert ans[i,g][0]==int(p) and a in 'KXD' and b in 'KXD'
  print(v,g,i,a,b)

~~~
