# 条件补选模块与复用方式

[方法](protocol.md) · [工程测量](cost.md)

接口接受已建立的语料和文档元数据、用户问题，以及上游返回的五个不同来源块编号。B5 的上游为 B3，完整组合的上游为 B4f。输出五个编号及按序展示的资料。引用必须随最终段序重新编号。所有原始资料、题目、权重和机器配置均不随公开源码发布。

本地命令行适配器已在 B3 与 B4f 各 96 条输入上调用，192 条与本轮实验逐一相同。另测空问题、无效块、少于五段、重复来源和未知模式，均拒绝。此检查比较两个入口的实现一致性，不衡量回答质量。尚未接入用户正在使用的巡检应用。

## 复现实验用 Python 源码

本段与锁定实现相同，词元截断使用项目原分词器。上游负责提供五段，补选不调用外部服务。

```python
"""P07 CPU adapter. Inputs: corpus snapshot, metadata, five upstream IDs, text query. No scores/labels."""
import re,math,time
from collections import Counter,defaultdict
from functools import lru_cache
from itertools import islice
def norm(s):return re.sub('[^0-9a-z一-龥]','',s.lower())
def grams(s):
 t=norm(s)
 return Counter(t[i:i+2] for i in range(len(t)-1))
def canon(s):return s.split('@')[0]
def dedup(ids):
 used=set()
 for v in ids:
  if canon(v) not in used:
   used.add(canon(v));yield v
class Engine:
 def __init__(self,chunks,docs):
  self.db={r['chunk_id']:r for r in chunks if r['ctx'].get('useful',True) is not False}
  self.keys=list(self.db)
  self.pos={i:j for j,i in enumerate(self.keys)}
  self.post=defaultdict(list);self.length={};self.features={}
  self.names=set();self.regions=set()
  for i,r in self.db.items():
   title=docs[r['doc_id']]['title']
   f=grams(title+' '+r['text'])
   self.length[i]=sum(f.values())
   for t,n in f.items():self.post[t].append((i,n))
   m=re.match(r'(?:[a-z0-9]+/[a-z]+)\s*\d+',title.lower())
   if m:self.names.add(norm(m[0]))
   a=r['region']
   if re.fullmatch('[一-龥]{2,6}',a) and a not in ['通用','中国','全球','亚洲','非洲']:self.regions.add(a)
   self.features[i]=norm(title+a+r['section']+r['species']+r['text']).replace('西方蜜蜂','意蜂').replace('中华蜜蜂','中蜂')
  self.avg=sum(self.length.values())/len(self.keys)
 def match(self,s):
  return {n for n in self.names if n in norm(s)}|{a for a in self.regions if a in s or a[-2:] in s}|{a for a in ['中蜂','意蜂','春','夏','秋','冬','流蜜期','缺蜜','失王','无王','有王','封盖','未封盖','初期','后期','以前','以后','交替','分蜂','工蜂产卵'] if a in s}
 def rank(self,s):
  b=Counter()
  for t in grams(s):
   row=self.post.get(t,[])
   idf=math.log((len(self.keys)+1)/(len(row)+.5))
   for i,n in row:b[i]+=idf*n*2.2/(n+1.2*(.25+.75*self.length[i]/self.avg))
  return b
 def supplement(self,s,original,lexical=False):
  assert len(original)==len(set(map(canon,original)))==5 and all(x in self.db for x in original)
  anchors=original[:3]
  more=[]
  for i in anchors:
   j=self.pos[i]
   for k in [j-1,j+1]:
    if 0<=k<len(self.keys) and self.db[self.keys[k]]['doc_id']==self.db[i]['doc_id']:more.append(self.keys[k])
  b=self.rank(s);items=b.most_common(40);peak=items[0][1] if items else 1
  pool=list(dedup(original+[i for i,_ in items]+more))
  floor={original[3]:.86,original[4]:.77};conditions=self.match(s)
  def f(i):
   B=max(b[i]/peak,floor.get(i,0))
   A=sum(c in self.features[i] for c in conditions)/max(1,len(conditions))
   return .3*B+(.2*A if not lexical else 0)
  return anchors+sorted(pool[3:],key=f,reverse=True)[:2]
 def render(self,ids,background,tokenizer):
  lines=[];lens=[]
  for n,i in enumerate(ids,1):
   r=self.db[i]
   title=r['ctx']['context'] if background else r['section']
   z=tokenizer.encode(f'[{n}] {title}\n'+r['text'],add_special_tokens=False).ids
   lens.append(len(z))
   lines.append(tokenizer.decode(z[:600]))
  return '\n\n'.join(lines),lens
```
