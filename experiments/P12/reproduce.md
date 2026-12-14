# 复算

将 [目标表](retrieval.md)、[作答表](metrics.md)、[抽查表](audit.md) 和 [时间表](order.md) 放在同一目录，使用 Python 3 在该目录运行下列代码。公开编号可以复核候选命中、答卷判分与局部排序，不包含题库和档案全文。B 缺少独立生成结果，不用 K 代填。

~~~python
from pathlib import Path
def data(f,n):
 for line in Path(f+'.md').read_text(encoding='utf8').splitlines():
  a=[s.strip() for s in line.strip('|').split('|')]
  if line.startswith('| ') and len(a)==n and a[0]!='---':yield a
ref={a[0]:a[1:] for a in data('retrieval',11) if a[0][0] in '甲乙丙'}
assert len(ref)==24
main=[i for i,v in ref.items() if v[3]=='0']
assert len(main)==15 and all(v[4]==v[5] for v in ref.values())
hits=[sum(ref[i][1] in ref[i][j].split(',') for i in main) for j in range(4,9)]
assert hits==[14,14,15,15,6]
print('B K T F rotated',hits)
runs={}
for g,i,y,r,f,n,inset,ok,post in data('metrics',9):
 if i not in ref:continue
 assert (g,i) not in runs
 v=ref[i]
 code=y==v[2];record=r==v[1];field=f==v[3]
 assert int(inset)==int(r=='0' or r in v[4+'BKTF'.index(g)].split(','))
 assert int(ok)==int(code and record and field and int(n)<=60)
 if i not in main:assert int(post)==int(y=='U' and field)
 runs[g,i]=code,record,code and record,field,int(ok)
assert len(runs)==72
for g,chars,y,r,j,p,u,h,ok in data('metrics',9):
 if not chars.isdigit() or g not in ('K','T','F'):continue
 totals=[sum(runs[g,i][s] for i in main) for s in (0,1,2)]
 totals+=[sum(all(runs[g,k+str(n+m)][2] for m in (0,1)) for k in '甲乙丙' for n in [1,3])]
 totals+=[sum(runs[g,i][s] for i in ref if i not in main) for s in [0,3]]
 totals+=[sum(runs[g,i][4] for i in ref)]
 assert totals==list(map(int,[y,r,j,p,u,h,ok]))
 print(g,totals)
for key,g,i,ok,a,b in data('audit',6):
 if key.startswith('V'):
  assert int(ok)==runs[g,i][4] and a in 'KXD' and b in 'KXD'
  print(key,g,i,a,b)

n=0
for i,typ,wanted,c1,c2,hit,pick,ok in data('order',8):
 if i not in main:continue
 n+=1
 assert int(hit)==int(wanted in (c1,c2))
 v=wanted if typ=='日期' else (max(c1,c2) if typ=='最新' else min(c1,c2))
 assert v==pick and int(ok)==int(pick==wanted)
assert n==15

~~~
