# 离线复算

把 [机械核对](metrics.md)、[抽查表](audit.md) 和 [代号检查](keys.md) 下载到同一目录，在此目录内用 Python 3 运行下面代码。检查 72 个展开行、69 份生成、双过对、保留题与代号测试。没有公开题干、代号或图片，公开表格仅支持计数复算，不能独立鉴别题义和模型预测准确性。

~~~python
from pathlib import Path
from collections import Counter
def rows(f,n):
 for line in Path(f+'.md').read_text(encoding='utf8').splitlines():
  if not line.startswith('| '):continue
  a=[s.strip() for s in line.strip('|').split('|')]
  if len(a)==n and a[0] not in ['---','路径','抽查号']:yield a
records={}
for g,i,kind,y,a,t,r,n,u,v,w,m,source in rows('metrics',13):
 assert (g,i) not in records
 scores=[int(y==a),int(t==r),int(int(n)<=60)]
 assert scores==list(map(int,[u,v,w])) and all(scores)==bool(int(m))
 records[g,i]=source,y,a,t,r,n,int(m)
assert len(records)==72
for (g,i),v in records.items():assert records[v[0],i]==v
assert sum(g==a[0] for (g,i),a in records.items())==69
for g,size,unique,dec,cites,count,pairs,miss,scope in rows('metrics',9):
 d={i:v for (h,i),v in records.items() if h==g}
 assert len(d)==18 and Counter(v[1] for v in d.values())=={'Y':6,'N':6,'U':6}
 z=[sum(v[0]==g for v in d.values()),sum(v[1]==v[2] for v in d.values()),sum(v[3]==v[4] for v in d.values()),sum(v[-1] for v in d.values()),sum(d['T%d0'%j][-1]*d['T%d1'%j][-1] for j in range(1,7)),*[sum(v[2]=='U' for i,v in d.items() if i.startswith(s)) for s in 'MS']]
 assert z==list(map(int,[unique,dec,cites,count,pairs,miss,scope]))
 print(g,z)
for name,g,i,m,a,b in rows('audit',6):
 assert records[g,i][-1]==int(m) and a in 'KDX' and b in 'KDX'
 print(name,g,i,a,b)
ident=list(rows('keys',5))
ident=[a for a in ident if a[1] in ['1','2','3'] and a[2] in ['对','误取','漏取']]
assert len(ident)==24
for j in range(2,5):print(Counter(r[j] for r in ident))

~~~
