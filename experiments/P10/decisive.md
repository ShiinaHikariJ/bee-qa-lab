## 哪些缺票可能改变分组结果

仅检查保留原段号的重评。固定判断、长度、引用和已知票。对于一份机械合格且没有已知否决的答卷，若该支其余两位作者有可能恰有一位通过、另一支也可能通过，则它的未知票有机会改变本路径的双过。逐一计入所有可能情形，跨路径复用只计一次。这是待查范围，不是最少需要的票数，也不保证改变两条路径的净差。未发起补评。

| 题 | L可能涉及 | C可能涉及 | 合并去复用 |
| --- | --- | --- | --- |
| P01 | 6 | 8 | 14 |
| P02 | 8 | 8 | 16 |
| P03 | 4 | 4 | 8 |
| P04 | 4 | 4 | 8 |
| P05 | 0 | 0 | 0 |
| P06 | 4 | 4 | 8 |
| P07 | 0 | 0 | 0 |
| P08 | 0 | 0 | 0 |
| P09 | 4 | 4 | 8 |
| P10 | 0 | 4 | 4 |
| P11 | 4 | 4 | 4 |
| P12 | 8 | 8 | 12 |
| P13 | 0 | 0 | 0 |
| P14 | 4 | 4 | 8 |
| P15 | 4 | 4 | 8 |
| P16 | 0 | 8 | 8 |
| 合计 | 50 | 64 | 106 |


将下面程序附在[复算程序](reproduce.md)末尾运行。

~~~python
def pivot(i,h,g,w,p):
 v=d[i,h,g,w]
 key=(v[0],w)
 if v[p]!='?' or not test(i,h,g,w,'重评',True):return False
 if not any(num(i,other,g,'重评',True)>=2 for other in '01' if other!=h):return False
 rest=[u for u in W if u!=w]
 return sum(test(i,h,g,u,'重评',False) for u in rest)<=1<=sum(test(i,h,g,u,'重评',True) for u in rest)
def targets(i,arms):
 return {(i,h,d[i,h,g,w][0],w,p) for h,g,w,p in product('01',arms,W,(8,9)) if pivot(i,h,g,w,p)}
print('## 哪些缺票可能改变分组结果\n')
print('仅检查保留原段号的重评。固定判断、长度、引用和已知票。对于一份机械合格且没有已知否决的答卷，若该支其余两位作者有可能恰有一位通过、另一支也可能通过，则它的未知票有机会改变本路径的双过。逐一计入所有可能情形，跨路径复用只计一次。这是待查范围，不是最少需要的票数，也不保证改变两条路径的净差。未发起补评。\n')
table('题 L可能涉及 C可能涉及 合并去复用',[[i,*[len(targets(i,g)) for g in ['L','C','LC']]] for i in P[:16]]+[['合计',*[sum(len(targets(i,g)) for i in P[:16]) for g in ['L','C','LC']]]])

~~~
