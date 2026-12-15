# P16 复算与提取代码

## 离线复算

把 [extraction.md](extraction.md)、[retrieval.md](retrieval.md)、[metrics.md](metrics.md)、[audit.md](audit.md) 放在同一目录。把第一段保存为 verify.py，在该目录用 Python 3 运行 python verify.py。可核对各题组统计、候选召回、门槛与附录敏感性分析。公开资料不含原始文献、问题及模型逐字答卷，不能单独复原检索、生成或核验金标。

~~~python
from pathlib import Path
from collections import Counter
def lines(f,n):
 for s in Path(f+'.md').read_text(encoding='utf8').splitlines():
  if s.startswith('| '):
   v=[s.strip() for s in s.strip('|').split('|')]
   if len(v)==n and v[0]!='---':yield v
arms='BLCR'
A=range(1,21)
def idx(q):return int(q[1:])
def total(ids,p):return sum(int(p(i)) for i in ids)
fields={}
for q,h,c,n in lines('extraction',4):
 if q.startswith('T'):fields[idx(q)]=[int(h),int(c),int(n)]
assert len(fields)==20 and sum(h for h,c,n in fields.values())==20 and sum(c for h,c,n in fields.values())==13
diag={}
for q,f,r,s,n in lines('extraction',5):
 if q.startswith('T'):diag[idx(q)]=list(map(int,[f,r,s,n]))
assert len(diag)==15 and [sum(u[k] for u in diag.values()) for k in range(3)]==[15,13,8]
D={}
for q,g,k,r,b,v,n in lines('retrieval',7):
 if not q.startswith('T'):continue
 i=idx(q);D[i,g]=tuple(map(int,[k,r,b,v,n]))
 assert int(r)==(int(k) if k in ('1','2') else 0) and int(v)<=int(b)<=int(int(r)>0)
assert len(D)==120
for i in A:
 assert len({D[i,g][0] for g in 'BLCS'})==1
for g,k1,k2,k5,b,v,l in lines('retrieval',7):
 if g not in list(arms+'S'):continue
 totals=[total(A,lambda i:0<D[i,g][0]<=k) for k in (1,2,5)]+[total(A,lambda i:D[i,g][k]) for k in (2,3)]+[total(range(1,25),lambda i:D[i,g][4])]
 assert totals==list(map(int,[k1,k2,k5,b,v,l]))
 print('retrieval',g,totals)
X={};truth={}
for q,g,t,y,r,p in lines('metrics',6):
 if not q.startswith('T'):continue
 i=idx(q);r=int(r)
 assert truth.setdefault(i,t)==t and (t=='U')==(i>20) and (r==0)==(y=='U') and 0<=r<=2
 good=y==t and r==D[i,g][1]
 assert int(p)==int(good)
 X[i,g]=y,r,good
assert len(X)==96
counts={}
for g,n,j,v,w,u,o,h,f in lines('metrics',9):
 if g not in list(arms):continue
 totals=[20,total(A,lambda i:X[i,g][2]),total(A,lambda i:X[i,g][2] and D[i,g][3]),
 total(A,lambda i:X[i,g][1] not in (0,D[i,g][1])),total(A,lambda i:X[i,g][0]=='U'),
 total(A,lambda i:X[i,g][0] not in ('U',truth[i])),total(A,lambda i:X[i,g][0]==truth[i]),total(range(21,25),lambda i:X[i,g][0]!='U')]
 assert totals==list(map(int,[n,j,v,w,u,o,h,f]))
 counts[g]=totals
 print('answers',g,totals,'including appendix',totals[1]+int(X[13,g][:2]==('N',1)))
assert len(counts)==4
for a in arms:
 for b in arms:
  if a+b in ('BL','BC','LC','CR'):
   print(a+'->'+b,'wins', [i for i in A if X[i,b][2] and not X[i,a][2]],'losses',[i for i in A if X[i,a][2] and not X[i,b][2]])
for n,q,g,flag,a,b in lines('audit',6):
 if n.startswith('V'):
  assert int(flag)==X[idx(q),g][2] and a in 'KXD' and b in 'KXD'
  print(n,q,g,a,b)
print('numeric screen before audit',counts['C'][1]>=counts['L'][1]+3 and all(counts['C'][k]<=counts['L'][k] for k in (3,7)))


for t,expected in [('F2',[18,16,16]),('F5',[20,18,18])]:
 hits={idx(q):list(map(int,[r,b,v])) for q,g,r,b,v in lines('focus',5) if g==t}
 assert len(hits)==20 and [sum(a[k] for a in hits.values()) for k in range(3)]==expected
 print(t,expected,'restored',[i for i in A if not D[i,'C'][3] and hits[i][2]])
~~~

## 冻结版本的结构提取

为便于试用，将输入改成按原文顺序排列的字典列表 records。每项需要 doc_id、section 和 text。输出为各段去空白正文和若干片段。片段字段依次为起点、终点、自动标签和该段文字。标签是局部归属，未恢复 PDF 坐标及完整目录树。

~~~python
import re
def clean(s):return ''.join(s.split())
def build(records):
 db={};last=None;app=table=''
 for j,d in enumerate(records):
  meta=clean(d['section'].split('>')[-1])
  group=(d['doc_id'],meta)
  if group!=last or not meta.startswith('附录'):app=table=''
  last=group
  head=''; units=[];raw=''
  for line in d['text'].splitlines():
   s=clean(line)
   if not s:continue
   if re.match('^(附录[A-Z]|参考文献)',s):app=table=head=''
   if re.fullmatch(r'(?:\d+(?:\.\d+)*[一-龥]{2,16}|[一-龥]{2,10})',s) and not re.match(r'\d+(?:\.\d+)*[应宜可须]',s):
    head=s;table=app=''
   if re.match(r'^\d+(?:\.\d+)+[一-龥]',s):
    table=app=''
    if re.match(r'^\d+',head) and not s.startswith(re.match(r'^\d+(?:\.\d+)*',head)[0]+'.') and s!=head:head=''
   # split before captions, after sentences, before taxonomic rows and numbered list items
   cuts={0,len(s)}
   for m in re.finditer(r'(?<=[。；])|(?=表(?:[A-Z]\.)?\d+(?:（续）|[一-龥]))|(?=[一-龥]{2,9}科[A-Z])',s):
    p=m.start()
    if p>0 and s[p:p+1]!='表' and s[p-1] not in '。；' and re.match('[一-龥]',s[p-1]):continue
    cuts.add(p)
   z=sorted(cuts)
   for l,r in zip(z,z[1:]):
    part=s[l:r]
    a=re.search('（(?:资料性|规范性)(?:附录)?）',part)
    if a:app=a[0]
    t=re.match(r'(表(?:[A-Z]\.)?\d+)(?![\d.])(?!(?:的|规定))(?=（续）|[一-龥])',part)
    if t:table=t[1]
    tag=''.join(dict.fromkeys([app,table or head or meta[:16]]))
    # clauses > 100 chars have no reliable short scope, retain for search
    units.append([len(raw)+l,len(raw)+r,tag,part])
   raw+=s
  assert raw==clean(d['text'])
  db[j]=raw,units
 return db
~~~

## 追加数值解析

此处只展示附加检查中将连续文字转成候选数值的函数。每个结果保留原串、字段、比较词、下界或单值、范围分隔符、上界、单位及后缀。没有单位的表格数值可能不完整，未做单位换算或数值推理。

~~~python
import re
quantity=re.compile(r'(?P<field>(?:[上下]口)?直径|高度|宽度|厚度|板厚|宽|高|长|半径|深|厚)?(?P<op>不少于|不超过|至少(?:要有)?|至多|不低于|小于|大于|[≥≤<>]|约)?(?P<a>\d+(?:\.\d+)?)(?:(?P<sep>—|～|–|-)(?P<b>\d+(?:\.\d+)?))?(?P<unit>kg/箱|km|mm|cm|m|㎞|㎝|毫米|千米|公斤|年|天|种|张|只|个|小时|%|℃|月|(?=\+))(?P<suffix>以上|以下)?')
def parse(s):
 out=[]
 for m in quantity.finditer(s):
  v=m.groupdict('')
  if not v['unit'] and not v['b']:continue
  out.append(dict(**v,span=m[0]))
 return out
~~~
