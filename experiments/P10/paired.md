## 短问法配对差的保守范围

同一作者同题同状态复用答卷时，共享其缺失票的结果。每支枚举尚未确定的答卷通过与否，按两支都过逐题计算最小和最大差，再累加。不同答卷之间不附加约束。若评委实际合并了不同作者的相同答案，真实范围可能更窄。

| 方法 | 对照 | 口径 | 净增下限 | 净增上限 |
| --- | --- | --- | --- | --- |
| C | L | 首评 | -8 | 10 |
| C | L | 重评 | -9 | 11 |
| C | L | 两轮 | -9 | 11 |
| C | B | 首评 | -6 | 12 |
| C | B | 重评 | -8 | 13 |
| C | B | 两轮 | -8 | 13 |
| L | B | 首评 | -4 | 8 |
| L | B | 重评 | -5 | 8 |
| L | B | 两轮 | -5 | 8 |


将下面程序附在[复算程序](reproduce.md)末尾，同一进程运行。

~~~python
def possibilities(i,h,m1,m2,mode):
 # Reused answers share the unknown vote. For distinct answers votes may be missing together.
 # Their values are not constrained to coincide.
 variables=set()
 for g,w in product([m1,m2],W):
  if not test(i,h,g,w,mode,False) and test(i,h,g,w,mode,True):
   variables.add((d[i,h,g,w][0],w))
 result=set()
 for bits in product([0,1],repeat=len(variables)):
  values=dict(zip(variables,bits))
  def branch(g):
   return sum(values.get((d[i,h,g,w][0],w),test(i,h,g,w,mode,False)) for w in W)>=2
  result.add((branch(m1),branch(m2)))
 return result
def paired(m1,m2,mode):
 low=high=0
 for i in P[:16]:
  a,b=[possibilities(i,h,m1,m2,mode) for h in '01']
  diffs=[int(u and v)-int(x and y) for (u,x),(v,y) in product(a,b)]
  low+=min(diffs);high+=max(diffs)
 return [m1,m2,mode,low,high]
print('## 短问法配对差的保守范围\n')
print('同一作者同题同状态复用答卷时，共享其缺失票的结果。每支枚举尚未确定的答卷通过与否，按两支都过逐题计算最小和最大差，再累加。不同答卷之间不附加约束。若评委实际合并了不同作者的相同答案，真实范围可能更窄。\n')
table('方法 对照 口径 净增下限 净增上限',[paired(g,v,t) for g,v in ['CL','CB','LB'] for t in ['首评','重评','两轮']])

~~~
