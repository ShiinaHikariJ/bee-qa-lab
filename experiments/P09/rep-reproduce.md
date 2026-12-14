# 复算复测数据与运行记录

在本目录运行以下 Python 3 代码，检查三方多数票、双评、引用段、同一题的两种证据和预设复测条件。

~~~python
from pathlib import Path
from collections import defaultdict
def table(file,key):
    rows=Path(file+'.md').read_text(encoding='utf8').splitlines()
    j=next(i for i,r in enumerate(rows) if r.startswith('| '+key+' |'))
    data=[]
    for line in rows[j+2:]:
        if not line.startswith('| '):break
        data.append([x.strip() for x in line.strip('|').split('|')])
    return data
docs={}
for i,d,a,b,c,v in table('rep-votes','题 | 段'):
    assert v==''.join(str(int(col.count('1')>=2)) for col in zip(a,b,c))
    docs[i,d]=v
def support(i,s):
    if s=='0':return '00'
    return ''.join(str(int('1' in col)) for col in zip(*(docs[i,d] for d in s)))
data=table('replication','题 | 题组')
assert len(data)==19
arms=['B','S','EQ']
need={r[0]:r[2]=='缺条件' for r in data}
pairs=defaultdict(set)
rank={}
for i,f,k,b,s,e,bv,ev,bdocs,edocs in data:
    assert support(i,bdocs)==bv and support(i,edocs)==ev
    assert len(bdocs)==len(edocs)==5 and bdocs[:3]==edocs[:3]
    rank[i,'B']=rank[i,'S']=bdocs
    rank[i,'EQ']=edocs
    pairs[f].add(i)
rows={}
for i,g,w,n,r,a,b,y,t in table('rep-votes','题 | 组'):
    assert (i,g,w) not in rows
    assert r=='0' or set(r)<=set(rank[i,g])
    assert int(y)==int(a==b==('KKKH' if need[i] else 'KKKN'))
    assert int(t)==int(y=='1' and support(i,r)=='11')
    vals=[a[j]==b[j]=='K' for j in range(3)]
    vals.extend([a[3]==b[3]=='H' and need[i],('R' in a+b) and not need[i],int(y),int(y) and int(n)<=160,int(t)])
    rows[i,g,w]=vals
assert len(rows)==171
def count(i,g,j):
    return sum(rows[i,g,w][j] for w in ['gpt','claude','gemini'])
def passed(g,j):return {i for i in need if count(i,g,j)>=2}
for i,f,k,*r in data:
    assert [count(i,g,5) for g in arms]==list(map(int,r[:3]))
def npair(g):
    return sum(len(v)==2 and v<=passed(g,5) for v in pairs.values())
for g,*r in table('replication','组 | 主判'):
    nums=[len(passed(g,j)) for j in range(5)]
    nums.extend([sum(count(i,g,5) for i in need),len(passed(g,5)),npair(g),len(passed(g,6)),len(passed(g,7))])
    assert nums==list(map(int,r))
    print(g,nums)
for g,delta,n,pos,neg,bits,yes in table('replication','方法 | 净增'):
    p=passed(g,5)-passed('B',5)
    m=passed('B',5)-passed(g,5)
    assert len(p)-len(m)==int(delta)
    assert sum(bool(p&v) for v in pairs.values())==int(n)
    tests=[int(delta)>=2,int(n)>=2,len(m)<=1,len(passed(g,0))>=len(passed('B',0)),len(passed(g,2))>=len(passed('B',2)),npair(g)>=npair('B'),len(passed(g,4))<=len(passed('B',4))]
    assert ''.join(str(int(x)) for x in tests)==bits and int(all(tests))==int(yes)
    print(g,'新增',sorted(p),'失去',sorted(m),'复测支持',all(tests))

~~~

## 批次记录

每个成功任务已检查模型和输入、输出摘要。延用主试验三位模型，时间按北京时间列出。主试验到换题复测的读取适配器改为根据 U 号读取已冻结的五段，仅包含 B、E 两种检索结果。未调整检索内容、提示、题目或判据。每份答卷的段号映射已核对。Claude 普通组原始输出漏 U032，另外单题补答，保留最后一条格式完整的答复并忽略格式外内容。其他试卷未补写。repsupport 是资料评审，repgrade 是交叉评分，repcheck 复核试验结论。

| 模型 | 任务 | 起始 | 结束 | 输入摘要 | 答复摘要 |
| --- | --- | --- | --- | --- | --- |
| gemini | repreadEQ | 14:33:34 | 14:37:45 | bf840924d1a44a2ad4e41e59918eb707532b7fd69656d21e9b60d33129f47122 | 966dfc92cf1c7c5d3273ba228ac87f8acac13e95cc0fce385023c0cd7767c190 |
| gpt | repreadB | 14:33:34 | 14:34:14 | 41ec4bd454a2a2ca5ea7f1f0ba488c7167f28d18f67352ae5c5e7aa3a250a6da | d9425988839c241a9a901feb636e135274b356d72200ea052113373137654a27 |
| claude | repreadS | 14:33:34 | 14:35:35 | 13d5d4f535da46fd0539eec51e8538e8beeae0ea805b98798f8907371acd3efa | 5522b77597cea267d7235270060eef9cc1eb1f3dd0a6f0fda19dd975a7e65401 |
| gemini | repreadB | 14:33:34 | 14:37:51 | dbe9cdc54f6c4831705ac6822ae2ea9ab49a1550060de852bea15241097336fb | ea4e4c61eaac492e9d68aa5c1481fa9f5e9bf2825891e5e401b0799ec379cf0f |
| gpt | repreadS | 14:34:14 | 14:35:09 | 4fa84c2145d23c007566276b10975bcc4e74223b9d248087b1f48e8be680a5b7 | 2a0facf43138b1720038a14d15ad4295471e3e14d3e5066c12a2648b593d515d |
| claude | repreadEQ | 14:35:09 | 14:37:17 | 04563281026b9222641ab067bd52dda199a1d9b28e1dcaaf35f4d142bfdb2673 | 36b3441190540f793f3c80a692e0f8fc75d8af6725c15e6f4acbd4701a7a8207 |
| gemini | repreadS | 14:35:35 | 14:39:23 | 1f84acca8f74fddaa8006389459a78c9791887c687a308fa4823dad52c25a051 | fa9c855a8de32f3d86701758b6233f0987c1afebbe5b97ca96052b8b57c4a034 |
| gpt | repreadEQ | 14:37:17 | 14:38:11 | e650907f50a51c608bf77473452f4695ca0587b40a0f9e2236b92a37909498de | 02d541b687ef064155cd543a6eaf9dff0c968035b822121488b6d7b88c71e408 |
| claude | repreadB | 14:37:45 | 14:39:43 | 262ea3d00f02b814e6bab9da4939a83fd5b04e1acadd808defca0cef3662b6aa | fd4d939c3271911ad38ca00e6e76d0526665a19ec56ac94746e67cbbd620d9cb |
| gemini | repgrade0 | 14:41:48 | 14:46:51 | c6f2cdab176a323995a666f50cdb3f76f2a74b667d0a2e602520cd704c4e81c2 | 85147b121d6f8520868490e926fdb0863ab560b73fdb395ab3656216efcc2b87 |
| gpt | repgrade0 | 14:41:48 | 14:42:22 | f29878591a47f2656e7b10f6d74b494b41649866e04b28e5de9220cda8cbee7f | 55be61cf13ade79a2b8d1fb22385f12257ab97ebab236a4176b856891d4f5117 |
| claude | repgrade0 | 14:41:48 | 14:43:11 | 32a22b1a0af14b4db448c6def5478a30f960f844dc2f549a4c4d11b5adc43315 | 98f8a2d877f66ecf5cf2029f00fa0fb3b12eb635168b1848667e9a75b28f3859 |
| gemini | repgrade1 | 14:41:48 | 14:47:34 | 1baf38ed5c648b36fed8520b684f3bd6092324e15ca2b789d77fb7126272f300 | f5b8f55ec25056ee3a80460049864985f647460ced3276878740073840247ce7 |
| gpt | repgrade1 | 14:42:22 | 14:42:59 | c7bedd208c213a3f214e0e0e0cea0709cede25384aea01ca91da2ac6d4422d7a | 1f85d384d31ef6698094381dfbc4e12126441f39157c37f22fe4434fe3afb34c |
| claude | repgrade1 | 14:42:59 | 14:43:59 | b338d4b04d6af79954c8c3c369546d888daa44518bb41fa873f7041e4a2adaf6 | ec3164eb4a37333f8b4c8d4b22fa8eb9214d8647e6dc5223e8720115a7edadd4 |
| gemini | repgrade2 | 14:43:11 | 14:47:47 | 7eda1883585eaa87d6cafb78602dba584529161c3b3ddc3bcf41d2a6bb622388 | 6a1e58fb2701550692f84b249596e26b7c98279a4da4bac9f898c25af732c912 |
| gpt | repgrade2 | 14:43:59 | 14:44:47 | 050ecf3f9c2d3b4c16fea78452bf1e167dff87bf51b61681cd438d3d47eb80a0 | 2b81740adda1499e3ed33a81cdb110335dfaad050f27931cc798e47b7b20de33 |
| claude | repgrade2 | 14:44:47 | 14:45:39 | 28bd9dbdf46018f88e077339bb074cfe777b312d25e0578780fb711983c9b3be | 692b9f866aaf5e525b8bfb9036a873c192a533d17bd8b7fefee275da2b67791a |
| gemini | repsupport0 | 14:34:24 | 14:40:21 | 1d131173569ede0e5e881ed38c1119e0b4f4d0f71a6aad8547375d82077962c0 | 1fd6a9270b5e961694bc7c11f671c33604518a358f2c7a4be4cbb83ab9f69e8c |
| gpt | repsupport0 | 14:34:24 | 14:34:55 | 4791a42d6f6dbd858886004c7c134b76a948a7d5f82701b1aab4760059b12f56 | 89c22c37be93b59a972515d92cd217662647b6e041c84b50f47bca851a761eef |
| claude | repsupport0 | 14:34:24 | 14:35:10 | e909f12a123c6107c9d816d781aff1ddf8020a97382e9cc06500a568c91bcde8 | d9ef664ce8fc7d4a1c2c40be5bbccc0c29ecf76c64fb5c79f8ed881ff1956568 |
| gemini | repsupport1 | 14:34:24 | 14:40:09 | 8fc139586fb3331de95c3912de5f03b4b463e32e37441d06f4a3a7803b3e71e5 | 024dc65525023b1617f6cedd862326256a56d3b1a2e682b15b5aab5c1fd9136d |
| gpt | repsupport1 | 14:34:55 | 14:35:15 | 5f1be86df7231393843de7a8205682f35cebcb6a4210f0bf90eee49329708022 | a1090d12d24df608f13a8b5af44204a88897abc36943cefd442afc0481247d4a |
| claude | repsupport1 | 14:35:10 | 14:35:45 | 1e14e6108ccc0f72de78735b450d186216c60516841f1db4e46f668283c9211e | 1e51aea6fb8d11c948451838c99ae63a8bf8a489a5c70337d86c73db389ef367 |
| gpt | repcheck | 14:47:48 | 14:48:19 | 84adf1ec9ed3e609c7df9ec69fad88078cf9b59a9998c3562ab07824c3fe7d06 | 9815eb257dadc60a0df8c6c79e8632189f6793ade2302ff3d24bcf2c740bc883 |
| claude | repcheck | 14:47:48 | 14:49:04 | 2c8ca6e04206a1052ae660caa33cb21ef448aa15f0779b88a2e1060365167763 | f85f58ba6080eb80f5a2f6ba904a55fea7d7b440aa30c04c99d5f75024f27dbc |
| gemini | repcheck | 14:47:48 | 14:50:10 | 812d15fb803be53c0955a600d0f8cd354392f737dcb82b387b038889ef36b370 | 49f96fe8a2d7d05fd99d89dca901028d7c77d62f046aa97dad44686ebb792d4e |
| claude | repmissing | 14:40:58 | 14:41:08 | cbb7b0b13934169bdd60ed8d5cd8ff9b6b5e5cc265e61902fbae27e56615b8ca | e1f8c4a7d8efb82a4201c0136fc0eafaf0ddd322e828b825faba0f8a60fcc435 |
