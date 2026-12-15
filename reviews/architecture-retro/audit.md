# 四次并行调用的记录

2026-12-15，时间为东八区。两项问题各有三份独立意见和三份相互回应，共 12 份有效返回，客户端启动 13 次。第1项独立阶段的 Gemini 4 Neon High 首次在资格检查时断开，零轮、零词元，核实后单独重连。表中只列有效请求。

每项先开三个独立会话，使用三个不同工作目录，提交相同的事实简报。独立稿全部保存、生成 SHA-256 清单并复核后，才开启另外三个会话互评。没有记录到模型调用工具。第二项没有提供第一项的原稿、互评或讨论版。没有让模型读取当前聊天或用户转来的分析。简报是依据项目记录整理的摘要，三方仍共享材料选择和问题表述，进程隔离不能证明服务端内部完全无关联。

- [第一项简报](1-brief.md)及[互评要求](1-instructions.md)
- [第二项简报](2-brief.md)及[互评要求](2-instructions.md)。公开简报把用户原话改为间接引述，输入摘要按实际发送文本计算。
- 每份互评中第一份为本人，GPT 的第二、三份是 Claude、Gemini，Claude 的是 Gemini、GPT，Gemini 的是 GPT、Claude。仅隐去作者名，不保证写作风格无法识别。讨论版由主持人据三份回应整理，未表决，原稿保持独立。
- 模型配置分别为 GPT 6.3 Astra High、Claude Opus 5.5 High、Gemini 4 Neon High。模型版本根据客户端配置及可用返回信息记录。未启动目标模型、训练或租卡。

## SHA-256 记录

统一换行符为 LF，去除首尾空白后以 UTF-8 计算。原文的事实判断由各自模型作出。数据与实验口径以[复盘时的项目版本](https://github.com/ShiinaHikariJ/bee-qa-lab/tree/d21713fc88ba4bcdf70c9205b02c960413bb8407)为准。

| 项 | 阶段 | 客户端 | 开始 | 结束 | 输入 SHA-256 | 输出 SHA-256 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 独立 | GPT 6.3 Astra High | 18:21:42.489 | 18:22:35.724 | 7be013e1ce518e3642bc83a1e8e0f86e9456d00555d12886d8a1bc311f634e5a | 0a8daaea92d1750b2c324fac7dcd60d509bf00ffa223e6bccceb511a5e90520a |
| 1 | 独立 | Claude Opus 5.5 | 18:21:42.489 | 18:22:20.880 | 7be013e1ce518e3642bc83a1e8e0f86e9456d00555d12886d8a1bc311f634e5a | 768539481b1804fef9409daa825be0272fb4ea9aab0f02c6ab6dd5bda5e25d3d |
| 1 | 独立 | Gemini 4 Neon High | 18:23:06.887 | 18:25:11.732 | 7be013e1ce518e3642bc83a1e8e0f86e9456d00555d12886d8a1bc311f634e5a | 9f685970363eb11bccc21a74a9610228864e50812e3c3af007a5e6b4a94eddc9 |
| 1 | 互评 | GPT 6.3 Astra High | 18:25:25.651 | 18:25:51.901 | ea2d3095f930d6173dca469a0c4673f40a877885f85bf42d56ca533dfdd89a89 | 295b899a1e4dda182c07365994a4770de2acb492b4d20142273658e7f9b3a104 |
| 1 | 互评 | Claude Opus 5.5 | 18:25:25.651 | 18:25:52.034 | 27258e40290cfc846ff1fb0ca0ee4311b6b6c5cb543421541120dbd1bda6a470 | 8e5b5a91709e460dbc3857af7a62420654b8ef2df27edbfedfef6ded3b7a662e |
| 1 | 互评 | Gemini 4 Neon High | 18:25:25.650 | 18:27:07.012 | 4c4e877ef486da69e4e0037da2144d3b462e35ba2c2a8b9966d27bf751cebd65 | 3dd8e1f297b7de5c95f8e7136b163dc28d0cbf453d3e02f2f2b2abcdd6f043d0 |
| 2 | 独立 | GPT 6.3 Astra High | 18:28:17.595 | 18:28:55.148 | 8114cddf4e1b478e8f03b8c7d966e8e98093f6b318607295ce3bf468d7e8b939 | e27487ed6be8d88fc3f8541350a251162adf8de440eb5d1dd397fdd35f29cd49 |
| 2 | 独立 | Claude Opus 5.5 | 18:28:17.595 | 18:28:49.828 | 8114cddf4e1b478e8f03b8c7d966e8e98093f6b318607295ce3bf468d7e8b939 | 6da2f4a9cbf4bcaeec87989e38353564ac289ed0a0a4445891664f43ec5deb3f |
| 2 | 独立 | Gemini 4 Neon High | 18:28:17.595 | 18:29:59.028 | 8114cddf4e1b478e8f03b8c7d966e8e98093f6b318607295ce3bf468d7e8b939 | 42eaadd121acfbc862e826054dd85341d6e9cc775a02148ad66cdd12a16f7d20 |
| 2 | 互评 | GPT 6.3 Astra High | 18:30:15.931 | 18:30:40.483 | ce2e7e498efe6de220939d718a13a4829ac0959bfb421c947d7155002599137e | 6f20d918c4d50681a43b7b9a85667ca8f7076d68dedd271ca58c4a7710afbce1 |
| 2 | 互评 | Claude Opus 5.5 | 18:30:15.931 | 18:30:34.895 | 6e9642d0c95fb01751f67f00bfb5abaa7f32ce3683e6a2c397e27cc42ca51f0c | 667ecb5e3126251e788e852ff18d2aaae8e8cd51605471535251741b7aef0919 |
| 2 | 互评 | Gemini 4 Neon High | 18:30:15.931 | 18:31:22.056 | 6111eea53e1e44fc79e8b054aa4f38f950b70ef566729ddcdc3f2a2580bcc3a8 | 5be430f904c21e858d3eae4c0a9b572ab5cd26feb68f3f2c8e7eadf01bcbde32 |
