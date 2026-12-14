# P13 公开结果复算

在同一目录下保存 [目标与展示位置](retrieval.md) 和 [逐题答卷](metrics.md)。将以下程序保存为 Python 3 文件，在该目录运行。检查记录、图片及文献位置、两项通过与否、复用、缺测和各组总数。复算只确认与公开表一致，未独立验证题库、图像预测本身或语义表达。

~~~python
from pathlib import Path
from collections import Counter
def table(file,n):
 for line in Path(file+'.md').read_text(encoding='utf8').splitlines():
  if not line.startswith('| '):continue
  row=[v.strip() for v in line.strip('|').split('|')]
  if len(row)==n and row[0] in ('B','R','T','C'):yield row
refs={};votes={}
for g,i,s,y,f,v,l,r,p,show,allin,n in table('retrieval',12):
 assert (g,i) not in refs and 0<int(n)<=480
 assert int(allin)==int(show=='1' and '0' not in (l,r,p))
 refs[g,i]=[s,y,f,v,l,r,p,show]
assert len(refs)==48
for row in table('metrics',15):
 g,i,a,d,z,h,w,o,n=row[:9]
 s,y,f,v,l,r,p,show=refs[g,i]
 doc=d==l and show=='1'
 slot=z==r!='0'
 photo=o==p!='0' and w==v
 main=doc and slot and a==y and h==f
 expected=[doc,slot,photo,main,a==y and w==v,main and photo and int(n)<=70]
 assert list(map(int,row[9:]))==expected
 votes[g,i]=row[2:]
assert len(votes)==48
for (g,i),v in votes.items():
 s=refs[g,i][0]
 assert votes[s,i]==v and refs[s,i]==refs[g,i]
for g in 'BRTC':
 ids=[i for a,i in refs if a==g]
 summary=[sum(int(votes[g,i][j]) for i in ids) for j in range(7,13)]
 actual=next(row for row in table('metrics',9) if row[0]==g)
 assert summary==list(map(int,actual[1:7]))
 missing=[i for i in ids if refs[g,i][2]=='V']
 assert len(missing)==3
 assert int(actual[7])==sum(votes[g,i][0]=='U' and votes[g,i][3]=='V' for i in missing)
 assert int(actual[8])==sum(int(votes[g,i][-1]) for i in missing)
 print(g,summary, 'unique',sum(refs[g,i][0]==g for i in ids))
assert sum(v[0]==g for (g,i),v in refs.items())==26

~~~
