# P18 离线复算

把 [metrics.md](metrics.md)、[audit.md](audit.md) 和 [windows.md](windows.md) 放在同一目录，把第一段保存为 verify.py，在该目录用 Python 3 运行 python verify.py。可以重算判断、段号、引文匹配、全对、组间净变化和窗口诊断。公开数据只含派生标记。逐字核查依赖未公开的题目、答卷和库内原文，不能仅凭公开表格复查语义。

## 复算程序

~~~python
"""Run beside metrics.md, windows.md and audit.md, using CPython 3."""
from pathlib import Path
def table(f,n):
 for line in Path(f+'.md').read_text(encoding='utf8').splitlines():
  if line.startswith('| '):
   z=[w.strip() for w in line.strip('|').split('|')]
   if len(z)==n and z[0]!='---':yield z
arms='BCLF';valid=range(1,21);missing=range(21,25)
D={};truth={}
def nums(x):
 return set() if x=='-' else set(int(z) for z in x)
for q,g,t,r,s,y,a,ver,l,h,rec,plus,key in table('metrics',13):
 if not q.startswith('T'):continue
 i=int(q[1:]);ref=nums(r);vis=nums(s)
 a,ver,l,h,rec,plus=map(int,[a,ver,l,h,rec,plus])
 assert i in range(1,25) and g in list(arms) and (i,g) not in D and truth.setdefault(i,t)==t and (i>20)==(t=='U')
 assert vis<=ref<={1,2} and (a==0)==(y=='U') and ver<=int(bool(a)) and (i<=20 or not ref)
 assert 0<l+h<=248 and 0<=plus<=56 and (rec==0)==(plus==0)
 tar=a in ref;ans=y==t
 score=[int(v) for v in (ans,a>0,tar,ver,tar and ver,ans and tar,ans and tar and ver,ans and tar and ver and a in vis)]
 D[i,g]=(score,ref,vis,l,h,rec,plus,key,a,y)
assert len(D)==96
for i in truth:
 for a,b in ['BC','LF']:
  x,y=D[i,a],D[i,b]
  assert x[1]==y[1] and sum(x[3:5])==sum(y[3:5])
  assert y[3]-x[3]==(y[6] if y[5]==1 else -y[6]) and ((x[7]==y[7])==(y[6]==0))
def ok(i,g):return D[i,g][0][6 if i<=20 else 0]
def stats(g):
 return [sum(D[i,g][0][j] for i in valid) for j in range(8)]+[sum(not ok(i,g) for i in missing)]
def move(a,b):
 same=lambda i:D[i,a][7]==D[i,b][7]
 return [sum(ok(i,b)>ok(i,a) for i in valid),sum(ok(i,b)<ok(i,a) for i in valid),sum(same(i) for i in valid),sum(same(i) and ok(i,b)!=ok(i,a) for i in valid),sum(ok(i,b)-ok(i,a) for i in valid if not same(i))]
for g,*v in table('metrics',10):
 if g in list(arms):
  t=stats(g)
  assert list(map(int,v))==t
  print(g,t,'precision',t[4],t[1],'with missing',t[4],t[1]+t[-1])
for g,*v in table('metrics',6):
 if '→' in g:
  a,b=g.split('→');m=move(a,b)
  assert m==list(map(int,v))
  print(g,m)
for g in arms:
 z=[D[i,g] for i in valid];adjust=[v for v in z if v[5]]
 print(g,'target, visible',sum(bool(v[1]) for v in z),sum(bool(v[2]) for v in z),'changed, correct direction, cited receiver',len(adjust),sum(v[5] in v[1] for v in adjust),sum(v[5]==v[8] for v in adjust))
for tag,q,g,k,a,b in table('audit',6):
 if tag.startswith('V'):
  assert ok(int(q[1:]),g)==int(k) and a in 'KXDM' and b in 'KXDM'
  print(tag,q,g,a,b)
for a,b in ['BC','LF']:
 u,v=stats(a),stats(b)
 assert u[1] and v[1]
 print('screen before audit',a,b,v[6]-u[6]>=2 and move(a,b)[4]>=2 and v[0]>=u[0] and v[1]>=u[1] and v[1]-v[2]<=u[1]-u[2] and v[1]-v[0]<=u[1]-u[0] and v[-1]<=u[-1] and v[4]*u[1]>=u[4]*v[1])
probe=[list(map(int,v)) for q,*v in table('windows',13) if q.startswith('T')]
assert len(probe)==20
print('retrieval and window checks',[sum(v[k] for v in probe) for k in range(12)])
~~~

## 调配规则

以下是本次锁定的程序，用于检查调配和扣分逻辑。依赖原有语料及 [P16](../P16/protocol.md) 的检索与选窗代码，不能脱离原工程直接运行。

~~~python
"""Question-only contiguous text extension. Source and label agnostic."""
import re,math
from p16_engine import db,title,anchor,render,grams,value,order,e,src,canon
STOP='。！？，；;!?'
def base(j,q,budget):
 s=db[j][0];label=title(j)
 size=min(len(s),budget-len(label));p=anchor(j,q)[0]
 left=max(0,min(len(s)-size,p-size//2))
 return left,left+size
def coords(j,q):
 s=db[j][0];l,r=base(j,q,124)
 assert title(j)+s[l:r]==render(j,q,'L')
 return l,r
def pair(ids,q,adaptive):
 starts=[coords(j,q) for j in ids]
 def output(coords):
  return [title(j)+db[j][0][l:r] for j,(l,r) in zip(ids,coords)]
 current=output(starts)
 if not adaptive:return current,0,0
 def weight(j,s):
  return value((grams(q)-grams(title(j)))&grams(s))
 def edge(s,k,d):
  if k==0 or k==len(s) or s[k-1] in STOP:return 0.
  # Prefer completing a nearby sentence when the cut touches a query match.
  return 1.0
 def gain(j,s,l,r,a,b):
  extra=weight(j,s[a:b])-weight(j,s[l:r])
  score=extra
  for t,k,new,way in [(s[max(l,r-38):r],r,b,1),(s[l:min(l+38,r)],l,a,-1)]:
   if k==new:continue
   w=weight(j,t)
   complete=edge(s,k,way)-edge(s,new,way)
   if w>=4 and complete>0:score+=min(12,3+.55*w)
   near=s[k:new] if way>0 else s[new:k]
   if w>=4 and re.search(r'[\d%℃≥≤]|不得|不应|至少|以上|以下',near):score+=3
  return score
 ranks=e.rank(q)
 options=[(0,0,0,starts)]
 for u in [0,1]:
  j=ids[u];v=1-u;k=ids[v]
  s=db[j][0];other=db[k][0];l,r=starts[u];m,n=starts[v]
  if ranks[e.keys[j]]<.75*ranks[e.keys[k]]:continue
  # Try both edges and nearby clause boundaries. Retain at least 68 characters in the donor.
  cap=min(56,len(current[v])-68)
  if cap<6:continue
  choices={0,cap,cap//2}
  before=choices|{l-p for p in range(max(0,l-cap),l) if not p or s[p-1] in STOP}
  after=choices|{p-r for p in range(r+1,min(len(s),r+cap)+1) if p==len(s) or s[p-1] in STOP}
  for left in sorted(before):
   for right in sorted(after):
    a,b=max(0,l-left),min(len(s),r+right)
    cost=b-a-(r-l)
    if not 5<=cost<=cap:continue
    h,t=base(k,q,len(current[v])-cost)
    lost=max(0,weight(k,other[m:n])-weight(k,other[h:t]))
    lost+=3*len(set(re.findall(r"\d+(?:[.]\d+)?",other[m:n]))-set(re.findall(r"\d+(?:[.]\d+)?",other[h:t])))
    score=gain(j,s,l,r,a,b)-1.4*lost-.065*cost
    if score<4:continue
    ends=starts.copy();ends[u]=(a,b);ends[v]=(h,t)
    options.append((round(score,6),-cost,u+1,ends))
 score,minus,recv,ends=max(options,key=lambda z:z[:2])
 result=output(ends)
 assert sum(map(len,result))==sum(map(len,current))
 if recv:assert current[recv-1][len(title(ids[recv-1])):] in result[recv-1]
 return result,recv,-minus
~~~
