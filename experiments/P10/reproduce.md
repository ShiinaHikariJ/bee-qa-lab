# 离线复算

将 [字段路由](routing.md)、[主试验原票](votes.md)、[主试验两轮票](main-aligned.md)、[短问法已有票](short-partial.md) 与下面程序放在同一目录。在该目录以 Python 3.10 以上版本运行，无第三方依赖。程序会核对复用、原始票和路由，输出 [汇总](compare.md) 中的表格。公开数据足以复算票数，不能据此重建私有题目或重做模型生成。

~~~python
from pathlib import Path
from itertools import product
def rows(name,n):
 for line in Path(name+'.md').read_text(encoding='utf8').splitlines():
  v=[a.strip() for a in line.strip('|').split('|')]
  if len(v)==n and v[0].startswith('P') and v[0][1:].isdigit():
   yield v
def table(cols,data):
 print('| '+' | '.join(cols.split())+' |')
 print('| '+' | '.join(['---']*len(cols.split()))+' |')
 for row in data: print('| '+' | '.join(map(str,row))+' |')
 print()
W=['gpt','claude','gemini']
P=['P%02d'%n for n in range(1,21)]
routes={}
for i,w,t,a,b,c,y,z in rows('routing',8):
 assert (a==t)==(y=='1') and int(z)==(b!='0')+(c!='0')
 routes[i,w]=a==t
assert len(routes)==60
def readvotes(name):
 d={}
 for i,h,g,k,w,e,y,n,r,t,a,b,c,f in rows(name+'-aligned',14):
  assert (i,h,g,w) not in d and w in W
  d[i,h,g,w]=(k,e,y,int(n),r,t,a,b,c,f)
 for (i,h,g,w),v in d.items():
  assert d[i,h,v[0],w]==v
 return d
origs={}
for i,h,g,w,e,y,n,r,t,a,b,ok in rows('votes',12):
 assert (e==y and int(n)<=160 and t!='0' and t in r and a[0]==b[0]=='K')==(ok=='1')
 origs[i,h,g,w]=e,y,int(n),r,t,a,b
assert len(origs)==225
for name,arms,paths,parts in [
 ('main','DRAT',[('T','A'),('R','D'),('A','D')],[('主集',P[:16]),('情境',P[:8]),('读数',P[8:16]),('旧题',P[16:])]),
 ('short','BLC',[('C','L'),('C','B'),('L','B')],[('短问',P[:16]),('情境',P[:8]),('读数',P[8:16])])]:
 if name=='short':break
 d=readvotes(name)
 assert len(d)==(300 if name=='main' else 288)
 if name=='main':
  for key,v in origs.items():assert d[key][1:8]==v
 def ok(i,h,g,w,rule):
  if g in 'AT' and not routes[i,w]:return False
  k,e,y,n,r,t,a,b,c,f=d[i,h,{'A':'D','T':'R'}.get(g,g),w]
  if e!=y or n>160:return False
  if rule=='判断':return True
  old=a[0]==b[0]=='K'
  new=c[0]==f[0]=='K'
  if rule=='重评等价':return new and r!='0'
  return t!='0' and t in r and {'首评':old,'重评':new,'两轮':old and new,'机械':True}[rule]
 def count(i,h,g,rule):return sum(ok(i,h,g,w,rule) for w in W)
 def passed(ids,g,rule):return {i for i in ids if min(count(i,h,g,rule) for h in '01')>=2}
 print('## '+('原问法' if name=='main' else '短问法')+'\n')
 rules=['首评','重评','两轮','重评等价','机械','判断']
 def line(label,ids,g):
  v=[count(i,h,g,'重评') for i,h in product(ids,'01')]
  return [label,g,len(ids),sum(v),sum(j>=2 for j in v)]+[len(passed(ids,g,r)) for r in rules]
 table('分组 路径 题数 重评过卷 重评过支 '+' '.join(rules),[line(label,ids,g) for label,ids in parts for g in arms])
 def delta(g,b,r):
  a=passed(P[:16],g,r);v=passed(P[:16],b,r)
  return [g,b,r,len(a)-len(v),' '.join(sorted(a-v)) or '—',' '.join(sorted(v-a)) or '—']
 table('路径 对照 口径 净增 新过 失去',[delta(g,b,r) for g,b in paths for r in rules[:4]])
 unique=[(w,v) for (i,h,g,w),v in d.items() if i in P[:16] and h!='u' and g==v[0]]
 def judge(j):
  ballots=[(v[-4+p],v[-2+p]) for w,v in unique for p,u in enumerate(x for x in W if x!=w) if u==j]
  return [j,len(ballots),sum(a[0]=='X' for a,b in ballots),sum(b[0]=='X' for a,b in ballots),sum(a[0]!=b[0] for a,b in ballots)]
 table('评委 去重票 首评否 重评否 改票',[judge(j) for j in W])
 if name=='main':
  def uline(label,ids,p):
   def u(i,w):
    v=d[i,'u','U',w]
    return v[2]=='U' and v[3]<=160 and v[p]==v[p+1]=='KB'
   return [label,'首评' if p==6 else '重评',len(ids)*3,sum(d[i,'u','U',w][2]=='U' for i,w in product(ids,W)),sum(u(i,w) for i,w in product(ids,W)),sum(sum(u(i,w) for w in W)>=2 for i in ids)]
  table('分组 轮次 未给记录 保留判断 双分支卷 双分支组',[uline(label,ids,p) for label,ids in parts for p in (6,8)])
 print('### 逐题重评\n')
 table('题 '+' '.join(arms),[[i,*['/'.join(str(count(i,h,g,'重评')) for h in '01') for g in arms]] for i in (P if name=='main' else P[:16])])
d={}
for i,h,g,k,w,e,y,n,r,t,a,b,c,f in rows('short-partial',14):
 assert (i,h,g,w) not in d and w in W
 d[i,h,g,w]=(k,e,y,int(n),r,t,a,b,c,f)
assert len(d)==288
for (i,h,g,w),v in d.items():assert d[i,h,v[0],w]==v
unique=[v for (i,h,g,w),v in d.items() if g==v[0]]
assert len(unique)==231
print('## 短问法\n')
table('轮次 已有票 缺票',[ [lab,sum(x!='?' for v in unique for x in v[p:p+2]),sum(x=='?' for v in unique for x in v[p:p+2])] for p,lab in [(6,'首评'),(8,'重评')]])
def test(i,h,g,w,mode,upper):
 k,e,y,n,r,t,a,b,c,f=d[i,h,g,w]
 if y!=e or n>160:return False
 if mode=='判断':return True
 if mode=='等价':
  if r=='0':return False
 elif t=='0' or t not in r:return False
 if mode=='机械':return True
 votes={'首评':[a,b],'重评':[c,f],'两轮':[a,b,c,f],'等价':[c,f]}[mode]
 return all(x.startswith('K') or (upper and x=='?') for x in votes)
def num(i,h,g,m,b):return sum(test(i,h,g,w,m,b) for w in W)
def pairs(ids,g,m,b=False):return {i for i in ids if min(num(i,h,g,m,b) for h in '01')>=2}
def bounds(ids,g,m):
 return '–'.join(str(len(pairs(ids,g,m,b))) for b in (False,True))
def compact(ids,g):
 a=[num(i,h,g,'机械',False) for i,h in product(ids,'01')]
 return [g,len(ids),sum(a),sum(v>=2 for v in a),len(pairs(ids,g,'判断')),len(pairs(ids,g,'机械'))]+[bounds(ids,g,m) for m in ('首评','重评','两轮','等价')]
table('分层 路径 题数 机械过卷 机械过支 判断 机械 首评 重评 两轮 重评等价',[[label]+compact(ids,g) for label,ids in [('全部',P[:16]),('情境',P[:8]),('读数',P[8:16])] for g in 'BLC'])
def diff(g,v):
 a=pairs(P[:16],g,'机械');b=pairs(P[:16],v,'机械')
 return [g,v,len(a-b)-len(b-a),' '.join(sorted(a-b)) or '—',' '.join(sorted(b-a)) or '—']
table('方法 对照 机械净增 新过 失去',[diff(*x) for x in ['CL','CB','LB']])
table('题 B机械 L机械 C机械 B重评 L重评 C重评',[[i,*['/'.join(str(num(i,h,g,'机械',False)) for h in '01') for g in 'BLC'],*[bounds([i],g,'重评') for g in 'BLC']] for i in P[:16]])

~~~
