# 可直接交给 AI 的独立评审任务

先读 [研究背景](BACKGROUND.md)，再按 [分工](collaboration/README.md) 选择角色。首次独立评审只读取共同背景、目标材料和必要附件，不读其他模型的评审稿。无法访问 GitHub 时可直接提供 Markdown。

新先导只阅读所分配阶段的必要材料。下方原始任务供历史复核使用，日常抽查不需通读所有资料。

## 历史材料直链

- [完整交接稿原文](https://raw.githubusercontent.com/ShiinaHikariJ/bee-qa-lab/main/BACKGROUND.md)
- [R12 原始汇总表](https://raw.githubusercontent.com/ShiinaHikariJ/bee-qa-lab/main/experiments/R12/tables-original.md)
- [R12 匿名评分与复算代码](https://raw.githubusercontent.com/ShiinaHikariJ/bee-qa-lab/main/experiments/R12/anonymous-v1.md)
- [P01 设计 v1 原文](https://raw.githubusercontent.com/ShiinaHikariJ/bee-qa-lab/main/experiments/P01/design-v1.md)
- [R12 结果 v1 原文](https://raw.githubusercontent.com/ShiinaHikariJ/bee-qa-lab/main/experiments/R12/results-v1.md)

## 首轮提示词

> 请独立审查随附的养蜂知识问答实验材料，用中文输出一份可直接保存的 Markdown。开头填写实验编号、目标文件与版本、实际模型名、日期和已阅读的资料。若无法读取某份材料，请明确说明。不要虚构运行结果、补造参考文献或把建议描述成已完成的实验。
>
> 审设计时，检查研究问题能否被推翻，对照是否只改变目标变量，出题或标注是否泄漏，统计单位是否与划分方式一致。指出最值得先做的低成本验证，并写明什么结果会让你建议停止。
>
> 审结果时，核对分母、指标、效应大小、评分者分歧和结论边界。分开写汇总表能证明的事实、可能的解释、还需要哪些逐题数据。指出一个最强的替代解释，以及能区分两种解释的实验。
>
> 按严重性给出最多三项关键意见。每项写出材料位置、证据、影响、最小修改和验收办法。最后给出“可继续 / 修改后继续 / 暂缓”的建议，说明什么证据会改变判断。没有依据的部分请标为未知。

复审时另附其他评审文件，请逐条说明同意、反对或证据不足的理由，并保留首轮原文。
