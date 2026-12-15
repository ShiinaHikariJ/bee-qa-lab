# P19 公开表格复算

将 [metrics.md](metrics.md) 和 [switch.md](switch.md) 放在同一目录，保存下面的代码为 verify.py，在该目录运行 python verify.py。按 B、R、T、X 依次输出主指标、段号且逐字、出引数、短语齐、整对、缺档误用和展示变化数。后面四行依次为换目标的前一、前二、前五和整对前二。

程序只核对公开派生表。原始语料、图像、权重、模型输入输出不公开。完整锁定值参见[登记](protocol.md)。配对程序一项是源文件 SHA-256 小写十六进制字符串经 JSON 编码后的 SHA-256。私有回放核对 24 份对象明细、请求和缓存指纹、96 份判分与展示文本，无需模型调用，不重跑图像模型或全库检索。

~~~python
from pathlib import Path
def records(f):
 for s in Path(f+'.md').read_text(encoding='utf8').splitlines():
  if s.startswith('| '):yield [t.strip() for t in s.strip('|').split('|')]
rows={}
for z in records('metrics'):
 if len(z)!=13 or not z[0].startswith('T'):continue
 t,g,a,c,y,r,k,ref,cite,ver,seen,ok,h=z
 i=int(t[1:])
 correct=ref==cite!='0' and ver=='1'
 good=a==c and y==r and (correct if i<=20 else (c,r,cite)==('-','U','0'))
 assert int(good)==int(ok) and (i,g) not in rows
 assert (0<int(k)<=2)==(ref!='0')
 rows[i,g]=[good,correct,cite!='0',int(seen),h]
assert len(rows)==96
for g in 'BRTX':
 v=[rows[i,g] for i in range(1,25)]
 stats=[sum(r[j] for r in v[:20]) for j in range(4)]
 stats += [sum(a[0] and b[0] for a,b in zip(v[:20:2],v[1:20:2])),sum(not r[0] for r in v[20:])]
 assert stats==[18,18,18,18,9,0]
 print(g,stats,'changed contexts',sum(rows[i,g][4]!=rows[i,'B'][4] for i in range(1,21)))
s=[[int(t) for t in z] for z in records('switch') if len(z)==7 and z[0].isdigit()]
assert [r[:3] for r in s]==[[n,p,j] for n in range(1,5) for p in range(1,4) for j in [1,2]]
for k,g in enumerate('BDTX',3):
 v=[sum(0<a[k]<=n for a in s) for n in [1,2,5]]
 v.append(sum(0<a[k]<=2 and 0<b[k]<=2 for a,b in zip(s[::2],s[1::2])))
 assert [g,*map(str,v)] in list(records('switch'))
 print('switch',g,v)
assert sum(0<a[5]<=2<a[4] for a in s)==sum(0<a[4]<=2<a[5] for a in s)==1
~~~
