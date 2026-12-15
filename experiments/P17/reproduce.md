# P17 离线复算

把 [metrics.md](metrics.md)、[audit.md](audit.md) 和 [stress.md](stress.md) 放在同一目录，把第一段保存为 verify.py，在该目录用 Python 3 运行 python verify.py。可以重算判断、段号、引文匹配、全对、组间净变化和检索压力测试。公开数据只含派生标记。逐字核查依赖未公开的题目、答卷和库内原文，不能仅凭公开表格复查语义。

## 复算程序

~~~python
"""Python 3. Run in the directory containing the public markdown tables."""
from pathlib import Path
def lines(file,size):
 for line in Path(file+'.md').read_text(encoding='utf8').splitlines():
  if line.startswith('| '):
   a=[s.strip() for s in line.strip('|').split('|')]
   if len(a)==size and a[0]!='---':yield a
arms='LASF'
valid=list(range(1,21));null=list(range(21,25))
D={};T={}
for q,g,t,ref,vis,y,r,ver,width,key in lines('metrics',10):
 if not q.startswith('T'):continue
 i=int(q[1:]);ref,vis,r,ver,width=map(int,[ref,vis,r,ver,width])
 assert (i,g) not in D and T.setdefault(i,t)==t and (t=='U')==(i in null)
 assert g in list(arms) and ref==int(i in valid) and 0<=r<=2 and (r==0)==(y=='U')
 assert 0<=ver<=int(r>0) and 0<=vis<=1 and 0<width<=248
 a=y==t;hit=r>0 and r==ref
 D[i,g]=([int(z) for z in (a,r>0,hit,ver,hit and ver,a and hit,a and hit and ver,a and hit and ver and vis)],key,width,vis,y,r)
assert len(D)==96
def good(i,g):return D[i,g][0][6] if i in valid else D[i,g][0][0]
def stats(g):
 return [sum(D[i,g][0][k] for i in valid) for k in range(8)]+[sum(1-good(i,g) for i in null)]
for g,*v in lines('metrics',10):
 if g in list(arms):
  s=stats(g)
  assert s==list(map(int,v))
  print(g,s,'precision',s[4],s[1],'including nulls',s[4],s[1]+s[-1],'visible',sum(D[i,g][3] for i in valid),'chars',sum(D[i,g][2] for i in T))
def change(a,b):
 same=[i for i in valid if D[i,a][1]==D[i,b][1]]
 wins=[i for i in valid if good(i,b)>good(i,a)]
 loss=[i for i in valid if good(i,b)<good(i,a)]
 return [len(wins),len(loss),len(same),sum(good(i,a)!=good(i,b) for i in same),sum(good(i,b)-good(i,a) for i in valid if i not in same)]
for pair,*v in lines('metrics',6):
 if '→' not in pair:continue
 a,b=pair.split('→')
 assert change(a,b)==list(map(int,v))
 print(pair,change(a,b))
for n,q,g,v,a,b in lines('audit',6):
 if n.startswith('V'):
  assert good(int(q[1:]),g)==int(v) and a in 'KXDM' and b in 'KXDM'
  print(n,q,g,a,b)
for typ in ('D','P'):
 hs={}
 for q,k,r,*v in lines('stress',11):
  if k==typ and q.startswith('T'):
   hs[int(q[1:])]=[int(r)]+list(map(int,v))
 assert len(hs)==20
 print(typ,'top 5',sum(0<u[0]<=5 for u in hs.values()),'hits/visible', [sum(u[j] for u in hs.values()) for j in range(1,9)])
f,l=stats('F'),stats('L')
print('numeric screen before audit',change('L','F')[4]>=3 and f[0]>l[0] and f[4]*l[1]>=l[4]*f[1] and not f[-1])
~~~

## 实际使用的 P16 定位及选段函数

下面是核心函数，展示打分与回退逻辑，依赖本地检索库。不是独立运行程序。程序、语料和题目均在生成前锁定，详见[登记](protocol.md)。对输入 t=2 只改变显示位置，t=5 则对前五段评分后截到两段。没有在 P17 根据结果改权重。

~~~python
"""Exploratory localization ablation after inspection of missed cases. Does not call any LLM."""
from p16_fields import *
def choose(q,j):
 text=db[j][0]
 terms=grams(q)
 pieces=[u for u in spans(j) if len(u[3])>=4]
 if not pieces:return 0,render(j,q,'C')
 freq=Counter(t for a,b,h,s in pieces for t in grams(s))
 shared=grams(title(j)+src(j)['section'])
 def best(u):
  a,b,h,s=u
  matches=(grams(s)&terms)-shared
  # Prefer specific terms that identify one row, not a repeated label
  return sum(value(Counter({t:1}))/math.sqrt(freq[t]) for t in matches)+.14*value(grams(h)&terms)
 u=max(pieces,key=best)
 a,b,h,s=u;z=best(u)
 if not z or b-a>105:return z,render(j,q,'C')
 lead=title(j)
 extra=(h+'…') if h and h not in s and len(h)<24 else ''
 k=124-len(lead)-len(extra)
 if len(s)>k:return z,render(j,q,'C')
 start=max(0,min(a-(k-len(s))//2,len(text)-k))
 return z,lead+extra+text[start:start+k]
def focus(q,t):
 pool=order(q,False)[:t];b=e.rank(q)
 sel={j:choose(q,j) for j in pool}
 def score(j):
  reg=src(j)['region'];hit=reg and reg[-2:] in q
  return sel[j][0]+9*b[e.keys[j]]/b[e.keys[pool[0]]]+10*bool(hit)
 ids=sorted(pool,key=score,reverse=True)[:2] if t>2 else pool
 return [(j,sel[j][1]) for j in ids]
~~~
