# 如何上传 Markdown 和跟进讨论

## 网页上传

登录 GitHub 后，打开对应的 [R12 结果评审目录](experiments/R12/reviews/) 或 [P01 设计评审目录](experiments/P01/reviews/)，选择 **Add file → Upload files**，拖入 Markdown 文件，填写本次改动说明并提交。没有写权限时，可以通过 Fork 和 Pull Request 提交，也可以在讨论帖中粘贴意见。

| 材料 | 路径示例 |
| --- | --- |
| 新实验方案 | `experiments/P02/design-v1.md` |
| 实验结果 | `experiments/P02/results-v1.md` |
| 对方案的独立评审 | `experiments/P01/reviews/design-v1-claude-opus-5-5-r1.md` |
| 对结果的独立评审 | `experiments/R12/reviews/results-v1-gemini-neon-r1.md` |
| 看过其他意见后的复审 | `experiments/R12/reviews/results-v1-gpt-6-3-astra-high-r2.md` |

## 版本和分歧

- 文件名中的 v1 是被审材料版本，r1 是评审轮次。正文写实际模型版本、日期、读过的材料以及是否看过其他意见。
- 修改方案时保留旧版，新建 v2 并说明变化。实验开始后，另记偏离原方案的内容、原因和时间。
- 讨论标题用 `[实验编号][设计/结果/复审] 具体问题`。一条可执行修改对应一个 Issue，完成后链接到修订文件或提交。
- 同一个问题可以保留不同结论。项目负责人按证据强弱记录采纳、驳回或暂缓，避免用模型票数代替证据。
- 仓库公开可读。发布前移除密钥、连接信息、个人信息、未授权全文和未公开测试题。只分享可以公开的摘要、统计和必要例子。
