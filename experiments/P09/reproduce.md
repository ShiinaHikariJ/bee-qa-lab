# 公开票复算

在本目录用 Python 3 运行下方代码。可复算答卷与证据票、同文复用和各项统计。仅凭匿名文件无法重建私有资料及模型的事实判断。

~~~python
from pathlib import Path
from collections import defaultdict
def table(f,head):
    data=Path(f+'.md').read_text(encoding='utf8').splitlines()
    i=next(j for j,row in enumerate(data) if row.startswith('| '+head+' |'))
    rows=[]
    for row in data[i+2:]:
        if not row.startswith('| '):break
        rows.append([x.strip() for x in row.strip('|').split('|')])
    return rows
order='B S E Q SE SQ EQ SEQ L B2nd'.split()
matrix=table('matrix','题 | 来源')
need={row[0]:row[2]=='缺' for row in matrix}
assert len(need)==28 and sum(need.values())==14
blocks={}
for i,k,a,b,c,d in table('support','题 | 段'):
    assert len(d)==2 and all(len(r)==2 for r in (a,b,c))
    assert d==''.join(str(int(v.count('1')>=2)) for v in zip(a,b,c))
    blocks[i,k]=d
seq={};cov={}
for i,*arr in table('support','题 | B'):
    for g,r,docs in zip('BLE',arr[:3],arr[3:]):
        assert len(docs)==5
        seq[i,g]=docs
        assert ''.join(str(int('1' in col)) for col in zip(*(blocks[i,k] for k in docs)))==r
        cov[i,g]=r
    assert seq[i,'B'][:3]==seq[i,'E'][:3]==seq[i,'L'][:3]
def layer(g):return 'L' if g=='L' else 'E' if 'E' in g else 'B'
data={};full=defaultdict(set)
for i,g,u,h,n,r,a,b,y in table('votes','题 | 组'):
    assert (i,g,u) not in data and a[0] in 'KXD' and b[0] in 'KXD'
    assert r=='0' or set(r)<=set(seq[i,layer(g)])
    assert seq[i,layer(g)]==seq[i,layer(h)]
    assert int(y)==int(a==b==('KKKH' if need[i] else 'KKKN'))
    data[i,g,u]=(a,b,int(y),n,r,h)
assert len(data)==840
authors=['gpt','claude','gemini']
for (i,g,u),(a,b,y,n,r,h) in data.items():
    if g=='B2nd':assert data[i,'B',u][3:]==(n,r,h)
    else:assert data[i,h,u]==(a,b,y,n,r,h)
for i,_,_,_,*cells in matrix:
    assert len(cells)==len(order)
    for g,y in zip(order,cells):
        assert int(y)==sum(data[i,g,u][2] for u in authors)
        if int(y)>=2:full[g].add(i)
def stat(g,ii,f):
    return sum(sum(f(*data[i,g,u][:2]) for u in authors)>=2 for i in ii)
for row in table('metrics','组 | 主判'):
    g=row[0]
    totals=[stat(g,need,lambda a,b:a[j]==b[j]=='K') for j in range(3)]
    totals+=[stat(g,need,lambda a,b:a[:3]==b[:3]=='KKK'),
             stat(g,[i for i in need if need[i]],lambda a,b:a[3]==b[3]=='H'),
             stat(g,[i for i in need if not need[i]],lambda a,b:'R' in a+b),
             sum(data[i,g,u][2] for i in need for u in authors),len(full[g])]
    assert totals==list(map(int,row[1:]))
    print(g,totals,'新增',sorted(full[g]-full['B']),'失去',sorted(full['B']-full[g]))
print('复评变动',len(full['B']^full['B2nd']))
for g in 'BLE':print(g,'证据两项',sum(cov[i,g]=='11' for i in need))

~~~
