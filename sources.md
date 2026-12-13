# 研究记录索引

[研究交接稿](BACKGROUND.md) 汇总的是项目现有实验记录。这里只列归档相对位置和本次读取的文件指纹，方便保管原件的人复核版本。指纹按本地原始字节计算，换行格式变化也会影响结果。公开仓库能复算 [R12 匿名矩阵](experiments/R12/anonymous-v1.md) 的统计，不能独立恢复生成、评委理由或真实条款。当前复核不含新专家签核、外部标准有效性核查、重新训练或推理。

- 第 1 节视觉摘要来自项目 2026 年 11 月 21 日第一研究点交接记录的主结果和补充消融。仅报告与问答接口有关的背景。
- 第 2 至 4 节对应语料说明、早期程序及汇总、第三阶段验收记录。早期检索指标中 R@5 与最少命中一条等义。
- 第 5 至 7 节对应 R9 至 R11 各轮的实际运行报告。后一次诊断与原结果冲突时保留两版和条件差异。
- 第 8 节原始 [R12 汇总表](experiments/R12/tables-original.md) 为归档副本。逐题数据另做去标识导出，统计补充与原分析分开。R12 只读审查早于最终评分，进度以最终归档为准。
- 第 9 节对应 R10 待审清单和外部候选题核验记录。新提案及协作角色是未来安排，不能按历史结果引用。

## 本地归档文件指纹

| 用途 | 归档内相对位置 | SHA-256 |
| --- | --- | --- |
| 起始语料 | `README.md` | `eca0c224154db6e3f58ffe896787970e39374817b51ea806b568247ddd9f6138` |
| 早期设计 | `实验方案_基线与评测_20261121.md` | `988738bfae16a3dca69f4c9e8e9d71277eae5cfbe4d9e04db9eae2fea9c3dc6b` |
| 早期方法 | `code/answer.py` | `1598a43f46d1e6e71680655dd02008fbbdff32aaa18f5c330380c0ab9d944577` |
| 早期检索 | `code/retrieve.py` | `685fd5bbb3b66491f7b2b91e083d746f6b994fcabbbd27e1b73b5f77511f0ce4` |
| 早期评分 | `code/judge.py` | `18a21bbea99e48c0ecab34f1e6d88ef20b9fa08f35fb5932cefbdcb78b7eee3a` |
| results_v1 | `results_v1/retrieval_silver_v1_bge-m3.json` | `1903986ef9be887d8ef9b7a50284750599b4d1fa90dc8a98c89ec717df158581` |
| results_v1 | `results_v1/retrieval_silver_v1_Qwen3-Embedding-0.6B.json` | `533f800a0e28c7a3edfde48039b7711059b7cfd406dc33a5e9c6f008d13059b9` |
| results_v1 | `results_v1/summary_silver_v1.json` | `2ac93d194b69e6fd9e4bfd94a73ef47f3d4f3ab1b2dc47e33656032c197f2ce5` |
| results_v2 | `results_v2/retrieval_ambig_v1_bge-m3.json` | `c1c3789f885a6e7987eebfbd66dc193de2814a16f17095e7be328df927b08981` |
| results_v2 | `results_v2/retrieval_ambig_v2_bge-m3.json` | `dc07141a6d37b9bf659711094ba68d79828f0f821727cd24f9005da369717629` |
| results_v2 | `results_v2/retrieval_silver_v1_bge-m3.json` | `3c689bc57295f8de9c774ded1f6cf3ad762c0663106a2856586970a1e3043115` |
| results_v2 | `results_v2/retrieval_silver_v1_Qwen3-Embedding-0.6B.json` | `533f800a0e28c7a3edfde48039b7711059b7cfd406dc33a5e9c6f008d13059b9` |
| results_v2 | `results_v2/summary_ambig_v1.json` | `f6f4593c05ecdea5987c47c6f7860e883445a1b9963f1f8b5a3c8f23508b30e1` |
| results_v2 | `results_v2/summary_ambig_v2.json` | `5afbaaa37e43e3065e5c8d0230926f8c4269ef32262c17aae0e57e7284365875` |
| results_v2 | `results_v2/summary_silver_v1.json` | `074b8923439e1e28f8ab30639480a9f8857da3ee560a65064b7554f7724bec20` |
| 第三阶段 | `round3/第三轮实验评审稿.md` | `1f2c636fefbef2ee407918792e29cd95cd5372d2b5abd42a1b402b1708a935d7` |
| R2 | `round3_r2/机制验收回执.md` | `31c643dadb207f896446288846044ba54b55fa50100030d26c8f6becd9689d27` |
| R3 | `round3_r3/验收回执.md` | `c390241d187136267675934346079a725d3d9a971ffe1d8fd6f167106e1df63b` |
| R4 | `round3_r4/验收回执.md` | `92d108f5f804287ed87c49960f6b9537ba62c072fdfc355b41113afeaaff872b` |
| R5 | `round3_r5/R5修改说明.md` | `b25f7d0444184d6dd4e4555fe7392bd9aefef3217e3f82d8d4da89f51937b031` |
| R6 | `round3_r6/README_R6.md` | `000212432eaba55c40e756fd839d2242a78ae65032dd48206fb9f2b1fdf77094` |
| R7 | `round3_r7/R7修改说明.md` | `a23a7a56c81de88ffa0581df8ba702ba2ffc9e844031254581582e5edc64a50d` |
| R8 | `round3_r8/R8修改说明.md` | `2ab9656acbd26464a9d4021b51624bceb46eed52781f0be3bf2b3018bfa1159d` |
| R9 | `round3_r9_ai_adopted_20261203/README_AI_ADOPTED.md` | `ed0c46ae3ef5ff786750ee161a28f1a54fb1e48e8c0dbbe009fd290e9551f4d4` |
| R9 | `reviews/r9_pilot_results_20261204/试跑结论与下一步.md` | `f0937008bc0aa1d1bfac0987945faa00b80aeff8d6f1dd7a4f14eadd912797a5` |
| R9 | `reviews/r9_pilot_results_20261204/ai_scoring/AI预评分结论.md` | `a212f44a4e9bca19e23e7a17d702bc0e0b25bbc44235bb78750016ef6d637bb5` |
| R9 | `reviews/r9_prompt_probe_20261204/本轮实验结论.md` | `1197f933395dbd625cc9ccbcaf175a46639a615ae167decab4f4f488bc33a0ca` |
| R10 | `round3_r10_dev_20261204/run.py` | `2fac2c7d2c8784d279f4a3e00ca986c1f2cfd41a3a2e8876a1f4b9e277543f34` |
| R10 | `reviews/r10_delivery_20261204/R10开发验证总报告.md` | `5349da2eb18453ca830eaa444171ed18144431436c2e13b34011cffcfccbfe0a` |
| R10 | `reviews/r10_components_20261204/组件实验结论.md` | `8574cf8072d2ff312582af39e4fbf1629326dd318810cc566de2f02bf6a71a43` |
| R10 | `reviews/r10_evidence_20261204/结论.md` | `60d086d3a7f0fd6ecc4db06a20064e0539bddda638110625666b9905b29e8435` |
| R10 | `reviews/r10_repro_20261204/重复性诊断结论.md` | `52309cac8ba63b5b92f06fac37d41cfb962bfc8c907b007bb771dd68b28f04d4` |
| R10 | `reviews/r10_delivery_20261204/待领域审定_8项.json` | `bbf2965c4f6f81188b651a86d75d86c7d1e313970ba7a5fa126660b178669ba0` |
| R11 | `reviews/r11_model_scale_20261204/8B与14B对照结论.md` | `164bf48bc3ef586ba673c1e04f298437c0d71f0350102994b56ff230b86c4a35` |
| R11 | `reviews/r11_model_scale_20261204/ai_review_summary.json` | `021fcd3a36108ff3b0645dfa66438beff80520a3667ea1f4725b98a8ea87e234` |
| R12 | `reviews/r12_readonly_review_20261204/audit_metrics.json` | `506d412016d8ec3b9eb0884fcfac9b6993e33366c41d22fcb98a41deaa1ceff9` |
| R12 | `reviews/r12_readonly_review_20261204/R12只读审查意见.md` | `91743194d6d7a8a8733fb284414a3d12d448b4f15eca5d5ea07568e38085d7c5` |
| R12 | `round3_r12_ctx_ablation/PLAN.md` | `4372d50bf72d6afc039c9f41faea54ab515240f4399fcbb236eba3b3b97ff34e` |
| R12 | `round3_r12_ctx_ablation/r12.py` | `7efce42ab4a05a8679d8ed93e2716c2bf46592f8bb0864548954d129fa9f86b0` |
| R12 | `round3_r12_ctx_ablation/analyze.py` | `2f928fcf523dc196e009e520a1a46ddb897ea4967579fe26b6bc8933583adeca` |
| R12 | `round3_r12_ctx_ablation/r12_judge.py` | `654f465c36d12e070be45b519440635eee38aef1c3ebcd70930fc43209fc6ec6` |
| R12 | `round3_r12_ctx_ablation/r12_questions.jsonl` | `0f94186c150f34191db01f51afb17def3ca57ee9698e21585dc3c488ff91348d` |
| R12 | `round3_r12_ctx_ablation/results/ctx_meta.json` | `097dc4a4b8c2a7f3d6ae04bd6d510c35fb532ed88c319b04c7f42d1e623bc958` |
| R12 | `round3_r12_ctx_ablation/results/answers_new.json` | `8595259d2e3c0162c79c5b320659a542140b0b9d74319b00183aa2de7ed9d3a2` |
| R12 | `round3_r12_ctx_ablation/results/evidence_new.json` | `5b50b6364d3e7385241f0a329a1d5696fc22794d511e78d62df918e3f3b3405c` |
| R12 | `round3_r12_ctx_ablation/judge_J1.jsonl` | `4f8f40b66a8312ac5df04927d01ff6ace28598c3359367e84f0184dbeea44c7a` |
| R12 | `round3_r12_ctx_ablation/results/judge_J2.jsonl` | `68d73c17002c32aa37bd94236a62b8ab3a1d69d26309eead688572e90e8683ad` |
| R12 | `round3_r12_ctx_ablation/R12_RESULTS.md` | `dc197ed4d1c145940798a01e5cd451ad0b4a77b0277893479f4ebba9b75ab307` |
| R12 | `round3_r12_ctx_ablation/R12_RESULTS_sens_noN17.md` | `b996a87bee7f31b8f6a9f1f42936feb163c95ba0bfd6465e7de2cd521882a036` |
| 外部候选 | `round4_external_questions/核验报告.md` | `cdbcfcc4910eaf10ad02a276feb335f36d381168381ccab8a8b061f16b524bdd` |
