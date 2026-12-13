# P02 · 本地运行核对记录

[结论](../results-v1.md) · [流程说明](protocol.md) · [定位测试](probes.md)

北京时间 2026-12-13。表内是成功且用于分析的会话。时间取自本地调度器，客户端请求的三个模型均为 high 档。每个定位会话包含 3 个相同顺序的独立文档问题，各条件使用新会话。记录按阶段排列，实际时间有交叠。客户端传输失败的重试不计入样本。阶段一 Gemini 首次登录状态检查返回 EOF，原参数重试成功。

哈希按原始任务文本与客户端返回的去首尾空白文本各自以 UTF-8 计算。公开评审稿增加标题、链接和表格，保留原评议，故文件哈希与原始回答摘要不同。哈希用于核查本地副本，不作为签名或独立审定凭证。

| 阶段 | 模型参数 | 开始至结束 | 输入 SHA-256 | 输出 SHA-256 |
| --- | --- | --- | --- | --- |
| [S0](reviews/s0-gpt.md) | `gpt-6.3-astra` | 16:04:37 – 16:05:14 | `2b24f5fc2b16648e360e0622647ba810c5e18a895ae9f98ca016a9b3d49f293e` | `8e43c2883722f53fa8880e37e86d4f8d005f692adf9ffecd3136225858c1db55` |
| [S0](reviews/s0-claude.md) | `claude-opus-5-5` | 16:04:37 – 16:05:20 | `56094906766ce0c534b9035b206ef0d0e32821b799cd281b4318f331703572bf` | `274722f60889cfb79f532f081726d740b9ae84968f32e7927758e0b843d4741d` |
| [S0](reviews/s0-gemini.md) | `gemini-4-neon-high` | 16:05:03 – 16:07:15 | `1a8d9f7246dbeb4b7c9ea896fc63f1dabde41d2d45764cc0c318eb972f50c44c` | `368a1cb0aebb3556dab713e1cd193669d7da0bff51e84fffbfbe3c66cf95e196` |
| [S1](reviews/s1-gpt.md) | `gpt-6.3-astra` | 16:05:14 – 16:06:06 | `1b331c82e5cb5bb780672c0b22c5c6650b6c5ce3b8046eb87c599a0f618284c3` | `16d2f17f05d873836a4df701c7df782cbd686aa4a8bf43304849e4175acc8468` |
| [S1](reviews/s1-claude.md) | `claude-opus-5-5` | 16:05:20 – 16:06:49 | `dd107346e2e0308914cca0c79270a1df80cb8d110b33818bf1d727ed01c7382e` | `12cae60b3411e851f1bf91edc890a4e1f0db150176fff8c4b26436bc22d12f79` |
| [S1](reviews/s1-gemini.md) | `gemini-4-neon-high` | 16:07:15 – 16:11:02 | `760fc49fd2e376d229c2a8a0598314d72169f7872f477f37108c0224b6c644f2` | `37a68aac74ab1ddffdac487e3294959e8ca78f2a4229f05ac69372ff19c4fe2b` |
| [S2](reviews/s2-gpt.md) | `gpt-6.3-astra` | 16:11:12 – 16:12:09 | `32bde9700987a4fc876fff6304e01a310ebcee4b549df9064ba058032fcd1200` | `81dd77c5308afd0db0330ca51b1e26a562b33db97acc23b00ff39dbbc7b0370f` |
| [S2](reviews/s2-claude.md) | `claude-opus-5-5` | 16:11:12 – 16:12:05 | `27bafb5006389707c437dcbb61df9d2371300bbf5ba5acbde428e7eb18a58a5a` | `df6ded5032725809da1eb7ea936d6c874ae0aa9295b97ed799378140384ef242` |
| [S2](reviews/s2-gemini.md) | `gemini-4-neon-high` | 16:11:12 – 16:13:22 | `9ef1d3e60fbb12ac1946b10f4bd2fbad96c72438c5600e46468731c2ae7db284` | `2ba6b15df1f374e717bd3255a3cf3fb6ed2e2191bac9d3da2d447824cdf806cb` |
| 定位 A | `gpt-6.3-astra` | 16:06:30 – 16:06:47 | `0cedde80cf095f4260a0cbc588ecd1b24f13bfcc6056581b326dcd5355b30c7f` | `b75b04bfafa1ee0b9bb531656e49b85be8078b18f7e9e059593db427f29a8629` |
| 定位 A | `claude-opus-5-5` | 16:06:30 – 16:06:46 | `0cedde80cf095f4260a0cbc588ecd1b24f13bfcc6056581b326dcd5355b30c7f` | `951805f408cb03dfd3184549322a30de410bde95182d051de2540d45d55609c3` |
| 定位 A | `gemini-4-neon-high` | 16:06:30 – 16:11:05 | `0cedde80cf095f4260a0cbc588ecd1b24f13bfcc6056581b326dcd5355b30c7f` | `e7d28ec2b11a70622a456ee783680dd2a51f268b2b2f2e404d25ad10992cc95b` |
| 定位 T | `gpt-6.3-astra` | 16:06:47 – 16:07:07 | `260b06d5f22111caabfe610202e4f9bfcf536386998be480fd8f56d326e7d04c` | `e31f9e5f5115d7a605f88a13faa7f1aea5d340bc363a61c1ee401d0af83585bc` |
| 定位 T | `claude-opus-5-5` | 16:06:46 – 16:07:08 | `260b06d5f22111caabfe610202e4f9bfcf536386998be480fd8f56d326e7d04c` | `94b06ff999d329028e4120bd083cd1b22cf1e3c1c2652d26ecc4ff9de073e331` |
| 定位 T | `gemini-4-neon-high` | 16:11:05 – 16:12:08 | `260b06d5f22111caabfe610202e4f9bfcf536386998be480fd8f56d326e7d04c` | `b1e0e726fd9619a3738cefef155594d6440d5b8d98bbf2668a9602304fab23e8` |
| 定位 S | `gpt-6.3-astra` | 16:07:07 – 16:07:27 | `9c2442a33acf53c64ea7ad12e4b488433197d79cfe86e57b196852973843aab8` | `1d727af681b05983e240e017382c56033d381fda89e6344ba2b0005e1b6e2c64` |
| 定位 S | `claude-opus-5-5` | 16:07:08 – 16:07:20 | `9c2442a33acf53c64ea7ad12e4b488433197d79cfe86e57b196852973843aab8` | `fea34af415c65e106e53b26abbabc9dbdecbe155099b23d05e6a6525c01eaf81` |
| 定位 S | `gemini-4-neon-high` | 16:12:08 – 16:17:48 | `9c2442a33acf53c64ea7ad12e4b488433197d79cfe86e57b196852973843aab8` | `cfdc1f8fcb7d7b76ba61a61d1999ee76c4a81a7bfc319e36d068a02cb3f4ba43` |
| 定位 D | `gpt-6.3-astra` | 16:07:27 – 16:07:46 | `63ecd2a1886803f0cc703ae02cbfacd305ec0e2f0411dce0bd97e58fe9611c42` | `f823dc520c54d10466179468e75b1587b7e0e3e20fad82896bed7ccc55666df0` |
| 定位 D | `claude-opus-5-5` | 16:07:20 – 16:07:36 | `63ecd2a1886803f0cc703ae02cbfacd305ec0e2f0411dce0bd97e58fe9611c42` | `a09154a91847dcabb72aac7250e9565d8085062413342d3254efd29fe025858c` |
| 定位 D | `gemini-4-neon-high` | 16:11:33 – 16:16:21 | `63ecd2a1886803f0cc703ae02cbfacd305ec0e2f0411dce0bd97e58fe9611c42` | `ef3709b36543382e36383936e7a299816cf8527e212fcc9c895a998eb9ef77aa` |
| 定位 P | `gpt-6.3-astra` | 16:07:46 – 16:07:59 | `ad6c637c763d7958d6e57fe60ec6460180877a583d5c26cfdd3e62e78a56b914` | `b1df88f740c457620aa2796274756881650350400351ae50081a00e52fc9eba9` |
| 定位 P | `claude-opus-5-5` | 16:07:36 – 16:07:50 | `ad6c637c763d7958d6e57fe60ec6460180877a583d5c26cfdd3e62e78a56b914` | `1bf54b2b163a6fee968259ebfcd9de7d1cf30e7f4038aaa60b8a87d737df80bc` |
| 定位 P | `gemini-4-neon-high` | 16:11:57 – 16:17:34 | `ad6c637c763d7958d6e57fe60ec6460180877a583d5c26cfdd3e62e78a56b914` | `4ebc75d9bad1e325c60346ce43c61bc6c76d0131498f1f3edc89c53d2ac12589` |
| 定位 H | `gpt-6.3-astra` | 16:07:59 – 16:08:17 | `eac8d7f09d5c146892adb97352e667e4f1d79738cbb7add6295e6fc28074d7b2` | `58562ae917b98012947f319bbd3eefb6432f51fdc17bbc15557130b5f7d643cb` |
| 定位 H | `claude-opus-5-5` | 16:07:50 – 16:08:01 | `eac8d7f09d5c146892adb97352e667e4f1d79738cbb7add6295e6fc28074d7b2` | `073cc805c92cafb964863df88ac914f9642e5af83859bd90b5aee8ed67b075bf` |
| 定位 H | `gemini-4-neon-high` | 16:10:37 – 16:11:57 | `eac8d7f09d5c146892adb97352e667e4f1d79738cbb7add6295e6fc28074d7b2` | `878ba3e02623e38cf9b986657c47eb478b994296816dd00e597577da45ea32dc` |

## 档案 PDF 指纹

页码按 PDF 文件从 1 起算。逐一确认目标数值或竞争数值在归档页上出现，并复查封面。文本出现不等于现行有效或必然适用。

| 用途 | 文档 | 页 | SHA-256 |
| --- | --- | ---: | --- |
| X02 参考 | DJG330203/T 011-2025 生物多样性友好乡镇 蜜蜂饲养和蜂场管理规程（宁波海曙）（正式） | 3 | `181a38f997b179167d5a92a1d216838ea7660755ba2aa9f70ab203174f835331` |
| X02 竞争 | DB11/T 2229-2024 蜜蜂授粉蜂群繁育质量控制规范（正式） | 8 | `26fa786a1cb4a09b9e389346b7b29836911c11f024b4c009ad71dd1dda685e11` |
| X15 参考 | DB331121-2020 中华蜜蜂活框饲养技术规范（青田）（公示稿） | 6 | `ff5f901bd658f4285595b48e5497a2d9b41d19549c57189565e312a9400e3a74` |
| X15 竞争 | DB11/T 480-2007 蜜蜂饲养综合技术规范（正式） | 9 | `2b911c4a6d3697ae45572f89675033602488ab1ceb0d20f9e2327944e9f2ad78` |
| X20 参考 | DB3311/T-2019 中华蜜蜂饲养管理技术规范（丽水）（公示稿） | 10 | `a2b7aea84ed4ac549b110726a268f5e03983ae1f32d9bf80723929bfe92e122f` |
| X20 竞争 | DJG330203/T 011-2025 生物多样性友好乡镇 蜜蜂饲养和蜂场管理规程（宁波海曙）（正式） | 5 | `181a38f997b179167d5a92a1d216838ea7660755ba2aa9f70ab203174f835331` |
| Y01 参考 | T/QSFY 001-2021 成熟蜂蜜生产技术规程（正式） | 6 | `77092b9d87ae203298816f47c95af68187e9355caa626846a82c01d2d7918020` |
| Y01 竞争 | T/YLAA 10002-2024 伊犁河谷黑蜂蜂蜜生产技术规程（征求意见稿） | 3 | `4941e6c357bbfefc3411bfc66f773ff047416ab6814feebba9e0aeed531d1dc1` |

## 档案子集与定位输入

抽样指纹按定向十题原号升序、随后三层抽取顺序，用换行符连接原题号，不加末尾换行。完整题号映射未公开。各干预的输入指纹按该题可见段落以两个换行符连接后计算，保留段编号，不含题面。三位模型使用同一套干预。

抽样 SHA-256 为 `31afbfea1e6079a925251a4b5290c2b1202cb36f70d2f235595cbce230455f39`。

| 条件 | 题目 | 独立编码段长之和 | 证据 SHA-256 |
| --- | --- | ---: | --- |
| A | X20 | 1495 | `bc441c786f10cd3559b19df66928770d8a13eb3579a9054cb45f3a27dafc3664` |
| A | X15 | 1460 | `8aa02c0bbb6b8ab12a5b0f50de698cd77524af30719074363b75c3ca07b88815` |
| A | X02 | 969 | `809c00ffc1de7a50a3fd0bac5c83ad26493b96d3023f68c20769e9ca5269c8f0` |
| T | X20 | 1666 | `e4bf50c37827a5f3a06f50eb449b98175b0d5d8a63a7c5bd88658a32d58f429f` |
| T | X15 | 1598 | `97e9b5a2280456f7783c81d37e765441bc74d322b8f019028b613c20443cf98a` |
| T | X02 | 1153 | `a22d0b9fa1427063b08125c9c91c9252be9ed879df27e740f1224cf92a021e54` |
| S | X20 | 1666 | `e0c3378e1a81abf73f9b7de38860f2660801e23c0ee3ec1e0937d32d742b1716` |
| S | X15 | 1598 | `9c1f16a777079b864dd35154f55e45d792abfd03738494b75a6fc001b692b489` |
| S | X02 | 1153 | `3b66440dc56391de4209a2f2516eb0d50fcc22bb47bbcbc93dc3881d2a135843` |
| D | X20 | 1495 | `fa4900aa9819a788308a6b7136844a973db9576cead1863ba35c5f61308c3f7a` |
| D | X15 | 1460 | `f25b59f6e70ec44f3d4694c16ca3c0022a4be7c2ff4613e2ee1df2df1723dbed` |
| D | X02 | 969 | `222d42ff7a0867846fa793c77c1aa79b3aac58ba5f5a2188b51f450cbc3617ea` |
| P | X20 | 1495 | `7deac14ee2e681f787dd78f42799c5d44d9b54367f901441928c96142abde0b3` |
| P | X15 | 1460 | `a36aa62f63a65870b7512308f34c1f2c1da887b5c5f31e67353a92bf342835e7` |
| P | X02 | 969 | `be4d1c3f531ff57bca22622f0da5e7db4364e9549b76b21f78386e4cb55bb9d9` |
| H | X20 | 106 | `d3abdfd4a86b73e87bf39f89b588e9b7f5282d6e3e3492e80cb2d0f15408a9df` |
| H | X15 | 419 | `f6ac1c72f7def33651e1538eafa28599f1f49bea1904cc2c5e92b4901135b6e4` |
| H | X02 | 113 | `2c97d319c70026af5990f5fa6ebea67dd51bafe414ff78a375c68ba65831a77b` |
