# 追加盲评 · 每份回答只看当时的五段证据

2026-12-14 · [合并资料回放](replay.md) · [选答规则](route.md)

此前轮换中，任意两人曾选中过的替代答案共有五份。固定这五对，在两批互相独立的会话里将原答和备选分开展示，一批每道只给一个版本。每个模型分别评十份答复，隐藏配置、其他回答及先前票。仅给原问题、该配置生成时可见的五个证据段和答案。忽略引用编号，未重放系统指令或额外的条件摘要。原答案、备选和各自证据全部来自 R11 历史 8B，均未重写。

预设严格转好要求原文三方均有同类 X 或同类 Y，替代版三方均 KKKK。首批调用前锁定 `d5a014de26cef0c10a7095f1ee049f04ace996c605d9de3796c81ff1a681ede5`。仅检查已有线索，对照题未重评。三评同属此前参与者，无法用这五道定向题估计整体效果。

| 题 | 替代 | 新增块 | 原始B3票 | 替代票 | 严格转好 |
| --- | --- | --- | --- | --- | --- |
| W02 | B6 | 1 | XYMK/DYMK/XYMK | KDMK/DKKK/KKMK | 否 |
| W04 | B6 | 0 | KYMK/DYMB/KYMK | KDMK/KDMK/KKMK | 否 |
| W22 | B6 | 1 | KYMK/DYMK/KYMK | KKKK/KKKK/KKMK | 否 |
| W24 | B4 | 2 | XYMK/DYMK/XYMK | KKKK/KKKK/KKKK | 是 |
| W31 | B4 | 1 | XYMK/XYMK/XDMK | KKMK/KKKK/KKMK | 否 |

每格按 GPT、Claude、Gemini 排列。[四位码定义](protocol.md)。新增块按备选相对 B3 的新增证据编号计数。五题中四题的证据块集合发生过变化。严格转好的有 1 题（W24）。W22 的 B6 在单独展示时 Gemini 判缺项。W31 的 B4 在合并证据时三方都给通过，单独展示时 GPT 和 Gemini 均判缺项。W24 是唯一保留的线索，原答存在三人一致的附项错套，替代版三方均通过，但旧开发分仍为 1 到 1。改变了证据集合、评价上下文与候选呈现，无法把差异只归于其中一种变化。

## 公开复算

在 experiments/P05 中执行，输出严格转好的匿名编号。

```python
from pathlib import Path
for line in Path('own.md').read_text(encoding='utf8').splitlines():
    if not line.startswith('| W'):
        continue
    key, alt, count, before, after, reported = [s.strip() for s in line.strip('|').split('|')]
    ok = any(all(c in s for s in before.split('/')) for c in 'XY')
    ok = ok and after.split('/') == ['KKKK'] * 3
    assert ok == (reported == '是')
    if ok:
        print(key)
```

## 追加六次会话

北京时间。每份输入及原始输出重新核对 SHA-256。

| 模型 | 批 | 开始 | 结束 | 输入摘要 | 返回摘要 |
| --- | --- | --- | --- | --- | --- |
| gpt | 0 | 08:36:19 | 08:36:33 | `489c0a1f4d8a666cad51c295c5a17ef8270260954d8a0138b88539583e120e3b` | `0a0e96eb372795ea55d1c98c4c09c061e60a2ae17e9196adc9f21a7a44eab857` |
| gpt | 1 | 08:36:33 | 08:36:46 | `c8ee473c516676c68d7abd67d134964bf948025d65dc70648fad72ff02e0dd62` | `519245e17f6adc44e4dad4f96d8d594d932e2e03bb676446d0f694d55cf2a6c6` |
| claude | 0 | 08:36:19 | 08:36:33 | `489c0a1f4d8a666cad51c295c5a17ef8270260954d8a0138b88539583e120e3b` | `428ab945dfdc948c567d55d78277dad4a127025ca66a9dd89e821919c4a6d273` |
| claude | 1 | 08:36:33 | 08:36:47 | `c8ee473c516676c68d7abd67d134964bf948025d65dc70648fad72ff02e0dd62` | `9099755c54d841a94365b8e07d35e57c2a0625a8ca7cdab6b51ddd00638b277b` |
| gemini | 0 | 08:36:19 | 08:39:55 | `489c0a1f4d8a666cad51c295c5a17ef8270260954d8a0138b88539583e120e3b` | `2f21664ef14173cd6b2986c1469ed9d17925f3c7421d36d3063918e82ec313bf` |
| gemini | 1 | 08:36:19 | 08:40:24 | `c8ee473c516676c68d7abd67d134964bf948025d65dc70648fad72ff02e0dd62` | `93b6b153c029258904370925fcd7edccedd444f492a944b345f121f5beadbc04` |
